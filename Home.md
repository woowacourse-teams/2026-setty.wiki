<div align="center">
  <img src="https://raw.githubusercontent.com/woowacourse-teams/2026-setty/main/client/public/setty-favicon.svg" alt="SETTY 로고" width="72" />
  <h1>SETTY Wiki</h1>
  <p>중고 가구를 고르는 순간, 배송까지 생각합니다.</p>
  <p>문제 정의부터 구매·배송 흐름의 구현과 검증까지, SETTY의 기록</p>
  <p>
    <a href="https://github.com/woowacourse-teams/2026-setty">GitHub</a>
    &nbsp;·&nbsp;
    <a href="https://github.com/woowacourse-teams/2026-setty/blob/main/README.md">README</a>
    &nbsp;·&nbsp;
    <a href="https://github.com/woowacourse-teams/2026-setty/wiki/SETTY의-실서비스-운영-보류-배경">운영 보류 배경</a>
  </p>
</div>

---

## 🪑 프로젝트 소개

SETTY는 중고 가구의 구매와 배송 신청을 하나의 흐름으로 연결하는 서비스입니다. 구매자가 판매자와 운송 서비스를 오가며 조율하는 부담을 줄이기 위해, 매물 탐색부터 예상 배송비 확인, 결제와 배송 요청까지 이어지는 흐름을 구현했습니다.

이 위키에서는 서비스를 만들며 내린 결정과 그 배경을 안내합니다. 서비스 소개와 코드 구성은 README에서, 운영 범위와 검증의 한계는 운영 보류 배경 문서에서 확인할 수 있습니다.

## 🧭 실서비스 운영 보류

> [!IMPORTANT]
> 직접 운반의 법적 조건, 거래·운송 중개에 필요한 운영 요건, 초기 매물 확보 경로의 제약을 고려해 **실서비스 운영을 보류했습니다.**
> 프로젝트 기간에는 구매부터 배송 완료까지의 시스템 구현과 테스트 환경의 검증에 집중했습니다.

| 현재 판단 | 범위 |
| :-- | :-- |
| **채택** | 구매·배송의 전체 흐름 구현, 테스트 결제와 가상 시나리오를 통한 검증 |
| **보류** | 실제 대금 결제와 가구 운송을 수반하는 실거래 운영 |
| **비범위** | 실제 용달 업체 연동과 정산금 계좌 지급 |

테스트 환경에서의 흐름 검증과 별개로, 실사용자의 결제 전환율과 해결책의 효과는 아직 검증하지 않았습니다.

→ [실서비스 운영 보류 배경과 현재 검증 범위](https://github.com/woowacourse-teams/2026-setty/wiki/SETTY의-실서비스-운영-보류-배경)

## 📖 README 인덱스

| 주제 | 확인할 내용 |
| :-- | :-- |
| [가구 거래가 멈추는 지점](https://github.com/woowacourse-teams/2026-setty#-가구-거래가-멈추는-지점) | 중고 가구 거래에서 운송과 최종 비용이 만드는 불편 |
| [한 흐름에서 끝내는 구매](https://github.com/woowacourse-teams/2026-setty#-한-흐름에서-끝내는-구매) | 매물 발견부터 결제·배송 요청까지의 흐름과 현재 구현 범위 |
| [저장소 둘러보기](https://github.com/woowacourse-teams/2026-setty#%EF%B8%8F-저장소-둘러보기) | 웹·Android·기사 앱·서버의 역할과 기술 구성 |
| [코드에서 확인하는 핵심 흐름](https://github.com/woowacourse-teams/2026-setty#코드에서-확인하는-핵심-흐름) | 배송비 계산, 매물 상세, 결제 화면과 배송 정책 |
| [이벤트 지도와 토폴로지](https://github.com/woowacourse-teams/2026-setty#이벤트-지도와-토폴로지) | 서비스에 구현된 이벤트 흐름과 연결 구조 |

## 🗂️ 정책·협업·검증 문서

| 문서 | 확인할 내용 |
| :-- | :-- |
| [서비스 정책](https://github.com/woowacourse-teams/2026-setty/blob/main/docs/policy/README.md) | 주문·결제·배송·판매 완료·정산의 규칙과 미정 항목 |
| [기사 앱 문서](https://github.com/woowacourse-teams/2026-setty/blob/main/apps/docs/README.md) | 앱 구조, API 매핑과 확인할 사항 |
| [결제 전환 시나리오 테스트](https://github.com/woowacourse-teams/2026-setty/blob/main/scripts/payment-conversion/README.md) | 테스트 계정·매물 준비, 시나리오와 실행 방법 |
| [유저 데이터 리포트](https://conscious-garlic-b97.notion.site/3eb2dbc171878094a3a0d075fa917ae1?source=copy_link) | 스프린트별 가상 시나리오, 관측 결과와 해석 범위 |
| [CI 워크플로](https://github.com/woowacourse-teams/2026-setty/blob/main/.github/workflows/ci.yml) | 서버 테스트와 웹 타입 검사 |