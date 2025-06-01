# Dropdown

드롭다운 공통 컴포넌트입니다. 

---

## ✅ Props
```tsx
interface DropdownProps {
  label: string;
  options: string[];
  onSelect: (value: string) => void;
}
```
---

## 🔄 동작 방식

- 비교적 간단한 props 전달로 사용할 수 있습니다.
- `label`과 배열 타입의 `options`(넘겨줄 list들의 값), `onSelect`(list에서 `label`값으로 바꾸기 위한 함수)를 활용해주세요.

---

## 🧾 사용 예시
![화면 녹화 중 2025-06-02 084229](https://github.com/user-attachments/assets/98c02243-b0b3-46a0-8859-47c6d8c4180b)


```tsx
  const handleSelect = (value: string) => {
    console.log('선택된 값:', value);
  };

  return (
    <div style={{ padding: '20px' }}>
      <Dropdown label="가격" options={['₩10,000', '₩20,000', '₩30,000']} onSelect={handleSelect} />
    </div>
  );
};
/>