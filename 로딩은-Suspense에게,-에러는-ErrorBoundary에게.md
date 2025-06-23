
## TanStack Query v5에서의 상태 처리 구조화 전략


---


## 🎯 도입 배경: 반복되는 고민들

React 페이지를 구성하면서 다음과 같은 문제가 반복되었다:

* `isLoading`, `isError` 조건 분기 로직 반복
* 로딩/에러 UI가 페이지마다 다르게 구현되어 UX의 일관성 부족
* 상태 관리 로직과 UI가 섞여 컴포넌트 복잡도 증가

단순히 코드가 길다는 문제가 아니라, “어디서나 일관되게 처리되도록 하고 싶다”는 팀의 **구조적 고민**이 출발점이었다.

또한 프로젝트 중 실제로 다음과 같은 문제를 겪으며 구조 전환의 필요성이 분명해졌다:

* 쿼리 실패 시 사용자 입장에서 명확한 복구 수단이 없어, **새로고침 외에 재시도 흐름을 유도하기 어려웠다**
* fallback UI와 조건 분기 방식이 혼재되어 코드 흐름이 예측되지 않았다
* 테스트 환경에서 네트워크 오류를 유도해도 에러 처리가 명확하게 드러나지 않았다

이러한 문제는 단순한 로직 개선이 아니라, **상태 처리와 에러 대응 방식을 구조적으로 일원화**해야 할 필요성을 드러낸 계기였다.

---

## 🔧 기술 스택 선택의 이유 (v5 기준)

TanStack Query v5에서는 `useQuery` + `suspense: true` 방식 대신 다음 전용 훅 사용이 권장된다:

ex)
```tsx
useSuspenseQuery()
useSuspenseInfiniteQuery()
```

이 훅들은 다음 옵션이 **자동으로 포함**된다:

```tsx
suspense: true
useErrorBoundary: true
```

즉, 우리가 원하는 “로딩은 Suspense에게, 에러는 ErrorBoundary에게” 구조를 별도 설정 없이 기본 제공한다.


---

## ❗️ ErrorBoundary가 처리 못하는 것들

| 구분                  | 처리 가능 여부 | 설명                     |
| ------------------- | -------- | ---------------------- |
| 렌더링 중 JavaScript 에러 | ✅ 처리 가능  | JSX 내 undefined 접근 등   |
| 클릭 이벤트 핸들러 에러       | ❌ 처리 불가  | try/catch 직접 작성 필요     |
| API fetch 실패        | ❌ 처리 불가  | 비동기 에러는 기본적으로 catch 불가 |

> 그래서 우리는 TanStack Query의 "**자동 throw**" 기능에 주목했다.

---

## ✅ TanStack Query의 보완 역할

| 상태    | 내부 동작                                     |
| ----- | ----------------------------------------- |
| 로딩 중  | `throw Promise` → Suspense fallback 호출    |
| 에러 발생 | `throw Error` → ErrorBoundary fallback 전달 |

이 방식은 React에서 원래 처리할 수 없는 "비동기 에러"를 **React의 구조적 에러 처리 체계로 끌어오는 역할**을 한다.

또한, **ErrorBoundary를 통해 쿼리 재시도 기회도 명확하게 제공**할 수 있다.

우리 팀은 fallback UI 내에 `다시 시도` 버튼을 두고 `resetErrorBoundary()` 호출 시 해당 쿼리를 다시 시도하게 할 수 있도록 적용했다:

```tsx
const ErrorUI = ({
  error,
  resetErrorBoundary,
}: {
  error: Error;
  resetErrorBoundary: () => void;
}) => {
  return (
    <div>
      ...
      <button onClick={resetErrorBoundary} className={styles.errorRetry}>
        다시 시도
      </button>

      ...
    </div>
  );
};
```

→ 이를 통해 **에러 발생 후 사용자 주도적인 재요청**도 지원 가능하며, 전역적인 오류 흐름 설계에 유리하다.

---

## 📍 기존 방식 vs 우리가 선택한 방식

### 기존 방식

```tsx
const { data, isLoading, isError } = useQuery(...);

if (isLoading) return <LoadingUI />;
if (isError) return <ErrorUI />;
return <Component data={data} />;
```

* 각 컴포넌트가 로딩/에러 분기를 직접 책임짐
* 조건 분기 반복, 테스트 어려움

### 우리가 채택한 방식

라우터 레벨:

```tsx
<ErrorBoundary FallbackComponent={ErrorUI}>
  <Suspense fallback={<MainLoadingUI />}>
    <MainPage />
  </Suspense>
</ErrorBoundary>
```

쿼리 훅:

```tsx
const { data } = useSuspenseQuery({
  queryKey: ['activities'],
  queryFn: getActivities,
});
```

* 로딩/에러 처리를 외부로 위임해 UI 구성에 집중 가능

---

## ✨ 전략 요약 비교표

| 항목                | 기존 방식            | 현재 방식 (v5 기준)          |
| ----------------- | ---------------- | ---------------------- |
| 로딩 처리             | `if (isLoading)` | Suspense fallback      |
| 에러 처리             | `if (isError)`   | ErrorBoundary fallback |
| 쿼리 재시도 제어         | 수동/조건적 처리        | ✅ fallback 내 reset 가능  |
| 코드 복잡도            | 높음               | 낮음, 책임 분리              |
| 테스트/재사용성          | 낮음               | 높음 (컴포넌트는 UI만 담당)      |
| 유지보수              | 어렵고 중복 많음        | 구조적으로 통일 가능            |
| React Query v5 기준 | 비권장              | ✅ 권장 방식                |

---

## 📌 최종 요약

> Suspense + ErrorBoundary + useSuspenseQuery 조합은 단순한 기술 선택이 아닌,
> **React에서의 상태 흐름을 구조화하는 전략적 선택**이다.

* ✅ 상태 처리의 자동화 및 일관성
* ✅ 재사용성과 테스트 편의성 향상
* ✅ 사용자 중심의 에러 복구 흐름 제공
* ✅ 쿼리 로직 외부화로 컴포넌트 역할 명확화

React Query v5의 철학에 맞게 React 앱의 상태 흐름을 더 견고하게 만들 수 있다.

---

## 📚 참고 자료

* [[React 공식 문서: Error Boundaries](https://ko.legacy.reactjs.org/docs/error-boundaries.html)](https://ko.legacy.reactjs.org/docs/error-boundaries.html)
* [[TanStack 공식 문서: useSuspenseQuery](https://tanstack.com/query/latest/docs/framework/react/reference/useSuspenseQuery)](https://tanstack.com/query/latest/docs/framework/react/reference/useSuspenseQuery)
* [[React 공식 문서: Suspense](https://reactjs.org/docs/concurrent-mode-suspense.html)](https://reactjs.org/docs/concurrent-mode-suspense.html)