# Setty 시스템 아키텍처

## AWS 네트워크

CloudFront는 AWS 엣지에 있고 S3는 VPC 밖에 있다. 서울 리전 VPC의 공개 진입점은 ALB이며 dev와 prod는 프라이빗 EC2를 한 대씩 사용한다.

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#ffffff","primaryColor":"#ffffff","primaryBorderColor":"#778a9e","primaryTextColor":"#20364b","lineColor":"#50647a","edgeLabelBackground":"#ffffff","fontFamily":"Apple SD Gothic Neo, Noto Sans KR, Malgun Gothic, sans-serif","fontSize":"17px"},"architecture":{"iconSize":62,"fontSize":15,"padding":22,"nodeSeparation":72,"seed":1}}}%%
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

## 외부 결제와 웹 푸시 및 행동 이벤트

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#ffffff","primaryColor":"#ffffff","primaryBorderColor":"#778a9e","primaryTextColor":"#20364b","lineColor":"#50647a","edgeLabelBackground":"#ffffff","fontFamily":"Apple SD Gothic Neo, Noto Sans KR, Malgun Gothic, sans-serif","fontSize":"17px"},"architecture":{"iconSize":62,"fontSize":15,"padding":22,"nodeSeparation":72,"seed":1}}}%%
architecture-beta
    group services(cloud)[External]
    service backend(server)[Spring Boot]
    service web(internet)[React Web]
    service fcm(cloud)[FCM]
    service toss(cloud)[Toss] in services
    service posthog(cloud)[PostHog] in services

    backend:R --> L:fcm
    fcm:R --> L:web
    web:R --> L:toss
    web:T --> L:posthog
```

| 연동 | 요청 흐름 |
| --- | --- |
| FCM | Spring Boot → FCM → React 웹으로 키워드 알림을 보낸다. |
| Toss Payments | React 웹에서 결제 위젯을 호출한다. |
| PostHog | React 웹에서 사용자 행동 이벤트를 전송한다. |
| Android 앱 | Kotlin 앱은 미배포 상태다. |

## 모듈러 모놀리스와 배송 이벤트

회원과 매물, 주문과 결제 및 배송과 정산은 같은 Spring Boot JVM의 모듈이다. 배송 요청 생성과 목록 재조회에 참여하는 구성 요소를 아래에 표시했다.

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#ffffff","fontFamily":"Apple SD Gothic Neo, Noto Sans KR, Malgun Gothic, sans-serif","fontSize":"16px"},"architecture":{"iconSize":64,"fontSize":15,"padding":30,"nodeSeparation":77,"seed":1},"themeCSS":".architecture-services text,.architecture-groups text{paint-order:stroke;stroke:#fff;stroke-width:4px;stroke-linejoin:round}"}}%%
architecture-beta
    group host(server)[EC2]
    group jvm(cloud)[Spring Boot JVM] in host
    service payment(server)[Payment] in jvm
    service order(server)[Order] in jvm
    service delivery(server)[Delivery] in jvm
    service sse(internet)[SSE] in jvm
    service list_api(server)[List API] in jvm
    service mysql(database)[MySQL] in host
    service driver(internet)[Expo App]
    junction confirmed in jvm
    junction created in jvm
    junction notify in jvm
    junction reads in jvm
    junction reload

    payment:R --> L:order
    order:R -- L:confirmed
    confirmed:R --> L:delivery
    confirmed:B --> L:mysql
    delivery:R -- L:created
    created:R -- L:notify
    notify:R --> L:sse
    created:B --> T:mysql
    sse:R --> L:driver
    driver:R -- L:reload
    reload:B --> R:list_api
    list_api:L -- R:reads
    reads:B --> R:mysql

    align row payment order confirmed delivery created notify sse driver reload
    align row reads list_api
    align column created mysql
    align column notify reads
    align column sse list_api
```

