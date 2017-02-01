*미완성*
ESLint - pluggable linting rules 의 필요에 의해 등장했고, JSHint가 제공하는 문제가 생길만한 패턴을 찾는 기능과 JSCS가 제공하는 코드 스타일 체크 기능을 모두 제공하고 있습니다.
<pre><code>
{
    "env": {			//기본적인 환경설정
        "browser": true,
        "es6": true
    },
    "extends": "eslint:recommended",		
    "parserOptions": {
        "sourceType": "module"
    },
    "rules": {
        "indent": [		//tab 
            "error",
            "tab"
        ],
        "linebreak-style": [
            "error",
            "windows"
        ],
        "quotes": [
            "error",
            "single"
        ],
        "semi": [
            "error",
            "always"
        ]
    }
}
</code></pre>