### Linter<br>
<b>Linter</b>란 정적 타입 분석 도구를 말합니다. 많은 분석 도구(JSLint, JSHint, JCS.. )가 있지만 그중에 <b>mago3djs</b>는 <b>ESLint</b>를 사용하고있습니다. <br>

<b>ESLint를 사용하는 이유</b><br>

1. JSJint가 제공하는 기능과 JSCS가 제공하는 코드 스타일 체크 기능 모두 제공하고있습니다.
2. 사용자가 원하는 지원환경을 선택할 수 있습니다.



<code>npm install --save-dev eslint gulp-eslint</code><br>

원래는 .eslintrc로 사용하지만 mago3djs는 보기 편하게 eslintrc.json으로 변경했습니다.
<b>eslintrc.json</b><br>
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
