# Modal
Modal 컴포넌트입니다.

***

## ✅ Props
```typescript
interface ModalProps {
  isOpen?: boolean; // 모달이 열려있는지 여부
  onClose?: () => void; // 외부 클릭 또는 버튼으로 닫을 때 실행
  children: React.ReactNode; // 제목이나 설명 텍스트, 아이콘 등 컨텐츠
  isSecondary?: boolean; // 두 번째 모달 여부
  isThird?: boolean;  // 세 번째 모달 여부
  onActionClick?: (payload?: { rating: number; content: string }) => void; // '작성하기'/'취소하기' 버튼 누를 때 호출
}
```
- isThird 모달에서는 { rating, content } 형태의 payload가 전달됩니다.
- isSecondary 모달에서는 인자 없이 호출됩니다



***
## 🔄 동작 방식
* 별점 클릭은 `isactive` `activeon`과 `activeoff`로 활성화, 비활성화할 수 있습니다.
* 두 번째 창의 아이콘과 세 번째 창의 별 아이콘은 SVG 아이콘으로 커스터마이징되어 있습니다. (제일 먼저 화면에 표시되는 게 세 번째 입니다.)
```typescript 
if (!isOpen) return null; // 모달이 열려 있지 않으면 아무 것도 렌더링하지 않음.
``` 
```typescript
<div className={styles.modalOverlay} onClick={onClose}>
  <div onClick={e => e.stopPropagation()}> 
// 오버레이를 클릭하면 닫히지만 모달 본체는 클릭 이벤트를 stipPropagation()으로 막아 닫히지 않도록 함.
```