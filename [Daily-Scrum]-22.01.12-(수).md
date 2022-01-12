
## 1. Wiki 수정
- 웹 접근성 세부 사항 서술 추가
- 구체적인 구현 기능 세부 사항 추가(고려중)

## 2. 프로젝트 회의
- IE 사용자를 위한 안내 메세지 작성
- 웹 접근성을 위한 `WAI-ARIA` 작성 계획

## 3. 프로젝트 이슈 정리 
- 스타일 컴포넌트에서 글로벌 스타일 적용

## 4. 코드리뷰

### 강희
- Button (Issue #8)
> - prop => buttonType
> - contents => children을 돌면서 텍스트인지 아이콘인지 확인했으면 좋겠다.
> - borderFlatRadius => borderFlatSide, flatBorderSide (나중에...)
> - 버튼의 border => box shadow inset 사용하면 됨.
- Star (Issue #3)
- Rating (Issue #9)

### 손원재
- Icon (Issue #4)
> SVG 스프라이트 이미지 사용법

- Commet (Issue #19)
> 커링의 장점: 함수값을 작성해야 하는 경우, 매개변수도 넘겨주고 싶다면 커링을 사용하면 된다.
```js
const foo = (message) => () => console.log(message, 'world!');
const foo2 = foo('hello');
foo2(); // 'hello world!'
```
- propTypes의 `type: oneOf`를 사용하면 런타임 시점때 확인한다. 이미 에러가 발생한 상황에서!
타입스크립트의 Union을 사용하면 런타임 이전에서도 에러를 알려준다.

### 박지영
- PriceFilterButton (Issue #12)
> 버튼들의 상태를 PriceFilterButtonWrapper에서 관리하도록 할 필요가 있음, `useState`를 사용할 지 , `useReducer`를 사용할 지 고민이 필요

### 윤석규
- Selection (Issue #5)
> getHexaColor 추가하기
> vscode-styled-component 익스텐션 설치
> hover시 효과 적용해야함
