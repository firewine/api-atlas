---
locale: "ko"
sourceId: "alpaca-activity-sse-missing-net-amount"
sourceRevision: "3d29368d801f3e931b2b50ad083934e348c8c5374d25e6a8266fbffc124e84ad"
translationReviewedAt: "2026-12-12"
title: "Alpaca Activity SSE 정산액 누락: 0으로 기록하지 않고 대사하기"
h1: "Alpaca Activity SSE 정산액 누락: 0으로 기록하지 않고 대사하기"
description: "원장 반영과 스트림 재개 위치를 분리해 누락 수수료를 보존하고 재수신 중복을 막습니다."
summary: "Broker 활동 금액이 비어 있으면 보류합니다. 수신 순서를 나타내는 키와 원장 반영의 중복을 막는 키는 다릅니다."
linkLabel: "Alpaca Broker SSE 정산액 누락과 재수신 처리"
verificationNote: "2026-12-12에 Alpaca 공지와 명세를 확인했습니다. 재수신 순서는 오프라인 예시이며 실제 백필 응답이나 DB 내구성 검증은 아닙니다."
---

## 증상

[Alpaca의 12월 4~5일 장애 공지](https://alpaca.statuspage.io/incidents/rdrx4t6p9qb9)에 따르면 `GET /v2beta1/events/activities`의 일부 메시지에서 정산액이 빠졌습니다. 저널·입금·수수료의 `net_amount` 누락이 보고됐지만 Alpaca 자체 원장과 거래는 정상이라고 밝혔습니다. 수신 측이 누락을 이미 반영한 것으로 처리하면 실제 금액을 놓칠 수 있습니다.

## 원인

[공식 Broker Activity SSE 명세](https://docs.alpaca.markets/us/docs/activity-sse)에서 `event_id`는 재개 커서, `ref_id`는 활동 중복 방지 키입니다. 백필은 과거 `at` 시각을 유지한 채 뒤늦게 도착할 수 있습니다. 명시적 0인 주식 이동과 누락은 다릅니다. 공식 수수료 예시는 가격과 수량이 0이지만 정산액은 음수입니다.

## 안전한 해결

마지막 안전한 `event_id`를 `since_id`로 재개합니다. 누락을 건너 진행하려면 원문 보류 기록과 수신 커서를 한 트랜잭션으로 저장하고, 금액은 반영 완료로 표시하지 않습니다. 그렇지 않으면 마지막 안전 커서를 유지합니다. `since`·`until`로 업무 시각 범위를 좁혀 재조회하거나 지원되는 공식 계좌 활동과 대사합니다. 이미 반영한 ID에 다른 금액이 들어오면 덮어쓰지 말고 정정 근거를 확인합니다. 원장과 반영 키도 함께 저장합니다. 아래는 입력 형식을 검증한 뒤 쓰는 판정 예시입니다.

```python
from decimal import Decimal

def route(receipt, applied):
    # Illustrative decision only; no database writes or network requests.
    key = (receipt["account_id"], receipt["ref_id"])
    raw = receipt.get("net_amount")
    if raw is None:
        return "pending", key, None
    amount = Decimal(raw)
    if not amount.is_finite():
        return "pending", key, None
    booking = (receipt["currency"], amount)
    if key in applied:
        return ("duplicate" if applied[key] == booking else "reconcile"), key, None
    return "apply", key, booking
```

## 검증

2026-12-12에 Alpaca 공지와 명세를 확인했습니다. 재수신 순서는 오프라인 예시이며 실제 백필 응답이나 DB 내구성 검증은 아닙니다.

누락 수수료는 보류하고 별개의 0 달러 주식 이동은 비현금 활동으로 처리합니다. 수수료 −0.02달러를 나중에 받으면 한 번만 반영합니다. 동일 응답 반복은 무시하고 같은 활동의 다른 금액은 대사 대상으로 남깁니다.

## 한계

Market Data REST v2 권한과 별개의 Broker API입니다. 제공사의 백필 완료는 각 파트너 원장이 복구됐다는 뜻이 아닙니다. 인증 실응답, 재전송 ID, GetBeta 연동, 플랜별 권한은 확인하지 않았습니다.
