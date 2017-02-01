class를 정의할때
var Person() {
    // 사용안함
}

var Person = function() {
    // 이 표기법으로 통일
}












### 1. Variable Names
##### <i> 카멜 표기법(Camel Notation)
- <b>함수 이름</b> : 맨 앞글자를 대문자로 합니다. 두번째로 오는 의미있는 단어의 앞글자도 대문자로 합니다<br>
    - <code>var Person = function{} // O
    - <code>var Persom(){} // X
- <b>변수 이름</b> : 맨 앞글자를 소문자로 합니다. 두번째로 오는 의미있는 단어의 앞글자는 대문자입니다.<br>
 - <code> var myName // O
 - <code> var MyName // X
 - <code> var myname // X

### 2. Spaces Around Operators
##### <i> 항상 연산자 주위와 콤마 뒤에 여백을 줍니다. <br>
<code>1. var x = y + z;</code> <br>
<code>2. var values = ["Volvo", "Saab", "Fiat"];</code>

### 3. Code Indentation
##### <i> 항상 코드 블럭 내에서는 들여쓰기를 합니다.
<pre><code>function ToCelsius(fahrenheit) {
    return (5/9) * (fahrenheit-32);
}
</code></pre>
### 4. Statement Rules
##### <i> 간단한 구문의 일반적 규칙: - 항상 간단한 구문의 마지막에 세미콜론을 붙입니다.
<code>var values = ["Volo", "Saab", "Fiat"];</code>
<br>
<pre><code> var person = {
  firstName : "John",
  lastName : "Doe",
  age : 50,
  eyeColor : "Blue"
};
