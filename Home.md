<div align="center">
  <img src="https://raw.githubusercontent.com/woowacourse-teams/2026-setty/main/client/public/setty-favicon.svg" alt="SETTY 로고" width="72" />
  <h1>SETTY</h1>
  <p><strong>중고 가구를 고르는 순간, 배송까지 생각합니다.</strong></p>
  <p>
    <a href="https://github.com/woowacourse-teams/2026-setty">저장소</a> |
    <a href="https://github.com/woowacourse-teams/2026-setty/wiki/Setty-시스템-아키텍처">Setty 시스템 아키텍처</a>
  </p>
</div>

---

## 🪑 가구 거래가 멈추는 지점

당근의 [2025 연말결산](https://about.daangn.com/company/pr/archive/%EB%8B%B9%EA%B7%BC-2025-%EC%97%B0%EB%A7%90%EA%B2%B0%EC%82%B0-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EA%B3%B5%EA%B0%9C/)에서 **가구 및 인테리어는 나눔이 가장 많았던 물품 카테고리**였습니다. 이 자료만으로 나눔의 원인을 단정할 수는 없습니다. SETTY는 가구 거래에서 가격만큼이나 운송을 결정하기 어렵다는 문제에 주목합니다.

가구는 부피와 무게 때문에 구매 후 운송 계획이 필요합니다. 차량이 없는 구매자는 마음에 드는 매물을 발견해도 판매자와 일정을 맞추고, 운송 견적을 받고, 운송을 별도로 신청해야 합니다. 저렴한 매물을 찾은 뒤에도 **최종 비용과 배송 가능 여부를 바로 알기 어렵습니다.**

결제까지 걸리는 시간도 이 흐름을 설계할 때 고려했습니다.
Stripe의 2022년 일반 전자상거래 결제 조사에서 아시아 태평양 응답자의 49%는 3분, 북미의 52%와 유럽의 62%는 2분이 지나면 구매를 포기한다고 답했습니다. ([아시아 태평양](https://stripe.com/guides/state-of-asia-pacific-checkouts-2022), [북미](https://stripe.com/guides/state-of-north-american-checkouts-2022), [유럽](https://stripe.com/guides/state-of-european-checkouts-2022))

SETTY는 구매자가 판매자와 운송 서비스를 오가며 직접 조율해야 하는 단계를 줄입니다.

## 🛒 한 흐름에서 끝내는 구매

1. **발견** 단계에서 중고 가구 매물을 둘러보고 상세 정보를 확인합니다.
2. **확인** 단계에서 매물 가격과 예상 배송비 및 총 결제 금액을 함께 봅니다.
3. **결제** 단계에서 가구 비용과 배송비를 한 번에 결제합니다.
4. **배송** 단계에서는 결제 확정 후 배송 요청이 생성됩니다. 배송원이 요청 목록에서 직접 수락해 배송을 진행합니다.

> [!NOTE]
> 예상 배송비는 가구 부피와 판매자 및 구매자 동네 사이의 도로 거리로 계산합니다. 기본 10,000원에 부피 구간이 오를 때마다 10,000원을 더합니다. 거리가 3km를 넘으면 3km마다 5,000원을 더합니다. 도로 거리는 서울 행정동 사이를 기준으로 계산합니다.

## 🧭 현재 운영 범위

> [!IMPORTANT]
> 실거래 운영은 보류했습니다. 구매부터 배송 완료까지의 흐름을 구현하고 테스트 결제와 가상 시나리오로 검증했습니다.

[실서비스 운영 보류 배경과 현재 검증 범위](https://github.com/woowacourse-teams/2026-setty/wiki/SETTY의-실서비스-운영-보류-배경)

## 🗂️ 저장소 둘러보기

| 경로 | 역할 | 기술 |
| :-- | :-- | :-- |
| [`client/`](https://github.com/woowacourse-teams/2026-setty/tree/main/client/) | 구매자와 판매자 및 배송원 모바일 웹, 매물 탐색과 결제, 배차 수락과 배송 처리 | React와 TypeScript 및 Webpack |
| [`android/`](https://github.com/woowacourse-teams/2026-setty/tree/main/android/) | Android 앱의 매물 탐색과 판매자 화면. 미배포 | Kotlin, Jetpack Compose |
| [`apps/driver/`](https://github.com/woowacourse-teams/2026-setty/tree/main/apps/driver/) | 기사 앱, 요청 수락부터 배송 완료까지 | Expo와 React Native 및 TypeScript |
| [`server/`](https://github.com/woowacourse-teams/2026-setty/tree/main/server/) | 회원과 매물, 주문과 결제 및 배송 API | Java 21과 Spring Boot 및 MySQL |

### 코드에서 확인하는 핵심 흐름

- [배송비 계산](https://github.com/woowacourse-teams/2026-setty/blob/main/server/src/main/java/setty/deliveryfee/DeliveryFeeService.java)에서 가구 부피 구간과 동네 사이 거리로 예상 배송비를 계산합니다. 부피 구간은 [배송비 정책](https://github.com/woowacourse-teams/2026-setty/blob/main/server/src/main/java/setty/platform/listing/domain/DeliveryFeePolicy.java)이 정합니다.
- [매물 상세](https://github.com/woowacourse-teams/2026-setty/blob/main/client/src/features/listingdetail/FurnitureDetailScreen.tsx)에서 매물 가격, 배송비, 총액을 함께 표시합니다.
- [결제 화면](https://github.com/woowacourse-teams/2026-setty/blob/main/client/src/features/payment/PaymentScreen.tsx)에서 주문을 생성하고 결제 위젯을 엽니다.
- [배송 정책](https://github.com/woowacourse-teams/2026-setty/blob/main/docs/policy/delivery.md)에서 결제 확정 이후 배송 요청과 상태 전이를 정의합니다.

## 📚 정책과 검증 자료

| 문서 | 확인할 내용 |
| :-- | :-- |
| [서비스 정책](https://github.com/woowacourse-teams/2026-setty/blob/main/docs/policy/README.md) | 주문과 결제 및 배송부터 판매 완료와 정산까지의 정책 |
| [기사 앱 문서](https://github.com/woowacourse-teams/2026-setty/blob/main/apps/docs/README.md) | 앱 구조와 API 매핑 |
| [결제 전환 시나리오 테스트](https://github.com/woowacourse-teams/2026-setty/blob/main/scripts/payment-conversion/README.md) | 테스트 계정과 매물 준비 및 시나리오 실행 방법 |
| [유저 데이터 리포트](https://conscious-garlic-b97.notion.site/3eb2dbc171878094a3a0d075fa917ae1?source=copy_link) | 스프린트별 가상 시나리오 및 관측 결과와 해석 범위 |
| [CI 워크플로](https://github.com/woowacourse-teams/2026-setty/blob/main/.github/workflows/ci.yml) | 서버 테스트와 웹 타입 검사 |
