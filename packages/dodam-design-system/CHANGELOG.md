# @b1nd/dodam-design-system

## 1.1.0

### Minor Changes

- 4fc7c9d: 버튼 컴포넌트가 HTML `type` 속성을 받아 실제 `<button>`에 전달합니다.

  - `TextButton`, `FilledButton`, `IconButton`에 선택적 `type` prop(`"button" | "submit" | "reset"`)을 추가했습니다. 지금까지 `TextButtonProps`, `FilledButtonProps`는 타입상 `type`을 받았지만 구현에서 버리고 있었습니다.
  - `type`을 넘기지 않으면 이전과 같이 `type` 속성을 렌더링하지 않습니다. 따라서 `<form>` 안에서는 브라우저 기본값인 `submit`으로 동작하며, 기존 사용처의 동작은 바뀌지 않습니다.
  - `<form>` 안에서 제출 용도가 아닌 버튼(예: 로그인 폼의 "비밀번호 재설정")에는 `type="button"`을 지정해 주세요. 지정하지 않으면 입력창에서 Enter를 누를 때 브라우저가 폼의 첫 번째 submit 버튼으로 이 버튼을 클릭합니다.

  동작 변경:

  - `SegmentedButton`의 각 항목은 이제 항상 `type="button"`으로 렌더링되어, 폼 안에 두어도 폼을 제출하지 않습니다.
  - `TextButton`의 `disabled`가 이제 실제 `<button>`에도 전달됩니다(`FilledButton`과 동일). 이전에는 스타일만 비활성으로 보이고 클릭이 가능했지만, 이제 `disabled`일 때 `onClick`이 호출되지 않고 포커스도 받지 않습니다.
