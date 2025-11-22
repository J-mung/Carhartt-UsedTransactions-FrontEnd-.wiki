<h2>1. 기술 스택</h2>
<ul>
<li>package manager는 <code>npm</code> 사용</li>
<li>Cloudflare Pages로 배포</li>
</ul>


분류 | 선택 | 권장 버전 | 비고 | 설치 여부
-- | -- | -- | -- | --
런타임 | Node.js (LTS) | 22.12 | 현재 LTS. Vite 7 사용 시 Node 20.19+ 또는 22.12+ 필요. |  
빌드 툴 | Vite | 7.0.1 | React 18/19 모두 호환. 빠른 HMR. Node 20.19+ / 22.12+ 요구. | ✅
UI 프레임워크 | React | 18.3.1 | 안정 버전. (문서/가이드가 18 기준) | ✅
라우팅 | React Router Dom | 7.6.0 | v6→v7 무중단 업그레이드. React 18과 호환(19로 점진 이행 지원). | ✅
서버상태 | TanStack Query(React Query) | 5.85.3 | 무한 스크롤/캐시/동기화에 최적. 서버 상태 전용으로 사용. | ✅
전역상태(선택) | Zustand | 5.0.7 | 초기에는 미도입 권장(useState/Context로 충분). 복잡해지면 추가. | 미도입 결정
HTTP | Axios | 1.11.0 | 인터셉터로 세션/리다이렉트/에러 공통 처리. | ✅
폼 | react-hook-form | 7.62.0 | 퍼포먼스 우수, RHF + Zod 조합 추천. | 필요 시 도입
실시간 | socket.io-client | 4.8.1 | 클라/서버 동일 메이저 권장. | 채팅 개발에 필요백엔드에 문의
업로드 | react-dropzone | 14.3.8 | 드래그&드롭 멀티 업로드. | ✅
이미지 압축(선택) | browser-image-compression | 2.0.2 | 클라이언트 리사이즈/압축. | ✅
품질 | ESLint / Prettier | ESLint 9.33.0 / Prettier 3.6.2 | 최신 린터/포매터 | ✅
사용자 아이콘 | identicon | 2.3.3 | 사용자 프로필 기본 아이콘 | ✅
<h2>2. 설계 페이지</h2>

1. [아키텍처](https://github.com/J-mung/Carhartt-UsedTransactions-FrontEnd-/wiki/%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98)
2. [공통 모듈](https://github.com/J-mung/Carhartt-UsedTransactions-FrontEnd-/wiki/%EA%B3%B5%ED%86%B5-%EB%AA%A8%EB%93%88)
3. [Style](https://github.com/J-mung/Carhartt-UsedTransactions-FrontEnd-/wiki/Style)
4. [API 규격 (샘플)](https://github.com/J-mung/Carhartt-UsedTransactions-FrontEnd-/wiki/API-%EA%B7%9C%EA%B2%A9-(%EC%83%98%ED%94%8C))
5. [에러 코드 (예시)](https://github.com/J-mung/Carhartt-UsedTransactions-FrontEnd-/wiki/%EC%97%90%EB%9F%AC-%EC%BD%94%EB%93%9C-(%EC%98%88%EC%8B%9C))

<h2>3. 의논사항</h2>

1. [[HTTP method] DELETE method 의견 및 사용](https://github.com/J-mung/Carhartt-UsedTransactions-FrontEnd-/wiki/%5BHTTP-method%5D-DELETE-method-%EC%9D%98%EA%B2%AC-%EB%B0%8F-%EC%82%AC%EC%9A%A9)
2. [[키워드 알림] 통신 방식 비교 (Polling, SSE)](https://github.com/J-mung/Carhartt-UsedTransactions-FrontEnd-/wiki/%5B%ED%82%A4%EC%9B%8C%EB%93%9C-%EC%95%8C%EB%A6%BC%5D-%ED%86%B5%EC%8B%A0-%EB%B0%A9%EC%8B%9D-%EB%B9%84%EA%B5%90-(Polling,-SSE))
3.  [[Image Upload]이미지 리사이징(Resizing) with pica lib](https://github.com/J-mung/Carhartt-UsedTransactions-FrontEnd-/wiki/%5BImage-Upload%5D%EC%9D%B4%EB%AF%B8%EC%A7%80-%EB%A6%AC%EC%82%AC%EC%9D%B4%EC%A7%95(Resizing)-with-pica-lib)

<h2>4. 아카이브</h2>

1. [Cloudflare Pages 배포에 인증 추가하기](https://github.com/J-mung/Carhartt-UsedTransactions-FrontEnd-/wiki/Cloudflare-Pages-%EB%B0%B0%ED%8F%AC%EC%97%90-%EC%9D%B8%EC%A6%9D-%EC%B6%94%EA%B0%80%ED%95%98%EA%B8%B0)
2. [컴포넌트 설명](https://github.com/J-mung/Carhartt-UsedTransactions-FrontEnd-/wiki/%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8-%EC%84%A4%EB%AA%85)
3. [Vite 개발 환경에서 HTTPS 적용하기 with Proxy](https://github.com/J-mung/Carhartt-UsedTransactions-FrontEnd-/wiki/Vite-%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD%EC%97%90%EC%84%9C-HTTPS-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0-with-Proxy)
4. [Vite HTTPS 개발 환경용 OpenSSL 인증서 발급 가이드](https://github.com/J-mung/Carhartt-UsedTransactions-FrontEnd-/wiki/Vite-HTTPS-%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD%EC%9A%A9-OpenSSL-%EC%9D%B8%EC%A6%9D%EC%84%9C-%EB%B0%9C%EA%B8%89-%EA%B0%80%EC%9D%B4%EB%93%9C)
5. [React Query 응답 처리 - API 함수 vs Callback(onSuccess/onError) 역할 분리](https://github.com/J-mung/Carhartt-UsedTransactions-FrontEnd-/wiki/React-Query-%EC%9D%91%EB%8B%B5-%EC%B2%98%EB%A6%AC-%E2%80%90-API-%ED%95%A8%EC%88%98-vs-Callback(onSuccess-onError)-%EC%97%AD%ED%95%A0-%EB%B6%84%EB%A6%AC)
6. [Identicon library로 랜덤 프로필 이미지 생성하기](https://github.com/J-mung/Carhartt-UsedTransactions-FrontEnd-/wiki/Identicon-library%EB%A1%9C-%EB%9E%9C%EB%8D%A4-%ED%94%84%EB%A1%9C%ED%95%84-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%83%9D%EC%84%B1%ED%95%98%EA%B8%B0)