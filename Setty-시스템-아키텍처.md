[위키 홈](https://github.com/woowacourse-teams/2026-setty/wiki)

[AWS 네트워크](#aws-네트워크) | [결제 승인과 복구](#결제-승인과-복구) | [JVM 스케줄러](#jvm-스케줄러) | [CI/CD와 블루그린 전환](#cicd와-블루그린-전환)

## AWS 네트워크

CloudFront는 AWS 엣지에 있고 S3는 VPC 밖에 있다. 서울 리전 VPC의 공개 진입점은 ALB이며 dev와 prod는 프라이빗 EC2를 한 대씩 사용한다.

```mermaid
%%{init: {"architecture":{"iconSize":62,"fontSize":15,"padding":22,"nodeSeparation":72,"seed":1}}}%%
architecture-beta
    group clients(cloud)[Clients]
    group aws(cloud)[AWS Cloud]
    group vpc(cloud)[Seoul VPC] in aws
    group public_subnet(cloud)[Public Subnet] in vpc
    group private_subnet(cloud)[Private Subnet] in vpc

    service client(internet)[Client] in clients
    service dns(internet)[Gabia DNS]
    service cdn(cloud)[CloudFront] in aws
    service bucket(disk)[Amazon S3] in aws
    service alb(internet)[Public ALB] in public_subnet
    service prod(server)[prod EC2] in private_subnet
    service dev(server)[dev EC2] in private_subnet
    junction targets in private_subnet

    client{group}:R --> L:cdn
    dns:B --> T:cdn
    cdn:R --> L:alb
    cdn:B --> T:bucket
    alb:R --> L:targets
    targets:R --> L:prod
    targets:B --> L:dev
```

| 구간 | 요청 경로 |
| --- | --- |
| DNS와 클라이언트 | 가비아 DNS가 CloudFront 도메인을 가리킨다. React 웹과 Expo 기사 앱의 HTTPS 및 SSE 요청은 CloudFront로 들어간다. |
| CloudFront | `/api/*`, `/payments/*` 및 `/dev/api/*`는 ALB로 보낸다. 기본 경로는 S3의 웹 정적 파일로 연결한다. |
| ALB와 EC2 | 환경별 대상 그룹의 EC2 포트 80으로 전달한다. dev는 `/dev` 접두사를 제거한다. Nginx가 Spring Boot로 전달하며 MySQL은 같은 VM에서 실행한다. |
| 매물 이미지 | 클라이언트는 S3 URL로 직접 조회한다. Spring Boot는 S3 SDK로 업로드한다. |

### 서버 로그와 메트릭

Spring Boot의 JSON 콘솔 로그는 systemd가 journald에 남긴다. Micrometer 메트릭은 로컬 OTLP 수집 에이전트에 전송되며 CloudWatch에서 HTTP, JVM, DB 커넥션과 SSE 상태를 확인하는 데 사용한다. 저장소 설정에서 dev의 OTLP 전송은 기본 활성이고, prod는 `SETTY_METRICS_ENABLED=true`로 활성화한다. [인프라 구성 원본](https://github.com/woowacourse-teams/2026-setty/blob/main/docs/images/system-infrastructure.svg) · [dev 설정](https://github.com/woowacourse-teams/2026-setty/blob/main/server/src/main/resources/application-dev.yml) · [prod 설정](https://github.com/woowacourse-teams/2026-setty/blob/main/server/src/main/resources/application-prod.yml)

## 결제 승인과 복구

웹은 서버가 계산한 주문 총액으로 토스페이먼츠 결제 위젯을 연다. 결제 인증을 마치면 브라우저가 웹으로 돌아오고, 웹은 결제 키와 주문번호 및 금액을 Setty 서버에 보낸다. 서버는 금액을 검증하고 결제 시도를 `UNKNOWN`으로 저장한 뒤 토스에 승인을 요청한다. 토스의 응답을 기다리는 동안에는 DB 트랜잭션을 열어 두지 않는다.

```mermaid
sequenceDiagram
    participant Web as React 웹
    participant Server as Setty 서버
    participant Toss as 토스페이먼츠
    Web->>Server: 주문 생성
    Server-->>Web: 주문 ID와 총액
    Web->>Toss: 결제 위젯에서 인증 요청
    Toss-->>Web: 성공 URL로 복귀
    Web->>Server: POST /api/payments/confirm
    Server->>Server: 금액 검증과 UNKNOWN 저장
    Server->>Toss: 결제 승인 요청
    Toss-->>Server: 승인 응답
    Server->>Server: 주문 결과 커밋 후 결제 결과 저장
    Server-->>Web: 승인 처리 결과
```

| 상황 | 처리 |
| --- | --- |
| 승인 확인 | 주문이 결제 가능하면 `PAID`로 변경하고 결제를 `DONE`으로 기록한다. 주문 결정과 결제 기록은 각각 커밋한다. |
| 승인 결과 미확정 | 응답을 받지 못했거나 승인 확인 뒤 기록이 중단되면 `UNKNOWN` 시도를 남긴다. 복구 작업이 토스에 결과를 조회한다. 앞서 주문 결과가 커밋됐다면 그 결정을 그대로 사용한다. |
| 만료 또는 판매자 취소 후 승인 확인 | 결제를 `DONE`으로 기록하면서 전액 환불 대상을 함께 저장한다. 복구 작업이 토스 취소 API를 호출하고 결과를 기록한다. |

[웹 결제 복귀 화면](https://github.com/woowacourse-teams/2026-setty/blob/main/client/src/features/payment/PaymentReturnScreen.tsx) · [결제 승인 기록 코드](https://github.com/woowacourse-teams/2026-setty/blob/main/server/src/main/java/setty/payment/application/PaymentApprovalRecorder.java) · [결제 정책](https://github.com/woowacourse-teams/2026-setty/blob/main/docs/policy/payment.md)

## JVM 스케줄러

환경별 EC2의 Spring Boot JVM에서 주문 마감과 결제·이벤트 복구 작업을 실행한다. 아래 주기는 저장소 설정의 기본값이다.

| 주기 작업 | 기본 실행 간격 | 대상과 처리 |
| --- | --- | --- |
| 대기 주문 만료 | 1분 | 결제 기한을 넘긴 `PENDING` 주문을 만료시키고 매물 선점을 해제한다. |
| 판매 자동 완료 | 1분 | 배송 완료 뒤 3일이 지난 주문을 판매 완료로 전환한다. |
| 주문 재확정 | 5분 | 결제 만료 시각에서 15분이 지난 뒤에도 `PAID`에 머문 주문을 다시 확정한다. |
| 결제 결과 확인과 환불 | 5분 | 시도 후 10분 이상 지난 `UNKNOWN` 결제를 토스에서 조회한 뒤, 기록된 환불 대상을 처리한다. 토스 응답을 기다리는 작업은 결제 전용 스레드에 넘겨 주문 만료 같은 다른 작업이 대기하지 않게 한다. |
| 실패한 이벤트 재제출 | 1분 | MySQL의 `EVENT_PUBLICATION`에서 `FAILED`로 기록되고 총 시도 횟수가 5회 미만인 건을 해당 리스너에 다시 전달한다. |

블루그린 전환 중에는 이전 JVM이 이벤트를 처리하고 있을 수 있다. 새 JVM의 기동 시점 재발행은 꺼 두고, Spring Modulith가 장시간 진행 상태에 남은 기록을 `FAILED`로 바꾸면 주기 작업에서 재제출한다.

[주기·이벤트 복구 설정](https://github.com/woowacourse-teams/2026-setty/blob/main/server/src/main/resources/application.yml) · [결제 복구 코드](https://github.com/woowacourse-teams/2026-setty/blob/main/server/src/main/java/setty/payment/application/PaymentRecoveryScheduler.java) · [이벤트 재제출 코드](https://github.com/woowacourse-teams/2026-setty/blob/main/server/src/main/java/setty/global/event/FailedEventResubmissionScheduler.java)

## CI/CD와 블루그린 전환

```mermaid
%%{init: {"architecture":{"iconSize":64,"fontSize":15,"padding":30,"nodeSeparation":77,"seed":1}}}%%
architecture-beta
    group github(cloud)[GitHub]
    group aws(cloud)[AWS Deployment]
    group slots_area(server)[EC2 Blue Green] in aws

    service ci(server)[PR Checks] in github
    service merge(server)[Merge] in github
    service pipeline(cloud)[CodePipeline] in aws
    service deploy(cloud)[CodeDeploy] in aws
    service web_build(cloud)[CodeBuild] in aws
    service bucket(disk)[S3] in aws
    service cloudfront(cloud)[CloudFront] in aws
    service hook(server)[Deploy Hook] in slots_area
    service nginx(server)[Nginx] in slots_area
    service blue(server)[Blue 8080] in slots_area
    service green(server)[Green 8081] in slots_area
    junction releases in aws
    junction active in slots_area
    junction switch_path in slots_area

    ci:R --> L:merge
    merge:R -- L:releases
    releases:R --> L:pipeline
    releases:B --> T:web_build
    pipeline:R --> L:deploy
    deploy:R --> L:hook
    hook:R -- L:switch_path
    switch_path:B --> T:nginx
    nginx:R -- L:active
    active:T --> L:blue
    active:B --> L:green
    web_build:R --> L:bucket
    bucket:R --> L:cloudfront

    align row ci merge releases pipeline deploy hook switch_path blue
    align row web_build bucket cloudfront nginx active
    align column releases web_build
    align column pipeline bucket
    align column deploy cloudfront
    align column switch_path nginx
    align column blue green
```

| 단계 | 동작 |
| --- | --- |
| GitHub Actions | PR에서 서버 테스트와 웹 타입 검사를 실행한다. develop 또는 main 병합으로 자동 배포가 시작된다. |
| 서버 배포 | CodePipeline이 JAR를 빌드한다. CodeDeploy가 대상 EC2로 JAR를 전달하고 배포 훅을 호출한다. |
| JVM 기동과 헬스체크 | 배포 훅이 같은 EC2 안의 대기 슬롯을 기동한다. 헬스체크를 통과하면 Nginx 업스트림을 해당 슬롯으로 전환한다. 헬스체크에 실패하면 활성 슬롯을 유지한다. |
| 활성 슬롯 | Nginx는 Blue와 Green 중 활성 슬롯 하나로 요청을 전달한다. |
| 전환 확인과 복구 | Nginx 접근 로그에서 실제 요청이 새 포트에 도달했는지 확인한다. 실패하면 이전 슬롯과 업스트림을 복구한다. 성공하면 기존 연결이 비는 시점에 이전 JVM을 종료한다. |
| 웹 배포 | CodeBuild가 React 웹을 빌드해 S3에 업로드하고 CloudFront 캐시를 무효화한다. |
