---
locale: "ko"
sourceId: "fmp-dividend-frequency-schedule-change"
sourceRevision: "4b5e7587f7c07833e7497743ed50c91038b67da7ffd3d01618af23dabe57826e"
translationReviewedAt: "2026-12-09"
title: "FMP 배당 주기 변경: 분기에서 월배당으로 바뀔 때"
h1: "FMP 배당 주기 변경: 분기에서 월배당으로 바뀔 때"
description: "MSC Income Fund(MSIF)의 배당 사례로 지급 이력과 정기배당 연환산을 분리하는 방법을 설명합니다."
summary: "FMP의 배당 주기 표시가 바뀌어도 지급 사건은 그대로입니다. MSIF 사례에서 정기·추가 배당을 보존하고 새 주기는 정기배당 연환산에만 적용합니다."
verificationNote: "2026-12-09에 FMP 변경 공지와 발행사 공시의 날짜·금액을 대조했습니다. 오프라인 계산일 뿐 FMP의 MSIF 실응답이나 GetBeta 운영 검증은 아닙니다."
linkLabel: "FMP 배당 주기 변경: 지급 이력과 연환산 분리"
---

## 증상

[MSC Income Fund(NYSE: MSIF)](https://www.sec.gov/Archives/edgar/data/1535778/000153577826000039/msif-202657xdividendpressr.htm)는 2026년 7월부터 정기배당을 분기에서 월간으로 바꿨습니다. 7월 9일 첫 월배당 주당 0.11달러에 분기 주기를 계속 적용하면 연환산 0.44달러가 나옵니다. 월 주기 기준은 1.32달러입니다. 둘 다 미래 지급을 보장하는 숫자는 아닙니다.

## 원인

[FMP의 12월 5일 공지](https://site.financialmodelingprep.com/developer/docs/changelog)에 따르면 `frequency`가 더 잦은 주기로 전환될 때 새 주기의 첫 지급 건부터 바뀝니다. 종목별 주기를 고정하면 이 전환을 놓칩니다. 지급일만으로도 사건을 식별할 수 없습니다. [5월 1일 발행사 자료](https://www.sec.gov/Archives/edgar/data/1535778/000153577826000020/msif-2026225xdividendpress.htm)는 같은 날 정기 0.35달러와 추가 0.01달러를 별도로 기록합니다.

## 안전한 해결

[Stable Dividends Company](https://site.financialmodelingprep.com/developer/docs/stable/dividends-company)의 `GET /stable/dividends?symbol=…` 연동에서 지급일·배당 유형·출처를 보존합니다. 안정적인 사건 ID가 있으면 사용하고, 없다면 지급일이나 `frequency`만으로 합치지 말고 원본 근거의 속성을 대조합니다. 정기배당 연환산에는 해당 정기 지급 건에 적용되는 주기만 사용합니다. 추가 배당은 지급 이력에 포함하되 정기배당 연환산에서 제외합니다.

```python
from decimal import Decimal

paid = [
    ("2026-05-01", "regular", Decimal("0.35")),
    ("2026-05-01", "supplemental", Decimal("0.01")),
    ("2026-07-09", "regular", Decimal("0.11")),
    ("2026-08-10", "regular", Decimal("0.11")),
    ("2026-09-09", "regular", Decimal("0.11")),
    ("2026-09-23", "supplemental", Decimal("0.03")),
]

def gross_paid_in(month):
    return sum((dps for day, _, dps in paid if day[:7] == month), Decimal("0"))

def illustrative_annual_rate(regular_dps, regular_cadence):
    periods = {"quarterly": 4, "monthly": 12}.get(regular_cadence)
    return None if regular_dps is None or periods is None else regular_dps * periods
```

## 검증

2026-12-09에 FMP 변경 공지와 발행사 공시의 날짜·금액을 대조했습니다. 오프라인 계산일 뿐 FMP의 MSIF 실응답이나 GetBeta 운영 검증은 아닙니다.

각 이벤트에 권리가 있는 1주 기준으로 5월은 0.36달러, 9월은 0.14달러입니다. [3분기 10-Q](https://www.sec.gov/Archives/edgar/data/1535778/000153577826000109/R14.htm)는 3분기에 주당 정기 0.33달러와 추가 0.03달러가 지급됐다고 기록합니다. 지급일만으로 중복을 제거하면 5월 두 건 중 하나가 사라지고, 7월 정기액에 기존 분기 주기를 적용하면 연환산이 0.44달러로 줄어듭니다. 실제 계좌 입금은 별도입니다.

## 한계

[FMP Basic](https://site.financialmodelingprep.com/pricing-plans)은 지원 종목과 호출당 5건 제한이 있습니다. MSIF가 Basic에 포함되는지, 공급자가 각 사건을 어떻게 분류하는지 또는 변경 전후 응답이 어떻게 달라졌는지는 확인하지 않았습니다.
