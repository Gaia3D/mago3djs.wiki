# Jasmine

- <a name = "jasmine">Jasmine 이란??</a>
- Spec 이나 Suite 수행을 건너뛰기
- <a name = "spy">스파이(Spy)</a>

#### Jasmine 이란??
Jasmine은 자바스크립트을 테스트하기 위한 테스트 프레임워크입니다. Behavior-Driven Javascript 으로, 테스트 케이스를 쉽게 작성할 수 있게 api 가 구성되어 있습니다.

#### Spec 이나 Suite 수행을 건너뛰기
삭제는 매우 비효율적이고 주석은 귀찮은 작업입니다.
Jasmine에서는 아주 편리한 방법을 제공하고있습니다.
it이나 describe앞에 x 만 추가해주면 됩니다.
<b>(ex : xit, xdescribe)</b>

#### 스파이(Spy)
Jasmine 으로 테스트 작성 시, Spy 로 쉽게 Mock 객체를 만들 수 있습니다.
