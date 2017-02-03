### 정적검사 (ESLint)
<b>ESLint</b> - 사용자가 직접 정의한대로 코드를 점검하고, 에러가 있으면 표시해줍니다. 또 문법 에러뿐만 아니라 코딩 스타일도 정할 수 있습니다.<br>
<code>npm install --save-dev eslint gulp-eslint</code><br>
<b>.eslintrc</b><br>
<img src = "http://i.imgur.com/9PBvzz3.png">
- <b>env</b> - 프로젝트의 사용 환경 (ex browser, node, mocha..)
 - browser : 에서 실행가능
 - es6 : 문법 사용
- <b>extends</b> - 확장 설정
- <b>parserOptions</b> - 자바스크립트 버전, 모듈 사용 여부 설정
 - sourceType
- <b>rules</b> - extends와 plugins에 대한 세부 설정을 변경하는 코드를 넣을 수 있습니다.
 - indent : tab 사용시 error
 - linebreak-style :
 - quotes : ' 사용시 error
 - semi : ;없으면 error
