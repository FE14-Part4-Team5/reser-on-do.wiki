## 🧩 MyExperienceCard
* “내 체험” 페이지에서 사용자의 예약 또는 완료된 체험 정보를 카드 형태로 보여주는 컴포넌트입니다.
* 체험 제목, 평점, 리뷰 수, 가격 정보를 표시하며, ‘수정하기’, ‘삭제하기’ 버튼이 함께 제공됩니다.
* 버튼 클릭 시 각각 수정 페이지 이동, 삭제 모달 호출과 같은 동작을 구현할 수 있도록 구성되어 있습니다.

---
## ✅ Props

| 이름             | 타입             | 필수 | 설명                                                 |
|------------------|------------------|------|------------------------------------------------------|
| `bannerImageUrl` | `string`         | ✅   | 카드 오른쪽에 표시될 체험 이미지 URL                   |
| `title`          | `string`         | ✅   | 체험 제목                                              |
| `rating`         | `number`         | ✅   | 체험 평점 (소수점 첫째 자리까지 표시됨)                  |
| `reviewCount`    | `number`         | ✅   | 후기 개수                                              |
| `currencySymbol` | `string`         | ✅   | 통화 기호 (예: ₩)                                      |
| `price`          | `number`         | ✅   | 체험 가격                                              |
| `priceUnit`      | `string`         | ✅   | 가격 단위 (예: /인, /병 등)                            |
| `editButton`     | `React.ReactNode`| ✅   | 수정 버튼으로 사용할 요소 (컴포넌트 사용)     |
| `deleteButton`   | `React.ReactNode`| ✅   | 삭제 버튼으로 사용할 요소 (컴포넌트 사용)     |

---
## ⚙️ 동작 방식
* 카드 내부에서는 버튼 UI만 렌더링하며, 실제 동작은 부모 컴포넌트에서 전달받은 버튼에 onClick 이벤트를 통해 처리됩니다.
* 예를 들어 editButton에 onClick={() => navigate('/edit')}을 주입하면 수정 페이지로 이동하게 됩니다.
* price는 toLocaleString()을 활용해 1000 단위마다 콤마(,)로 구분하여 출력됩니다. (예: ₩35,000 /인)
* alt 속성은 접근성을 고려하여 "체험 배너 - [제목]" 형식으로 설정됩니다.

---
## 🖥️ 사용예시

모바일 기준 카드

<img width="291" alt="스크린샷 2025-06-01 오전 1 42 52" src="https://github.com/user-attachments/assets/2154f102-093f-40e7-8659-895300aa99e2" />

태블릿 기준 카드

<img width="426" alt="스크린샷 2025-06-01 오전 1 42 32" src="https://github.com/user-attachments/assets/07b85062-c2d9-422d-9040-80b380c8a0df" />

피시 기준 카드

<img width="575" alt="스크린샷 2025-06-01 오전 1 42 16" src="https://github.com/user-attachments/assets/982d06d4-bdc6-4243-9067-a030472947bd" />


```tsx
<MyExperienceCard
  bannerImageUrl={mockActivity.bannerImageUrl}
  title={mockActivity.title}
  rating={mockActivity.rating}
  reviewCount={mockActivity.reviewCount}
  currencySymbol={'₩'}
  price={mockActivity.price}
  priceUnit={'/인'}
  editButton={
    <Button onClick={handleEdit} color="#ffffff">
      수정하기
    </Button>
  }
  deleteButton={
    <Button onClick={handleDelete} color="#EDEEF2">
      삭제하기
    </Button>
  }
/>

* 버튼 컴포넌트는 임의로 작성한것입니다~
