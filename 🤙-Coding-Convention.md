**🥒 52는 10이조의 코딩 컨벤션입니다.**

## 1. 코딩 컨벤션
```
📕 코딩 컨벤션은 읽고, 관리하기 쉬운 코드를 작성하기 위한 일종의 코딩 스타일 규약(하나의 작성 표준)이다. 
```
- 정해진 규칙이 있기 때문에 명칭이나 구조를 빠르고 정확하게 정할 수 있다.
- 통일된 규약이 있기 때문에 모든 사람들이 코드를 이해하기 쉽고 편리하다.
- 유지보수 비용을 줄일 수 있다.
- 동일한 규칙성으로 가독성이 좋다.
<br><br>

## 2. eslintrc.js , prettier
- **eslintrc**
```javascript
module.exports = {
 env: {
  browser: true, //브라우저 환경에서 작동할지 여부를 설정
  es2021: true, //ECMAScript 2021 표준을 지원할지 여부를 설정
  node: true, //Node 환경에서 작동할지 여부를 설정한다.
 },
 extends: 'eslint:recommended', //ESLint의 권장 규칙을 사용하도록 설정
 overrides: [
  {
   env: {
   node: true, //Node.js 환경에서 이 설정을 사용
  },
   files: ['.eslintrc.{js,cjs}'], //.eslintrc.js 또는 .eslintrc.cjs 파일에 대해서만 이 설정을 적용
   parserOptions: {
   sourceType: 'script', //해당 파일이 스크립트 파일임을 나타냄
   },
  },
 ],
 parserOptions: {
  ecmaVersion: 'latest', //최신 ECMAScript 버전을 지원한다고 설정
  sourceType: 'module', //모듈 형식으로 작성된 코드를 사용한다고 설정
 },
 rules: {
  'no-unused-vars': 'warn', //사용하지 않은 변수에 대해 경고 표시
  'no-var': 'error', //변수 varA 사용시 에러 표시
  quotes: ['error', 'single'], //single quote만 사용하도록 강제
 },
};
```