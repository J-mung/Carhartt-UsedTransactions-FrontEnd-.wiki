## 개요

- API 규격을 정의하며 `DELETE` method도 사용할 수 있으면 좋겠다는 의견
- `DELETE` method는 서버의 리소스를 제거할 수 있다는 점에서 보안상 취약하다는 얘기를 들음
    - 자료 확인 후 추후 답변 드린다고 안내
- 확인 결과, 적절한 인증과 권한 확인 절차가 있다면 문제 없음
- **시도해보자**

## 내용

### #1 `DELETE` 메소드는 정말 위험할까?

- MDN에서 서버 상태에 따른 “안전함”을 정의하는 개념이 있음
- 요청을 서버로 전송할 때 서버의 리소스를 변경하지 않는 method라면 “안전” 그렇지 않으면 “위험”으로 보는 개념
    - https://developer.mozilla.org/ko/docs/Glossary/Safe/HTTP
- 그런데 `POST`도 서버의 리소스를 변경 하는데 `POST`는 왜 허용하는 걸까?
    - 안전하지 않는다는 이유로 사용하지 않는다면 어떻게 API를 만들어 낼 수 있을까

### #2 `POST`는 필수 `DELETE`는 선택

 **[ `POST` 는 새로운 리소스를 생성 해주는 측면에서 필수 ]**

- 수정을 “새로운 상태로 생성”한다는 측면으로 바라 본다면 `PUT` 대체 가능
- 삭제를 “공란의 상태로 생성”한다는 측면으로 바라 본다면  `DELETE` 대체 가능
- 일종의 말장난..

 **[ `DELETE`는 리소스를 삭제하는 명확한 목적과 용도로 사용 ]**

- 다르게 말하면 삭제만 가능하다는 의미
- 서버에 `DELETE` method를 허용한다면 외부 공격자에 의해서 데이터가 삭제될 수 있는 여지가 있다고 함
- 극소수의 API에서만 `DELETE`를 사용하면 괜찮지 않을까란 질문이 나올 수 있는데, 그렇지 않다고 대답할 수 있음
    - `DELETE` method를 사용하는 API가 단 1개 있다고 하더라도 이를 위해서 `DELETE` 요청을 방화벽에서 통과시켜 줘야 함
    - 이를 인지한 외부 공격자는 API를 변조해서 `DELETE` 요청을 날릴 수 있게 되는 것
- [따라서 많은 서버들은 GET  / POST 이외의 method들은 원천 차단함](https://injun-woo30000.gitbook.io/growth-log/i-learned/general/sdk-api)
    <img width="780" height="228" alt="image" src="https://github.com/user-attachments/assets/51d0e12f-63d6-4fdf-8e03-4d606018a46d" />   

### #3 지금은 다르지 않을까?

**[ 어쩌면 `DELETE`는 위험하다는 얘기가 낡은 것이지 않을까? ]**

- 그때는 맞을 수 있지만 지금은 아닐 수 있지 않을까?
- 보안이 취약하다면 `POST`는 보안에 안전할까?
    - 동일하게 위험함
    - 그렇기 때문에 **인증/인가 정보**를 같이 담아서 보내는 것
- [method로 보안 취약점을 구별하지 않음](https://www.inflearn.com/community/questions/1614082/put-delete-%EB%93%B1%EC%9D%98-http-%EB%A9%94%EC%86%8C%EB%93%9C-%EC%A7%88%EB%AC%B8%EC%9E%88%EC%8A%B5%EB%8B%88%EB%8B%A4?srsltid=AfmBOooslhtbjgjEKTfVz8qg8KZzlr0UdwJseaC9zif7CpxvRvDT_tzr)
    <img width="666" height="318" alt="image" src="https://github.com/user-attachments/assets/4a0bf4ff-b9ed-4b4d-b6b5-1400eebd9fec" />

- `DELETE`도 `POST`와 마찬가지로 인증/인가 정보를 보낼 수 있으면 되지 않을까?
    - [Request Header에 담을 수 있다고 함](https://humblego.tistory.com/18)

## 결론

> **한 번 시도해도 되겠다.**
>
> **참고)**
> https://humblego.tistory.com/18
>