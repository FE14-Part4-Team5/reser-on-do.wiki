## 🧩 ReservationCard

* 예약 내역을 카드 형태로 시각화하여 보여주는 컴포넌트입니다.
* 체험 정보(제목, 시간, 가격 등)와 예약 상태(예약 완료, 취소, 체험 완료 등)를 함께 표시하며,
* 예약 상태에 따라 ‘예약 변경’, ‘예약 취소’, ‘후기 작성’ 버튼 등을 조건부로 렌더링할 수 있도록 구성되어 있습니다.

---
## ✅ Props

---
## ⚙️ 동작 방식
* 카드 내부에서 버튼 UI만 렌더링하고, 실제 동작(onClick 등)은 부모 컴포넌트에서 제어합니다.
* status 값에 따라 렌더링되는 버튼이 다르게 동작합니다.
* pending일 경우 예약 변경, 예약 취소 버튼이 표시됩니다.
* status === 'completed' && reviewSubmitted === false일 경우(체험은 완료되었지만, 리뷰를 안 남긴 경우) 후기 작성 버튼이 표시됩니다.
* PC, 태블릿, 모바일에 따라 날짜 UI, 버튼 위치가 반응형으로 다르게 렌더링됩니다.
* 가격 정보는 currencySymbol + totalPrice 형태로 표시되며, toLocaleString() 등을 통해 렌더링합니다.
* 이미지의 alt 속성은 "배너 이미지 - [제목]" 형식으로 접근성을 고려해 설정됩니다.
---

## 🖥️ 사용예시

### status === 'pending' 기준
모바일 기준 카드

<img width="282" alt="스크린샷 2025-06-01 오후 6 49 04" src="https://github.com/user-attachments/assets/2580c023-e116-4c03-a242-2756f5a69436" />

태블릿 기준 카드

<img width="399" alt="스크린샷 2025-06-01 오후 6 48 30" src="https://github.com/user-attachments/assets/71b5ca89-d897-4d4e-9fbd-25100f7ca5d8" />

피시 기준 카드

<img width="518" alt="스크린샷 2025-06-01 오후 6 46 09" src="https://github.com/user-attachments/assets/50db91a5-a582-411a-8873-c110e4021a9d" />

---

### status === 'completed' 기준
모바일 기준 카드

<img width="283" alt="스크린샷 2025-06-01 오후 6 55 19" src="https://github.com/user-attachments/assets/e92fbbc2-af90-48b6-bbff-be83b653c235" />

태블릿 기준 카드

<img width="389" alt="스크린샷 2025-06-01 오후 6 56 26" src="https://github.com/user-attachments/assets/0573274b-c81e-489b-8d46-4c7776755623" />

피시 기준 카드

<img width="527" alt="스크린샷 2025-06-01 오후 6 57 28" src="https://github.com/user-attachments/assets/d18db7ea-892c-4fbb-a190-355d4238f6d8" />

---
```tsx
<ReservationCard
  status={mockActivity.status as ReservationStatus}
  activity={mockActivity.activity}
  date={mockActivity.date}
  dateDot="∙"
  startTime={mockActivity.startTime}
  timedash="-"
  endTime={mockActivity.endTime}
  currencySymbol="₩"
  totalPrice={mockActivity.totalPrice}
  headCount={mockActivity.headCount}
  headCountUnit="명"
  reviewSubmitted={mockActivity.reviewSubmitted}
  reviewSubmittedButton={
    <Button color="#3D9EF2" onClick={handleReview}>
      후기 작성
    </Button>
  }
  editReservationButton={
    <Button color="#ffffff" onClick={handleEdit}>
      예약 변경
    </Button>
  }
  cancelReservationButton={
    <Button color="#EDEEF2" onClick={handleDelete}>
      예약 취소
    </Button>
  }
/>

* 사용예시에서 status 부분 as ReservationStatus은 status 타입을 리터럴 문자열 타입으로 하여서 따로 타입 선언했습니다.
* 버튼 컴포넌트는 예시로 작성되었습니다. 추후 이 카드 컴포넌트가 쓰이는 페이지 작업 담당자께서 로직 구현해주시면 될 것 같아요! (Card, Button 책임 분리 Card:UI / Button:로직)