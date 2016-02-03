Scanner는 BufferedReader보다 속도가 현저히 느리므로 되도록이면 BufferedReader를 사용하자.

일반적으로 다음과 같이 사용한다.

```
BufferedReader br = new BufferedReader(new InputStreamReader(System.in));

int testCase = Integer.parseInt(br.readLine().trim()); // 테스트 케이스 갯수

for (int t = 0; t < testCase; t++) {
    // 32 54 90 과 같이 공백 문자를 기준으로 한 문자열에 여러개의 숫자가 입력된 경우
    StringTokenizer st = new StringTokenizer(br.readLine()); 
    int val1 = Integer.parseInt(st.nextToken()); // 32라는 숫자가 val1에 대입된다.
}
```