## 1. 개요
프로젝트에서 사용할 Modal 컴포넌트에 대한 사용법과 설명이 작성된 페이지 입니다.

전체적으로 Modal에 대해 간략하게 설명하자면 다음과 같습니다.

- 3개 layer로 구성 (`Header` / `Content` / `Footer`)
- 중첩 Modal 지원 (Modal 안에서 다른 Modal 호출 가능)
- 사용자 정의 버튼 그룹 지원 (확인, 등록 등 자유롭게 구성)
- Modal 스타일 일부 커스텀 지원 (`Width` / `Position`)
- Theme 시스템 연동 (전역 색상, 간격, 모션 변수 적용)
- 닫기 시 fade-out 애니메이션 적용


지금부터 프로젝트에서 컴포넌트를 사용하기 위한 사용법을 설명합니다.  
구조가 궁금하다면 3장 '컴포넌트 구조'를 참고 해주세요.

## 2. 사용법
Modal은 Context로 상태를 공유하는 Modal Provider와 Modal 인스턴스를 생성해주는 Modal Function으로 구분할 수 있습니다.

Modal 컴포넌트를 사용하기 위해서는 Provider가 제공하는 `openModal()` 메서드를 가져오고,  
Modal Function과 관련된 Prop들을 정의하여 사용하면 됩니다.

**※ 설명을 위해 렌더링 되는 컴포넌트 위치, 내용 등을 수정하여 캡쳐했습니다. 이미지는 참고만 해주세요.**

### #1 기본 Modal 예시
가장 기본이 되는 Modal 컴포넌트 예시입니다.

``` javascript
import { useModal } from '@/widgets/modal/ModalProvider';
import Modal from '@/widgets/modal/Modal';

export default function testPage() {
  const { openModal } = useModal();

  // 모달 열기 핸들러
  const handleOpenInfoModal = () => {
    openModal(Modal, {
      title: '모달 테스트',
      children: <p>모달 테스트 중입니다.</p>,
    });
  };

  return (
    <div>
      {/* 모달 버튼 */}
      <button onClick = { handleOpenInfoModal }>Modal 열기</button>
    </div>
  );
}
```
<img width="1470" height="920" alt="스크린샷 2025-10-10 오후 3 16 00" src="https://github.com/user-attachments/assets/a98f0552-f01e-4035-8e4b-f46ff6a2dc3a" />

### #2 즁첩 Modal
Modal의 Content(children)에 새로운 Modal 열기 핸들러를 추가하는 것으로 Modal 중첩을 이용할 수 있습니다.

``` javascript
import { useModal } from '@/widgets/modal/ModalProvider';
import Modal from '@/widgets/modal/Modal';

export default function testPage() {
  const { openModal } = useModal();

  // 중첩 모달 열기 핸들러
  const handleOpenStackInfoModal = () => {
    openModal(Modal, {
      title: '중첩 모달',
      children: (
        <p> 중첩 모달입니다.</p>
      )
    });
  };

  // 모달 열기 핸들러
  const handleOpenInfoModal = () => {
    openModal(Modal, {
      title: '모달 중첩 테스트',
      children: (
        <>
          <p>모달 중첩 테스트 중입니다.</p>
          <button onClick={ handleOpenStackInfoModal }>중첩 모달 열기</button>
        </>
      ),
    });
  };

  return (
    <div>
      {/* 모달 버튼 */}
      <button onClick = { handleOpenInfoModal }>Modal 열기</button>
    </div>
  );
}
```
<img width="1470" height="920" alt="스크린샷 2025-10-10 오후 2 45 33" src="https://github.com/user-attachments/assets/bda57bee-17af-4f5e-86c7-cff866a83b8e" />

### #3 사용자 정의 버튼 그룹
Modal 컴포넌트의 buttons prop을 활용하면 사용자 정의 버튼을 추가할 수 있습니다.

사용자 정의 버튼의 클릭 핸들러가 동작한 이후에 Modal이 닫히도록 설계 됐습니다.  
따라서 버튼 고유의 동작이 제대로 완료 됐는지는 **직접 확인해야 합니다.**

``` javascript
// buttons 리스트 객체 prop
label: 버튼 라벨 // String
variant: 버튼 종류 // String / 자세한 종류는 Button 컴포넌트 참고
onClick: 버튼 클릭 핸들러 // Function
```

``` javascript
import { useModal } from '@/widgets/modal/ModalProvider';
import Modal from '@/widgets/modal/Modal';

export default function testPage() {
  const { openModal } = useModal();

  // 모달 열기 핸들러
  const handleOpenInfoModal = () => {
    openModal(Modal, {
      title: '모달 테스트',
      children: <p>모달 테스트 중입니다.</p>,
      // 사용자 정의 버튼 그룹 정의
      buttons: [
        {
          label: '확인',
          variant: 'standard-primary',
          onClick: () => console.log('확인 버튼 클릭'),
        },
      ],
    });
  };

  return (
    <div>
      {/* 모달 버튼 */}
      <button onClick = { handleOpenInfoModal }>Modal 열기</button>
    </div>
  );
}
```
<img width="1470" height="920" alt="스크린샷 2025-10-10 오후 2 44 51" src="https://github.com/user-attachments/assets/cd4c2972-cb03-40d5-8f57-67a6a98879ec" />

