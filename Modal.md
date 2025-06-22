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

![모달1](https://github.com/user-attachments/assets/2be7a27e-8ae8-4fdc-b76b-4a929b606ff3)

![모달2](https://github.com/user-attachments/assets/8b6b2380-c93e-4a60-9971-9d05d296c7aa)

![모달3](https://github.com/user-attachments/assets/79c2ffa5-f9bf-4a2f-9eec-cd8dc8f7a319)

