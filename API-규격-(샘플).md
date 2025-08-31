## 개요

- 칼하트 중고거래 웹 사이드 프로젝트에서 사용할 API 규격서 입니다.
- BE와 협의하여 규격 확정 예정

## 내용

### #1 요약

| 항목 | 규칙 |
| --- | --- |
| 베이스 URL | [https://api/.](https://api.example)[example.com/path](http://example.com/path) |
| 인증 | `Cookie: JSESSIONID=<세션ID>`
(세션 유효기간: 서버 설정에 따름, 기본적으로 30분 ~ 60분 정도,
요청 시 갱신 가능) |
| 시간 포맷 | **UTC ISO-8601** (`2025-08-15T06:00:00Z`) — Asia/Seoul 변환해서 사용 |
| 표준 성공/실패 | `{ success: true, data, meta }` /
`{ success: false, error: {code, message, details[] }, meta}` |
| 요청 식별 | `X-Request-Id` (양쪽 로깅에 기록, 로그 추적에 사용) |
| http method | `GET` / `POST` / `DELETE` / … |

### #2 표준 성공/실패 가이드 (샘플)

1. **`application/json` 형태로 요청 및 응답 생성**
2. **요청에 대한 응답은 모두 `200` 코드 사용**
    - json에서 `success` 속성으로 성공/실패 판단
    - 성공 시, `data` 속성 추가
    - 실패 시, `error` 속성 추가
3. **[ 에러 코드 가이드 (샘플) ]**
    
    
    | 코드 | 의미 | 프런트 처리 |
    | --- | --- | --- |
    | `AUTH_TOKEN_EXPIRED` | 액세스 만료 | 리프레시 후 재시도 |
    | `AUTH_INVALID_CREDENTIALS` | 로그인 실패 | 폼 에러 표시 |
    | `TASK_NOT_FOUND` | 작업 없음 | 404 화면/토스트 |
    | `TASK_TITLE_INVALID` | 제목 검증 실패 | 필드 하이라이트 |
    | `RATE_LIMIT_EXCEEDED` | 레이트 리밋 | `Retry-After` 대기 후 재시도 |
    | `CONFLICT_EDIT` | 동시 수정 경합 | 최신 버전 머지/재시도 안내 |
    |  |  |  |
4. **[ HTTP 상태 매핑 (샘플) ]**
    
    
    | code 예시 | 상황 | HTTP |
    | --- | --- | --- |
    | `AUTH_REQUIRED`, `AUTH_TOKEN_EXPIRED` | 인증 필요 | 401 |
    | `FORBIDDEN` | 권한 없음 | 403 |
    | `NOT_FOUND` | 리소스 없음 | 404 |
    | `CONFLICT_EDIT`, `DUPLICATE` | 중복/경합 | 409 |
    | `VALIDATION_ERROR` | 의미적 유효성 실패 | 422 |
    | `RATE_LIMIT_EXCEEDED` | 레이트 리밋 | 429 |
    | `INTERNAL_ERROR` | 서버 오류 | 500 |
5. **[ HTTP 대응 코드 부여 (샘플) ]**
    
    
    | Code | HTTP | Error message | Description |
    | --- | --- | --- | --- |
    | C001 | 401 | 접근 권한이 없습니다 | Unauthorized access |
    | C002 | 401 | 로그인 정보에 오류가 있습니다 | Invalid login credentials |
    | C003 | 403 | 사용자의 접근이 허용되지 않습니다 | Forbidden |
    | C004 | 404 | 상품을 찾을 수 없습니다 | Requested URL/product not found |
    | C005 | 400 | 잘못된 요청입니다 | Invalid content (결제 중 취소 시) |
    | C006 | 400 | 배송 처리에 실패했습니다 | Order shipment failure |
    | C007 | 408 | 요청 시간이 초과되었습니다 | Request Timeout |
    | C008 | 409 | 이미 장바구니에 있는 상품입니다 | Already in cart |
    | C009 | 422 | 입력 정보를 확인해주세요 | Unprocessable content |
    | C010 | 500 | 서버 오류가 발생했습니다 | Internal server error |
    | C011 | 500 | 상품 처리 중 오류가 발생했습니다 | Internal error due to item created/updated |
    | C012 | 503 | 일시적인 장애입니다 | Service unavailable |
    | C013 | 400 | 서비스 요청 파라미터 오류입니다 | Parameter error |
6. **`data`는 비즈니스 데이터를 담음**
7. **`meta`는 요청 추적, 페이징(Paging) 정보 등과 같은 응답/요청을 이해하기 위한 부가 정보를 담음**

### #3 실제 예시

성공 응답 (단건 / 목록 / 비동기)

```json
// 200 단건
{
	"success": true,
	"data": { ... },
	"meta": {
		"requestId": "req_123"
		}
	}
}

// 200 목록 (페이징)
{
  "success": true,
  "data": [{ ... }],
  "meta": {
    "requestId": "req_456",
    "page": 1,
    "pageSize": 20,
    "totalItems": 132,
    "totalPages": 7,
    "hasNext": true
  }
}

// 201 생성됨
{ 
	"success": true,
	"data": { 
		"id": "..." 
	}, 
	"meta": { 
		"requestId": "req_789" 
	} 
}
```

실패 응답 (필드 검증/권한/경합)

```json
// 공통 에러 스키마
{
  "success": false,
  "error": {
    "code": "TASK_TITLE_INVALID",           // 기계가 읽는 안정된 코드(변경 최소)
    "message": "Title must be 1-80 chars",  // 사용자용(다국어는 프런트에서 처리 권장)
    "details": [                            // 필드 단위 오류는 배열로
      { 
	      "field": "title",
	      "reason": "length",
	      "hint": "1~80"
      }
    ]
  },
  "meta": { 
	  "requestId": "req_err_1",
    "timestamp": "2025-08-15T06:13:10Z"
  }
}

```

### #4 주의사항

- 200 본문에 “success” : false의 오류를 싣지 않도록 주의
- 내부 stack trace / query / path 등 민감한 정보 노출 금지
- `message`는 개발자들 소통을 위한 용도이므로 상세하게 서술 가능
- `code`는 로직처리를 위한 용도

### #5 참고자료

1. https://developers.coupangcorp.com/hc/ko
2. https://shopping-developers.kakao.com/hc/ko/articles/4578818403343-%EC%9D%91%EB%8B%B5-%EC%BD%94%EB%93%9C-%EB%B0%8F-%EC%97%90%EB%9F%AC-%EC%BD%94%EB%93%9C
3. https://developers.naver.com/docs/serviceapi/search/shopping/shopping.md