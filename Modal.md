# Modal
Modal 컴포넌트입니다.

***

## ✅ Props
```typescript
interface ModalProps {
  isOpen?: boolean;
  onClose?: () => void;
  children: React.ReactNode;
  isSecondary?: boolean;
  isThird?: boolean; 
}
```
***
## 🔄 동작 방식
* 별점 클릭은 `isactive` `activeon`과 `activeoff`로 활성화, 비활성화할 수 있습니다.
* 두 번째 창의 아이콘과 세 번째 창의 별 아이콘은 SVG 아이콘으로 커스터마이징되어 있습니다. (제일 먼저 화면에 표시되는 게 세 번째 입니다.)