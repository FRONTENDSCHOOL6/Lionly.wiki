![header](https://capsule-render.vercel.app/api?type=soft&color=E67800&height=200&section=header&text=🦁Lionly🦁&fontSize=80&fontColor=fff&animation=scaleIn)

# 🦁 Lionly's Project Guides 🦁

## 절대경로 사용하기
### 사용법
```jsx
/* vite.config.js */

export default defineConfig({
  resolve: {
    alias: {
      '@': resolve(__dirname, './src'),  // resolve 이하 코드 추가
    },
  },
})
```

---

## SVG파일 Component로 불러오기
`vite-plugin-svgr` 사용

<div align="center">
<img width="602" alt="스크린샷 2023-09-04 222326" src="https://github.com/FRONTENDSCHOOL6/Lionly/assets/127176650/9b2ff1a0-6f45-4ef8-9bee-ac5a0f6c4a74">
</div>

### 사용법
- 스크린샷의 `Usage`를 보면, `vite.config.js`에서 `svgr`을 `import`해 `plugins`에 추가하여 사용하는 것을 볼 수 있습니다.
  - 저는 `svgr`이 자동완성되지 않아, 직접 `import`했습니다.
- 사용할 곳에서 `import`하여 `Component`처럼 사용합니다.
  - 사용할 `SVG`파일이 `public`에 위치하면 사용되지 않는 것 같습니다.
```jsx
import { ReactComponent as 불러올이름 } from '파일경로/파일명.svg';

<불러올이름 width="500px"/>  // width를 설정하지 않아도 되고, 원하는 크기로 변경할 수 있습니다.
```

---

## Favicon 만들기
https://www.favicon-generator.org/에 접속하여 사진 파일을 넣으면 만들어주는 파일들과 코드들을 전부 삽입하면 됩니다.

---

## Branch 보호하기
리뷰어의 승인이 있어야 `PR`이 `Merge`되는 등의 브랜치 규칙을 설정할 수 있습니다.

### 사용법

<div align="center">

<img width="1018" alt="스크린샷 2023-09-05 072059" src="https://github.com/Likelion-JavaScript-Project/d1tto/assets/127176650/9927fd09-3d65-43be-b349-bce1b327afa2">

</div>

- 보호되지 않고 있는 Branch에선 위와 같은 문구가 출력됩니다. 이때, `Protect this branch` 버튼을 누르거나 `Settings - Branches`에 들어가면 설정할 수 있습니다.

<br>

<div align="center">

<img width="1018" alt="스크린샷 2023-09-05 072121" src="https://github.com/Likelion-JavaScript-Project/d1tto/assets/127176650/212b5de9-1492-48fa-a51f-f0039ff94e4e">

</div>

- `Branch name Pattern`에서는 보호할 브랜치 이름을 설정하거나, 규칙을 설정하여 보호할 브랜치들을 지정할 수 있습니다.
- `Protect matching branches` 이하에서 보호할 규칙들을 설정할 수 있습니다.

<br>

<div align="center">

<img width="1018" alt="스크린샷 2023-09-05 072154" src="https://github.com/Likelion-JavaScript-Project/d1tto/assets/127176650/ab879c15-29a3-4e82-a231-d4eb6216f619">
<img width="1018" alt="스크린샷 2023-09-05 072154" src="https://github.com/Likelion-JavaScript-Project/d1tto/assets/127176650/61ad62e2-bb14-496e-b8bb-3cda2ea06a28">

</div>

- 우리 프로젝트에서는 리뷰어의 승인이 있어야 `PR`이 `Merge`될 수 있도록 하는 위의 설정들만 사용하므로, 다른 설정들은 구글링을 통해 참고하시기 바랍니다.
- `Require a pull request before merging`
  - 보호되고 있는 브랜치를 가지고 있는 스크럼 마스터라고 하더라도 바로 해당 브랜치로 `push`할 수 없고, 별도의 브랜치를 이용해 `PR`을 통해서만 `merge`될 수 있도록 합니다.
- `Require approvals`
  - `PR`을 `merge`할 때 몇 명의 리뷰어의 승인이 필요한지 설정합니다.
- `Do not allow bypassing the above settings`
  - 관리자의 권한을 가진 사람들도 위의 설정들이 적용되도록 합니다.

<br>

<div align="center">

<img width="1018" alt="스크린샷 2023-09-05 072121" src="https://github.com/FRONTENDSCHOOL6/Lionly/assets/127176650/a64b4d40-ede9-4fa8-9759-9e79c1a835a2">

</div>

- 승인하는 리뷰를 남길 때는, 위의 `Review Changes` 버튼을 눌러 `Approve`를 선택하고 리뷰를 남기면 승인할 수 있습니다.

---

## 리뷰어 자동으로 설정하기
- `PR`을 보낼 때 우측 설정에서 리뷰어를 지정할 때, 자동으로 리뷰어가 설정되도록 할 수 있습니다.

<div align="center">

<img width="1018" alt="스크린샷 2023-09-05 072121" src="https://github.com/FRONTENDSCHOOL6/Lionly/assets/127176650/bed818b9-17e2-4216-9556-516755f83eef">

</div>

### 사용법
- `merge`될 `branch`에 `.github` 폴더를 만들고 안에 `CODEOWNERS` 파일을 생성하고 다음과 같이 추가합니다.
  - `CODEOWNERS` 파일을 `PR` 보낼 때에는 적용되지 않고 이후 `PR`부터 적용됩니다.
  - 위 방법은 `organizations`에 `Team` 설정이 되어 있어야 사용할 수 있습니다.
```
* @organizations이름/팀이름
```