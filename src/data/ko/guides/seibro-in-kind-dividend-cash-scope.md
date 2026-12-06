---
locale: "ko"
sourceId: "seibro-in-kind-dividend-cash-scope"
sourceRevision: "283002f390fa583945bb7ef01d82986629885aaeae456c67e0a3840e7165e69d"
translationReviewedAt: "2026-12-06"
title: "SEIBRO 현물배당: 주당 평가액을 현금 합계에서 빼는 법"
h1: "SEIBRO 현물배당: 주당 평가액을 현금 합계에서 빼는 법"
description: "CJ대한통운 현물배당 사례로 주당 평가액과 실제 현금을 구분하고, 혼합 배당은 검증된 현금만 합산하는 기준을 설명합니다."
summary: "CJ대한통운 공시의 주당 3,932원은 자사주 평가액입니다. 현금 집계 전에 동일 사건을 확인하고 현금과 주식 증거를 분리해야 합니다."
verificationNote: "2026-12-06에 공시 재게시본, 커밋으로 고정한 수집 코드, 운영자의 단건 조회 기록을 대조했습니다. 이번 검토에서 SEIBRO를 호출하거나 운영 수집을 재실행하지 않았으며 계좌 입고도 확인하지 않았습니다."
linkLabel: "SEIBRO 현물배당: 주당 평가액과 현금 구분"
---

## 증상

CJ대한통운(000120)의 12월 3일 공시에는 ‘1주당 배당금 3,932원’이 있지만 발표한 배당은 **보통주 1주당 자사주 0.05715681주**입니다. 기준일은 2026년 12월 18일, 지급 예정일은 12월 31일입니다. 3,932원은 12월 2일 종가로 계산한 평가액이지 주당 현금 지급액이 아닙니다. [공시 접수번호](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261203800636) · [공시 본문 재게시](https://samara.kr/disclosure/20261203800636)

## 원인

공시 표는 현물일 때도 ‘1주당 배당금’ 칸에 숫자를 표시합니다. [기존 가이드](../eodhd-seibro-korean-dividend-source-selection/)에서 설명한 출처 선택과는 다른 문제입니다. 정상 응답을 받아도 평가액을 현금으로 잘못 분류할 수 있고, 반대로 0원이나 빈 필드만으로는 현물 여부가 확정되지 않습니다.

## 안전한 해결

발행사·종목·주식 종류·기준일이 같은 사건인지 확인하고 권리 상세나 발행사 공시로 배당 유형을 검증합니다. 순수 현물이 확인되면 현금 집계에서만 제외하고, 평가액이나 0원짜리 현금 행을 저장하지 않습니다. 혼합 배당은 검증된 현금만 합산하고 주식 교부는 별도로 봅니다. 근거가 부족하거나 현금 자료가 충돌하면 해당 사건만 보류하고 다른 정상 종목은 계속 처리합니다.

아래는 이미 검증된 사건을 분기하는 예입니다. SEIBRO 원본 필드를 해석하거나 데이터를 저장하는 코드는 아닙니다.

```python
def cash_disposition(event):
    if not event["identity_matches"] or event["cash_evidence_conflicts"]:
        return "hold", None
    if event["scope"] == "verified_in_kind_only":
        return "outside_cash_scope", None  # No zero-valued cash row.
    cash = event["verified_cash_per_share"]  # Decimal or None
    if event["scope"] in {"cash", "mixed"} and cash is not None and cash > 0:
        return "cash_component", cash
    return "hold", None
```

## 검증

2026-12-06에 공시 재게시본, 커밋으로 고정한 수집 코드, 운영자의 단건 조회 기록을 대조했습니다. 이번 검토에서 SEIBRO를 호출하거나 운영 수집을 재실행하지 않았으며 계좌 입고도 확인하지 않았습니다.

[GetBeta 수집 코드](https://github.com/firewine/getbeta/blob/699a21f33109c75a3e8cfad18f44b88b81018ad6/app/services/seibro_stock_dividend_source.py#L1004-L1021)는 `noncash_only_cash_scope_excluded`와 오류 `noncash_only_cash_scope_unverified`를 구분합니다. [운영 기록](https://github.com/firewine/getbeta/commit/bdee0318f9454d201e2c185d6effd5d10c7f47c7)의 배포 후 읽기 전용 단건 조회에서는 12월 18일 사건이 현금 집계 제외 1건, 현금 기록 0건, 보류 0건으로 처리됐습니다. 정기 수집 전체 또는 실제 계좌 입고 검증은 아닙니다.

오프라인 대조군에는 순수 현물, 현금 금액이 확인된 혼합 배당, 불명확한 0원·충돌, 다른 정상 현금 종목을 포함하세요. 각 사건이 현금 제외·현금 부분 반영·보류·정상 처리로 구분되어야 합니다.

## 한계

확인 범위는 [SEIBRO](../../apis/seibro/) 브라우저 서비스 연동입니다. 별도 [금융위원회 주식배당정보 Open API V2](https://www.data.go.kr/data/15043284/openapi.do)도 현금 지급일과 주식 교부일을 각각 제공하지만, 위 단건 조회에 쓴 경로는 아닙니다. 공개 API는 출처를 표시하는 비상업적 사용에 무료이며, 상업적 사용에는 한국예탁결제원과 별도 계약이 필요합니다. 해당 SEIBRO 경로의 공개 사용량은 확인하지 못했습니다. GetBeta 원본 링크는 저장소 접근 권한이 필요할 수 있습니다. 예정 지급일, 실제 주식 입고, 단주대금은 서로 다른 근거가 필요합니다.
