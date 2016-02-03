일반적으로 final 키워드는 변수를 상수화하기 위해 사용한다.

**상수** : 값이 변하지 않는 상수

ex) 서버와의 통신 시 응답코드와 같이 `공통적`으로 사용하고, 직접 정수값을 입력하게 되면 `실수하기 쉬운 값`을 보통 상수로 선언하여 사용한다.

```
public static final int SUCCESS_RESPONSE_CODE = 1;
public static final int FAIL_RESPONSE_CODE = 0;

if (SUCCESS_RESPONSE_CODE) {
    ...
} else if (FAIL_RESPONSE_CODE) {
    ...
} else {
    ...
}
```

이외에 클래스나 메소드 앞에 붙은 final의 경우에는 다음과 같은 의미를 갖는다.

**클래스 앞에 붙는 경우** : 해당 클래스를 다른 클래스가 상속해서 사용할 수 없도록 하기 위해 사용

**메소드 앞에 붙는 경우** : 해당 메소드를 오버라이딩할 수 없도록 하기 위해 사용