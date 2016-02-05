## Static initialize block

`static` 키워드를 사용하여 변수를 선언하게 되면 별도의 인스턴스 생성 없이 그 변수에 바로 접근할 수 있다.

```
class Main {
    public static foo = 3;
    public static void main(String[] args) {
        System.out.println(foo); // 3
    }
}
```

근데 여기서 변수 선언보다 좀 더 복잡한 종류의 로직을 구성하고 싶다면(예를 들어 에러 핸들링같은?)

static initialize block을 사용한다.

static block은 다음과 같이 간단히 구성할 수 있다.
```
class Main {
    static {
        // ...
    }
}
```

굳이~ static block을 사용하지 않고 똑같은 기능을 구현하려면,

private static method를 사용하면 된다.

```
class Whatever {
    public static varType myVar = initializeClassVariable();
        
    private static varType initializeClassVariable() {

        // initialization code goes here
    }
}
```

(부연설명 : 인스턴스 변수의 경우 생성자함수에서 초기화를 해주거나 초기화하는 메서드를 직접 만든 뒤, 이 메서드를 생성자 함수에서 호출해준다.)


출처 : [click to link](https://docs.oracle.com/javase/tutorial/java/javaOO/initial.html)