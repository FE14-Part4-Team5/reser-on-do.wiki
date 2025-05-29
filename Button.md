# Button

버튼 공통 컴포넌트입니다. 

---

## ✅ Props

<html>
<body>
<!--StartFragment--><html><head></head><body>
Prop | 타입 | 설명 | 기본값
-- | -- | -- | --
children | React.ReactNode | 버튼 내부에 들어갈 텍스트나 요소 | 필수
icon | React.ReactNode | 버튼 왼쪽에 들어갈 아이콘 (선택적) | 없음
variant | 'primary' \| 'secondary' \| 'tertiary' \| 'ghost' \| 'filter-white' \| 'filter-black' | 버튼 스타일 종류를 지정 | 'primary'
padding | string | 버튼 내부 여백 (CSS padding 값, 예: '10px 20px') | 없음
isActive | boolean | 버튼 활성 상태를 나타내며, 비활성 시 disabled 처리 | false
className | string | 추가적인 CSS 클래스를 전달하여 스타일 확장 가능 | 없음
onClick | () => void | 버튼 클릭 시 실행될 콜백 함수 | 없음

</body></html><!--EndFragment-->
</body>
</html>

---

## 🔄 동작 방식

- 버튼은 기본적으로 `variant`에 따라 스타일이 결정됩니다.
- `isActive`가 `false`일 경우 버튼은 `disabled` 처리되어 클릭이 불가능하며, 스타일도 비활성화 상태로 변경됩니다.
- `isActive`가 `true`일 경우 버튼은 활성 상태로 표시되고, `variant`에 맞는 스타일이 적용됩니다.
- `icon` prop이 존재하면 버튼 내 아이콘이 텍스트 왼쪽에 함께 렌더링됩니다.
- `padding` prop으로 버튼 내부 여백을 커스터마이징할 수 있습니다.
- `className`으로 추가 스타일링 및 레이아웃 조절이 가능합니다. `text color`나 `gap` 등은 유동적인 색 지정이나 추후 반응형을 고려하여 className으로 확장하게끔 설계 하였습니다.

---

## 🎨 스타일링

- `.pageButton`과 `.arrowButton`은 기본 스타일이며, hover 및 disabled 상태에 따라 색상이 변경됩니다.
- 현재 페이지에는 `.activePage` 스타일이 적용되어 굵은 글씨와 하단 border가 표시됩니다.
- 아이콘 색상은 `currentColor`를 상속받아 동적으로 바뀝니다.

---

## 🧾 사용 예시

```tsx
 <Button
      variant="secondary"
      isActive={true}
        icon={
        <img
                  src="https://cdn-icons-png.flaticon.com/512/25/25231.png"
                  alt="github"
                  width={16}
                  height={16}
                />
              }
              padding="0.5rem 1.5rem"
            >
              이미지 아이콘
            </Button>
/>