| 순서 | 동작 |
| --- | --- |
| TX1 결제 승인 | 결제 모듈이 승인 정보를 전달한다. 주문 모듈은 PAID 변경과 `OrderPaid` 발행 기록을 같은 트랜잭션으로 커밋한다. |
| TX2 주문 확정 | TX1 커밋 후 `OrderPaid` 리스너가 실행된다. 주문 확정과 `OrderConfirmed` 발행 기록을 같은 트랜잭션으로 커밋한다. |
| TX3 배송 요청 | TX2 커밋 후 배송 리스너가 새 트랜잭션에서 배송 요청을 생성한다. |
| SSE와 재조회 | TX3 커밋 후 SSE가 변경 알림을 보낸다. 기사 앱은 `GET /api/delivery/requests`로 요청하고 배송 API는 MySQL에서 최신 목록을 조회해 응답한다. |

## JVM 스케줄러와 서버 관측

주기 작업은 환경별 EC2의 Spring Boot JVM 안에서 실행된다. Spring Modulith는 MySQL의 Event Publication Registry에 남은 발행 기록을 기준으로 재처리한다.

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#ffffff","fontFamily":"Apple SD Gothic Neo, Noto Sans KR, Malgun Gothic, sans-serif","fontSize":"16px"},"architecture":{"iconSize":64,"fontSize":15,"padding":30,"nodeSeparation":77,"seed":1},"themeCSS":".architecture-services text,.architecture-groups text{paint-order:stroke;stroke:#fff;stroke-width:4px;stroke-linejoin:round}"}}%%
architecture-beta
    group host(server)[EC2]
    group jobs(cloud)[JVM Jobs] in host
    service app(server)[Spring JVM] in host
    service clocks(server)[Scheduler] in jobs
    service orders(server)[Order Jobs] in jobs
    service payments(server)[Payment Jobs] in jobs
    service replay(server)[Replay Events] in jobs
    service db(database)[MySQL] in host
    service journal(disk)[journald] in host
    service agent(server)[OTLP Agent] in host
    service cloudwatch(cloud)[CloudWatch]
    junction outputs in host
    junction tasks in jobs
    junction records in jobs

    app:R -- L:outputs
    outputs:R --> L:clocks
    outputs:T --> R:journal
    outputs:B --> R:agent
    agent:L --> R:cloudwatch
    clocks:R -- L:tasks
    tasks:T --> L:orders
    tasks:R --> L:payments
    tasks:B --> L:replay
    replay:R -- L:records
    records:B --> T:db

    align row app outputs clocks tasks payments
    align row journal orders
    align row cloudwatch agent replay records
    align column journal app agent
    align column orders payments replay
    align column records db
```

| 구성 요소 | 동작 |
| --- | --- |
| Scheduler | Spring Scheduler가 주문, 결제 및 이벤트 재처리 작업을 주기적으로 실행한다. |
| Order Jobs | 대기 주문을 만료하고 PAID에 머문 주문을 재확정한다. |
| Payment Jobs | 결제 결과를 다시 확인하고 환불 대상을 처리한다. |
| Replay Events | MySQL의 `EVENT_PUBLICATION`을 조회해 미완료 이벤트를 해당 리스너에 재제출한다. |
| journald | Spring Boot의 JSON 로그를 남긴다. |
| OTLP Agent와 CloudWatch | Micrometer 메트릭을 OTLP로 수집해 CloudWatch로 보낸다. HTTP 요청 수와 5xx 및 응답 시간, JVM 힙과 HikariCP 커넥션, SSE 활성 연결과 종료 사유를 확인한다. |

## CI/CD와 블루그린 전환

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#ffffff","fontFamily":"Apple SD Gothic Neo, Noto Sans KR, Malgun Gothic, sans-serif","fontSize":"16px"},"architecture":{"iconSize":64,"fontSize":15,"padding":30,"nodeSeparation":77,"seed":1},"themeCSS":".architecture-services text,.architecture-groups text{paint-order:stroke;stroke:#fff;stroke-width:4px;stroke-linejoin:round}"}}%%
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
