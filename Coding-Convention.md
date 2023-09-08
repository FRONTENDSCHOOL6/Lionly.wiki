![header](https://capsule-render.vercel.app/api?type=soft&color=E67800&height=200&section=header&text=🦁Lionly🦁&fontSize=80&fontColor=fff&animation=scaleIn)
# 🦁 Lionly's Coding Convention 🦁
## 🍓 디렉토리 구성
- 수업 때 구성한 디렉토리를 참고하여 구성한다.
- 데이터 CRUD와 관련된 파일들은 `/src/api` 이하에 구성한다.
- `components` 폴더 이하에는 컴포넌트들을 유형별로 묶어서 구성한다.

## 🍓 네이밍
- 기본적으로 모든 네이밍에는 줄임말을 사용하지 않고, 직관적으로 알아볼 수 있도록 `Camel Case`로 작성합니다.

### 🍑 소스파일 네이밍
- 폴더의 이름은 모두 소문자로 작성합니다.
- `Component` 소스파일은 `Pascal Case`로 작성합니다.
- `Hook` 소스파일은 `use`로 시작하는 `Camel Case`로 작성합니다.

### 🍑 이미지 | 아이콘 네이밍
- `이름_구역_상태`로 작성합니다.
  - 구역은 Page명이며, 2개 이상 구역(Page)에서 사용될 경우에는 구역은 `Common`으로 통일합니다.
  - 상태가 존재하지 않는 경우에는 생략합니다.

| 잘못된 예 | 올바른 예 | 설명 |
| :---: | :---: | :---: |
| toggleButton | toggleButton_landing | 의미와 영역은 필수로 작성한다. |
| tb_l.png | toggleButton_landing | 줄임말을 사용하지 않는다. |
| checkbox_login.png | checkbox_login_check(default) | 상태가 존재한다면 작성한다. |

### 🍑 Function
- `Event Handler`의 이름은 `handle~`로 시작합니다.
- `show~` ➡️ 출력할 때
- `get~` ➡️ 값을 얻을 때
- `calc~` ➡️ 계산할 때
- `create~` ➡️ 생성할 때
- `check~` ➡️ 확인하고 불린 값을 반환할 때

### 🍑 Component
기본적으로 `Component`는 `Pascal Case`로 작성합니다.
- `svgr` `plugin`으로 만들어진 `Component`의 이름에는 마지막에 `~SVG`를 추가합니다.

### 🍑 Class
- `BEM` 패턴을 사용합니다.
- 감싸주는 요소의 이름은 감싸지는 요소에 가까운 것부터 `wrapper`-`container`-`box` 순으로 사용합니다.

### 🍑 Hook
`useState` `Hook`을 사용할 때는, `set함수`의 이름은 `set~`으로 시작합니다.
```jsx
[상태, set상태] = useState(초깃값);
```

## 🍓 형식
### 🍑 변수

- `var`는 사용하지 않습니다.
- `Block` 내에서 변수는 사용되는 지점 가까이에 선언하고, `const`를 앞에, `let`을 뒤에 작성합니다.

```js
var count = 1 // var는 사용하지 않습니다.

/* ------------------------------------ */

const name = 'Lionly';
/* let age = 55; */  // age는 aging 함수에서 사용되기 때문에 함수 가까이에 선언합니다.
let address = '서울';  // let은 const보다 아래에 위치합니다.

.
.
.

let age = 55;  // age는 aging 함수에서 사용되기 때문에 함수 가까이에 선언합니다.

function aging(beforeAge) {
  .
  .
  .
}
```

### 🍑 함수
- 기본적으로 모두 함수 선언문을 사용합니다.
- `forEach`, `map`과 같은 곳에서 함수식을 사용할 경우에는 화살표 함수를 사용합니다.
- `Event Handler`와 같이 `Event`와 관련된 함수는 화살표 함수로 작성합니다.

## 🍓 Component
### 🍑 속성
속성에서 전개 연산자(`...`)를 사용할 경우에는 매개변수의 이름을 `...restProps`로 합니다.
#### 🍑 prop-types 검사
- `Prop-Types`가 아닌 사용할 메서드를 `import`합니다.
```jsx
import PropTypes from 'prop-types';  // [X]
import {string} from 'prop-types';   // [O]

컴포넌트.propTypes = {
  속성: PropTypes.string  // [X]
  속성: string            // [O]
};
```

## 🍓 내보내기
- 하나의 파일에서 하나만 내보내지는 경우에만 `기본 내보내기`(`export default`)를 사용합니다.
- `기본 내보내기` 코드는 파일의 최하단에 배치합니다.

## 🍓 CSS
`Tailwind CSS`로 스타일링을 하고, `Class`는 `module.css`에 작성합니다.
- `module.css`를 `import`할 때는, `S`로 네이밍하여 사용합니다.
- `module.css`에서 속성들을 유형별로 `@apply` 하여, 알아보기 쉽도록 합니다.
  - 예를 들면 다음과 같습니다, `width, height` | `hover:~` | `bg-~`| `border-~`