---
locale: "ko"
sourceId: "openai-workload-identity-upload-retry-401"
sourceRevision: "7efa296765f715cb1ce1cd77a816accd1b06d65414a8950cea9c518659fe296e"
translationReviewedAt: "2026-12-27"
title: "OpenAI 파일 업로드 401 재시도: Workload Identity에서 요청 본문 보존"
h1: "OpenAI 파일 업로드 401 재시도: Workload Identity에서 요청 본문 보존"
description: "토큰 갱신 후 빈 파일이 재전송되는 Python SDK 문제와 수정 릴리스, 파일 오프셋 보존 방법을 정리합니다."
summary: "인증 갱신만으로 이미 읽은 파일 스트림이 복구되지 않습니다. 재전송은 원래 요청 본문을 보존할 수 있을 때만 수행합니다."
linkLabel: "OpenAI Workload Identity 업로드 401 재전송 보호"
verificationNote: "2026-12-27에 병합된 SDK 수정, 릴리스 버전과 재전송 검사 코드를 확인했습니다. 바이트 예시는 설명용이며 SDK 실행, 인증 교환 또는 업로드는 하지 않았습니다."
---

## 증상

[OpenAI Python Workload Identity 인증](https://github.com/openai/openai-python#workload-identity-authentication)을 사용하는 파일 업로드에서 HTTP 401이 발생할 수 있습니다. [SDK PR #4441](https://github.com/openai/openai-python/pull/4441)이 다룬 결함에서는 토큰을 새로 발급받은 다음 준비된 요청을 다시 전송할 때 빈 본문이 전송될 수 있었습니다. 모든 401 또는 업로드 실패의 원인이 동일하다는 뜻은 아닙니다.

## 원인

파일 객체에는 읽기 위치가 있고 일회성 반복자는 이미 소진됐을 수 있습니다. 토큰을 갱신해도 요청 바이트는 복구되지 않습니다. 파일이 seek를 지원하더라도 처음 위치가 0이라는 보장은 없으며 멀티파트의 모든 파일을 다시 읽을 수 있어야 합니다. 인증 갱신 성공을 파일 전달 성공으로 해석하거나 첫 요청 실패만으로 재전송을 허용하지 않습니다.

## 안전한 해결

수정이 포함된 호환 버전을 사용합니다. [v3.73.0 릴리스](https://github.com/openai/openai-python/releases/tag/v3.73.0)에 2026년 12월 16일 병합된 수정이 포함됐습니다. [해당 버전의 구현](https://github.com/openai/openai-python/blob/v3.73.0/src/openai/_base_client.py)은 파일을 다시 읽을 수 있는지, 원래 오프셋 복구가 성공했는지 검사합니다. 재전송 불가능한 경우에는 빈 파일을 보내지 않고 최초 401을 반환합니다. 재현 가능한 바이트 또는 의도한 위치에서 연 파일을 사용하고, 애플리케이션 자체 재시도도 요청 재현 가능성·재시도 조건·횟수 제한을 확인합니다. 다음 코드는 오프라인 바이트 예시로 SDK 구현을 대체하지 않습니다.

```python
from io import BytesIO
from hashlib import sha256

body = BytesIO(b"header:payload")
start = body.tell() + len(b"header:")
body.seek(start)
first = body.read()
assert first == b"payload"
assert body.read() == b""  # already consumed
body.seek(start)
assert body.tell() == start
assert sha256(body.read()).digest() == sha256(first).digest()
```

## 검증

2026-12-27에 병합된 SDK 수정, 릴리스 버전과 재전송 검사 코드를 확인했습니다. 바이트 예시는 설명용이며 SDK 실행, 인증 교환 또는 업로드는 하지 않았습니다.

PR 작성자는 동기·비동기, 일회성 스트림, 멀티파트, seek 실패 및 0이 아닌 초기 위치의 회귀 검증을 기록했습니다. 적용 시 로컬 전송 계층에서 첫 응답을 합성 401로 만들어 재시도 본문과 최초 파일 조각의 바이트 일치를 확인합니다. 소진된 재전송 불가능 스트림은 두 번째 요청이 없어야 합니다. 재시도 제한과 응답 정리도 확인합니다. API가 파일 크기 또는 콘텐츠 조회를 지원한다면 의도한 바이트와 비교하며 체크섬 제공을 단정하지 않습니다.

## 한계

해당 결함은 OpenAI Python SDK의 Workload Identity 인증 갱신 경로입니다. API 키 전용 클라이언트, 다른 인증 경로의 Azure OpenAI 클라이언트, 다른 SDK 또는 모든 파일 엔드포인트에 동일한 문제가 있다는 근거는 없습니다. 최초 영향 버전, 클라우드·플랜별 권한은 미확인입니다. 실제 인증 설정, 업로드, 과금, 원격 파일 무결성은 검증하지 않았습니다.
