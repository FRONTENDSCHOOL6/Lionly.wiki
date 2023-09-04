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
```jsx
import { ReactComponent as 불러올이름 } from '파일경로/파일명.svg';

<불러올이름 width="500px"/>  // width를 설정하지 않아도 되고, 원하는 크기로 변경할 수 있습니다.
```

---

## favicon 만들기
https://www.favicon-generator.org/에 접속하여 사진 파일을 넣으면 만들어주는 파일들과 코드들을 전부 삽입하면 됩니다.