# Input

인풋 공통 컴포넌트입니다. 

---

## ✅ Props
```tsx
interface InputProps extends React.InputHTMLAttributes<HTMLInputElement> {
  title: string;
  padding?: string;
  isError?: boolean;
  errorMessage?: string;
  className?: string;
  showEyeIcon?: boolean;
  maxWidth?: string;
}
```
---

## 🔄 동작 방식

- type props를 지정해줘야만 눈 아이콘이 나오게 처리했습니다. **password type일 때만 눈 아이콘을 사용하기 때문에 비밀번호 입력 인풋 사용 시 type을 전달해주세요!**
- 반응형을 고려해봤을 때 `input`이 `padding`으로 조절하기에 모호한 부분이 있어 `maxWidth`로 최대 크기를 조절하는 방식을 채택 했습니다.
- `title`, `placeholder`, `errorMessage` 등은 필요한 content를 props로 넘겨주세요.
- `React.InputHTMLAttributes<HTMLInputElement>`를 사용한 type 확장을 통해 input의 기본적 태그들은 props가 `...rest`로 처리 되게 해놓았습니다. 참고해주세요!

---

## 🧾 사용 예시
![image](https://github.com/user-attachments/assets/2ee6a2ec-e219-486d-9569-c33b23fa605f)

```tsx
     <Input
        title="title"
        value={value3}
        onChange={e => setValue3(e.target.value)}
        isError={true}
        errorMessage="message"
        showEyeIcon={true}
        padding="1.6rem 2rem"
        maxWidth="35rem"
        type="password"
      />
/>