### #4 기타
- width 지정 (기본 `350px`)
- center 지정 (기본 Top 10%)
<img width="1470" height="920" alt="스크린샷 2025-10-10 오후 2 48 23" src="https://github.com/user-attachments/assets/01fa66ee-c5bf-4d96-8b36-3cfe0cf8e005" />

- Modal Content 최대 height 및 scroll 강제
<img width="1470" height="920" alt="스크린샷 2025-10-10 오후 2 47 05" src="https://github.com/user-attachments/assets/3c766ff0-bdfb-44b5-a8ef-617f8f87adb8" />

- `className` prop을 통해 스타일 지정 가능

## 3. 컴포넌트 구조
### #1 Modal Provider
Modal을 어디서든 사용하기 위해 Context를 사용합니다.  
관련 커스텀 훅을 정의하여 Modal 열기/닫기를 제어하는 핸들러를 context provider로 제공합니다.

Modal이 렌더링될 부모 DOM 구조의 영향을 받지 않도록
createPortal()을 통해 document.body 하위에 렌더링됩니다.

각 Modal은 고유한 id를 가지므로 중첩 및 다중 Modal 관리가 가능합니다.

``` javascript
const ModalContext = createContext();

export default function ModalProvider({ childer }) {
  // Modal 리스트
  const [modals, setModals] = useState([]);

  /**
   * 모달 열기
   * @param {*} Component : React Component (Modal, 커스텀 모달 컴포넌트 생성해서 삽입 가능)
   * @param {*} props : Component 관련 props
   */
  const openModal = (Component, props) => {
    const id = 시간 랜덤 값 생성
    setModals(모달 정보를 가지는 객체를 리스트에 추가)
    return id;
  }
  
  /**
   * 모달 닫기
   * @param {*} id : 닫을 모달 id
   */
  const closeModal = (id) => { ... }

  return (
    <ModalContext.Provider value={{ openModal, closeModal }}>
      {children}
      {createPortal(
        ...렌더링할 컴포넌트,
        ...렌더링할 위치
      )}
    </ModalContext.Provider>
  )
}

export function useModal() {
  return useContext(ModalContext); // openModal, closeModal 반환
```

### #2 Modal 컴포넌트
Modal Provider에서 렌더링할 컴포넌트(Modal)을 openModal의 Component 파라미터로 넘기고 있었습니다.  
이때 파라미터로 넘겨줄 Component가 바로 Modal 입니다.

애니메이션, 버튼 그룹, 스타일 적용 등의 로직이 포함 돼 있습니다.

``` javascript
/**
 * 모달 컴포넌트
export default function Modal({
  title, // 모달 제목
  children, // 모달 컨텐트
  buttons = [], // 사용자 정의 버튼 그룹
  onClose, // 모달 닫기 핸들러 (Provider에서 closeModal 바인딩 해줌)
  width = '350px', // 모달 너비 (최소 너비 기본값 지정)
  visible = true, // 모달 열림 상태 (외부 컨트롤)
  centered = false, // 모달 위치 조정 (중앙)
  className = '', // // 추가 사용자 정의 클래스
}) {
  // 모달 열림 상태
  const [openState, setOpenState] = useState(visible);
  // 모달 참조
  const modalRef = useRef(null);

  // 모달 열림 상태 제어
  useEffect(() => { ... }, [visible]);

  // 모달 닫기 핸들러
  // fade out 애니메이션 적용
  const handleClose = () => { ... };

  // 모달 마스크 및 모달 클래스명 조합
  const modalMaskClass = ...;
  const modalClass = ...;

  // 기본 버튼 '닫기' 추가하여 기본 버튼 그룹 생성
  const defaultButtons = [
    {
      label: '닫기',
      variant: 'standard-secondary',
      onClick: handleClose,
    },
    ...buttons,
  ];

  return (
    ...모달 렌더링;
  );
} 
```

### #3 요약
항목 | 설명
-- | --
핵심 구조 | `ModalProvider` + `useModal()` + `Modal`
사용법 | `openModal(Modal, { title, children, buttons })`
특징 | 중첩 모달, 사용자 정의 버튼, fade-out 애니메이션, theme 적용
렌더링 방식 | Portal 기반 (`document.body` 하위에 직접 삽입)
확장성 | 커스텀 모달 컴포넌트 등록 가능 (예: ConfirmModal, AlertModal 등)