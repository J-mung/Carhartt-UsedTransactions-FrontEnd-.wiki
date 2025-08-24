<h2>1. 기술 스택</h2>
<ul>
<li>package manager는 <code>npm</code> 사용</li>
<li>Github pages로 배포</li>
</ul>


분류 | 선택 | 권장 버전 | 비고 | 설치 여부
-- | -- | -- | -- | --
런타임 | Node.js (LTS) | 22.12 | 현재 LTS. Vite 7 사용 시 Node 20.19+ 또는 22.12+ 필요. |  
빌드 툴 | Vite | 7.0.1 | React 18/19 모두 호환. 빠른 HMR. Node 20.19+ / 22.12+ 요구. | ✅
UI 프레임워크 | React | 18.3.1 | 안정 버전. (문서/가이드가 18 기준) | ✅
라우팅 | React Router Dom | 7.8.0 | v6→v7 무중단 업그레이드. React 18과 호환(19로 점진 이행 지원). | ✅
서버상태 | TanStack Query(React Query) | 5.85.3 | 무한 스크롤/캐시/동기화에 최적. 서버 상태 전용으로 사용. | ✅
전역상태(선택) | Zustand | 5.0.7 | 초기에는 미도입 권장(useState/Context로 충분). 복잡해지면 추가. | 미도입 결정
HTTP | Axios | 1.11.0 | 인터셉터로 세션/리다이렉트/에러 공통 처리. | ✅
폼 | react-hook-form | 7.62.0 | 퍼포먼스 우수, RHF + Zod 조합 추천. | 필요 시 도입
실시간 | socket.io-client | 4.8.1 | 클라/서버 동일 메이저 권장. | 채팅 개발에 필요백엔드에 문의
업로드 | react-dropzone | 14.3.8 | 드래그&드롭 멀티 업로드. | ✅
이미지 압축(선택) | browser-image-compression | 2.0.2 | 클라이언트 리사이즈/압축. | ✅
AWS SDK | @aws-sdk/client-s3 | v3 | 모듈식. 사전 서명 URL 패턴과 궁합. | ✅
품질 | ESLint / Prettier | ESLint 9.33.0 / Prettier 3.6.2 | 최신 린터/포매터 | ✅

<h2>2. 설계 페이지</h2>

<h2>3. 의논사항</h2>