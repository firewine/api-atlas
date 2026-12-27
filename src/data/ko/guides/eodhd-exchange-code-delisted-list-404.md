---
locale: "ko"
sourceId: "eodhd-exchange-code-delisted-list-404"
sourceRevision: "dc302f9197f4ff5688cb127b88c5e23904b27cb08f464072d9e3e3a3f98ac3cd"
translationReviewedAt: "2026-12-27"
title: "EODHD Exchange Not Found 404: 거래소 코드와 상장폐지 목록 검증"
h1: "EODHD Exchange Not Found 404: 거래소 코드와 상장폐지 목록 검증"
description: "지원 거래소 코드, 활성·폐지 조회 범위, 정상 응답에서 빠진 종목을 구분해 종목 목록 수집 오류를 방지합니다."
summary: "한국 시장은 KO·KQ로 조회합니다. 미지원 코드의 404와 정상 응답에서 누락된 종목은 서로 다른 문제입니다."
linkLabel: "EODHD 거래소 코드 404 및 상장폐지 목록 검증"
verificationNote: "2026-12-27에 공급자 거래소 코드, HTTP 상태와 목록 필터 문서를 대조했습니다. 코드는 오프라인 계획 예시이며 실제 API 호출 또는 수집 완료 검증이 아닙니다."
---

## 증상

한국 종목 마스터 수집기가 `/api/exchange-symbol-list/KS?delisted=1`을 요청해 HTTP 404를 받으면 같은 경로를 계속 재시도할 수 있습니다. [공식 거래소 목록](https://eodhd.com/list-of-stock-markets)의 한국 거래소는 `KO`(유가증권시장), `KQ`(코스닥)입니다. [종목 목록 API 문서](https://eodhd.com/financial-apis/exchanges-api-list-of-tickers-and-trading-hours)는 미지원 거래소 오류와 HTTP 200에서 일부 필터 대상 종목이 누락되는 경우를 구분합니다.

## 원인

공급자별 거래소 코드와 MIC는 서로 대체할 수 없습니다. 한국의 두 항목은 XKRX로 표시되어 MIC만으로는 두 목록 범위를 구분할 수 없습니다. `delisted=1`은 활성 종목에 폐지 종목을 더하지 않고 폐지 목록만 선택합니다. 종목 필터에서 누락된 결과는 오류 없이 반환될 수 있으며 과거 종목 식별·상장 이력을 입증하지 않습니다.

## 안전한 해결

권한이 있는 토큰으로 `/api/exchanges-list/`를 먼저 조회해 지원 코드와 확인일을 보관합니다. 각 거래소의 `/api/exchange-symbol-list/{exchangeCode}`에 JSON 형식, `delisted=0`과 `delisted=1`을 각각 요청합니다. 응답 형식·건수·요청 종목을 대조한 후 범위별 완료 상태를 기록합니다. 404이면 현재 목록과 계약을 확인하고 임의로 다른 시장에 연결하지 않습니다. 거절된 범위를 성공한 빈 목록으로 기록하거나, 종목 식별 및 유효일 근거 없이 과거 이력을 삭제하지 않습니다. [공식 문서](https://eodhd.com/financial-apis/exchanges-api-list-of-tickers-and-trading-hours)상 모든 플랜에서 요청당 1회 사용량이며 실제 계정 권한과 데이터 이용 조건은 별도입니다.

```python
def korean_list_queries(exchange_rows):
    supported = {row["Code"].upper() for row in exchange_rows}
    required = {"KO", "KQ"}
    if not required.issubset(supported):
        raise ValueError("Required exchange code missing; review coverage")
    return [(code, {"fmt": "json", "delisted": flag})
            for code in sorted(required) for flag in (0, 1)]

def missing_symbols(requested, response_rows):
    # Use within one exchange and one filter scope, not as delisting evidence.
    return set(requested) - {row["Code"] for row in response_rows}

assert len(korean_list_queries([{"Code": "KO"}, {"Code": "KQ"}])) == 4
assert missing_symbols(["TEST1", "TEST2"], [{"Code": "TEST1"}]) == {"TEST2"}
```

## 검증

2026-12-27에 공급자 거래소 코드, HTTP 상태와 목록 필터 문서를 대조했습니다. 코드는 오프라인 계획 예시이며 실제 API 호출 또는 수집 완료 검증이 아닙니다.

정상 대조군은 KO·KQ의 활성 및 폐지 조회 네 건을 계획합니다. KQ가 없는 목록은 수집 계획을 차단하고 TEST2 누락은 미확정으로 남깁니다. 확인한 지원 목록에 없는 KS를 성공으로 처리하지 않습니다. 과거 기록 병합 전 식별자·시장·유효일을 별도로 대조합니다.

## 한계

지원 거래소 목록은 변경될 수 있습니다. 인증 요청, 공급자 장애 원인, 실제 목록 완전성, 과거 식별 연속성과 폐지일을 독립적으로 검증하지 않았습니다. 예시는 실제 호출이나 금융 데이터 저장을 하지 않습니다. 가상·통합 거래소 또는 필터 범위는 엔드포인트별로 확인해야 합니다.
