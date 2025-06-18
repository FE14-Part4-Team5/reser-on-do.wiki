# Toast

사용자에게 짧고 간단한 메시지를 보여주는 UI 컴포넌트입니다.  
예: "저장되었습니다", "삭제 완료", "에러가 발생했습니다" 등 알림성 메시지에 사용됩니다.

---

## ✅ Props
| 이름        | 타입                                | 필수 여부 | 설명 |
|-------------|-------------------------------------|------------|------|
| `label`     | `string`                            | ✅         | Toast에 표시될 **텍스트 메시지**입니다. 사용자에게 보여줄 핵심 메시지를 작성합니다. |
| `className` | `string` _(optional)_               | ❌         | 추가적인 CSS 클래스를 지정할 수 있습니다. 예: `toastEnter`, `toastExit` |
| `iconSrc`   | `string` _(optional)_               | ❌         | 표시할 아이콘 이미지의 URL입니다. |
| `style`     | `React.CSSProperties` _(optional)_  | ❌         | Toast에 직접 적용할 인라인 스타일 객체입니다. 배경색, 텍스트 색상 등을 커스터마이징할 수 있습니다. |

---

## 🔄 동작 방식
- useToast().showToast() 호출 시 Toast가 생성됩니다.
- 600ms 동안 보여지고 toastEnter 애니메이션이 적용됩니다.
- 이후 toastExit 애니메이션이 실행되며 사라지고, 500ms 뒤 제거됩니다.
- 내부적으로 상태는 toasts[] 배열로 관리됩니다.

---

## 🎨 스타일

`Toast` 컴포넌트는 기본적으로 아래와 같은 CSS 스타일이 적용되어 있으며,  
필요시 `style` prop을 통해 **커스터마이징**이 가능합니다.

---

## 🧾 사용예시
- 기본 스타일
<img src="https://github.com/user-attachments/assets/60700500-c86e-4c43-860a-3f09bd7acaae"/>

```tsx
  const { showToast } = useToast();

  const handleClick = () => {
    showToast({
      label: '토스트 테스트!',
      iconSrc: IconEarth,
    });
  };
```

- 커스텀 스타일
<img src="https://github.com/user-attachments/assets/c90dc6bd-59ef-4c32-b1af-0bd19de474ee"/>

```tsx
  const { showToast } = useToast();

  const handleClick = () => {
    showToast({
      label: '토스트 테스트!',
      iconSrc: IconEarth,
      style: { backgroundColor: 'gray', color: 'pink', flexDirection: 'column' },
    });
  };
```

