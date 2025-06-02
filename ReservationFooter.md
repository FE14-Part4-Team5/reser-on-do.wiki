# ReservationFooter

모바일, 태블릿 환경에서 예약 요약 정보를 확인하고 예약을 확정할 수 있도록 돕는 하단 고정형 예약 컴포넌트입니다.

---

## ✅ Props

| 이름               | 타입                                | 필수 | 설명 |
|--------------------|-------------------------------------|------|------|
| `price`            | `number`                            | ✅    | 1인당 가격 |
| `headCount`        | `number`                            | ✅    | 선택한 인원 수 |
| `selectedDate`     | `Date \| null`                      | ✅    | 선택된 날짜 객체 |
| `selectedTime`     | `ScheduleSlot \| undefined`         | ✅    | 선택된 시간 슬롯 객체 |
| `onClickDateSelect`| `() => void`                        | ✅    | 날짜 선택 버튼 클릭 시 호출되는 함수 |
| `onClickReserve`   | `() => void`                        | ✅    | 예약 버튼 클릭 시 호출되는 함수 |

---

## 🔄 동작 방식

- 현재 선택된 날짜와 시간이 있을 경우, 날짜 선택 버튼에 `"YY/MM/DD HH:MM ~ HH:MM"` 형식으로 표시됩니다.
- 선택된 날짜와 시간이 없으면 `"날짜 선택하기"` 텍스트가 표시됩니다.
- 인원이 0명이거나 시간이 선택되지 않으면 `"예약하기"` 버튼이 **비활성화**됩니다.
- 예약 버튼을 클릭하면 `onClickReserve` 콜백이 실행됩니다.

---
## 사용 예시
<img src="https://github.com/user-attachments/assets/5be54a61-5c66-4abc-97d5-8f5bbb77a14d" width="744px"/>
<img src="https://github.com/user-attachments/assets/9640a7da-b81c-40e9-8383-b7b49e0c5709" width="744px"/>

```tsx
<ReservationFooter
            price={1000}
            headCount={1}
            selectedDate={new Date('2025-06-08')}
            selectedTime={{
              id: 3,
              date: '2025-06-02',
              startTime: '14:00',
              endTime: '15:30',
            }}
            onClickDateSelect={handleDateSelect}
            onClickReserve={handleReserve}
          />
```
