---
locale: "ko"
sourceId: "eodhd-delisted-etf-dividend-history"
sourceRevision: "18f35eabb12a9d9ae3cbbee2b74d66a78807c02a6080a58eeb0994ebcfb039bb"
translationReviewedAt: "2026-12-12"
title: "EODHD 청산 ETF 배당: 이력은 남기고 반복 예상만 중단하기"
h1: "EODHD 청산 ETF 배당: 이력은 남기고 반복 예상만 중단하기"
description: "BRKW 사례로 과거 분배금, 청산일, 상환대금을 서로 다른 기록으로 유지합니다."
summary: "ETF가 비활성으로 바뀌어도 과거 분배금은 유효합니다. 청산일 이후 반복 추정과 실제 현금 이력을 분리합니다."
linkLabel: "EODHD 청산 ETF 배당 이력과 반복 예상 구분"
verificationNote: "2026-12-12에 EODHD 문서와 발행사 자료를 대조했습니다. 계산은 예시이며 EODHD 실응답이나 증권사 입고 검증이 아닙니다."
---

## 증상

주간 ETF의 최근 분배금을 계속 복제하면 청산 후 예상 현금이 부풀고, 비활성 종목을 통째로 빼면 이력이 사라집니다. [발행사 공지](https://www.roundhillinvestments.com/assets/data/rh_filings/19a-notice-aapw-coiw-nvdw-pltw-tslw-amzw-metw-brkw-hoow-nflw-amdw-goow-msfw-avgw-mstw-ubew-babw-armw-cosw-gldw-gdxw-tsyw-unhw-12-7-2026.pdf#page=4)의 BRKW 2026년 12월 8일 지급분은 주당 0.195803달러입니다. [SEC 공시](https://www.sec.gov/Archives/edgar/data/1976517/000139834426020867/fp0101864-5_497.htm)상 청산 예정 시점은 12월 16일 미국 장 마감입니다.

## 원인

활성 종목 목록과 과거 현금 이력은 다른 자료입니다. 청산일은 반복 추정의 종료 기준이지, 기존 지급 기록의 삭제 기준이 아닙니다. 별도로 확인된 마지막 분배와 청산대금은 각각 기록합니다.

## 안전한 해결

[EODHD 문서](https://eodhd.com/financial-apis/delisted-stock-companies-data-2)의 `/api/exchange-symbol-list/US?delisted=1`은 비활성 종목 목록, `/api/div/{TICKER}`는 배당 이력 조회입니다. 종목 식별자와 유효일을 확인하고 기존 분배 이력을 남깁니다. 확인된 청산일 이후에는 가상 반복분만 중단합니다. 명시적으로 확인된 마지막 분배금은 결제가 늦어도 보존하고 실제 청산대금은 상환 거래로 기록합니다.

```python
from datetime import date
from decimal import Decimal

def keep_repeating_estimate(estimate_date, verified_closure_date):
    # This filter applies only to synthetic recurring estimates.
    return verified_closure_date is None or estimate_date <= verified_closure_date

past_distribution_per_share = Decimal("0.195803")
illustrative_gross_for_ten = 10 * past_distribution_per_share
assert illustrative_gross_for_ten == Decimal("1.958030")
assert not keep_repeating_estimate(date(2026, 12, 22), date(2026, 12, 16))
```

## 검증

2026-12-12에 EODHD 문서와 발행사 자료를 대조했습니다. 계산은 예시이며 EODHD 실응답이나 증권사 입고 검증이 아닙니다.

지급 자격이 있는 가상 10주의 12월 8일 세전 분배금은 1.958030달러입니다. 예시의 12월 22일 반복 예상은 제외되지만 과거 지급분은 그대로입니다. 청산 근거가 없는 다른 ETF는 같은 제한을 받지 않습니다. 확인한 것은 청산 예정 공시이며 실제 거래 종료나 계좌 입금은 확인하지 않았습니다.

## 한계

인증이 필요한 API입니다. 문서의 지원 범위는 실제 BRKW 응답이나 플랜별 권한을 보장하지 않습니다. 상환액, 계좌 결제, GetBeta 연동 여부는 미확인입니다.
