Scanner는 BufferedReader보다 속도가 현저히 느리므로 되도록이면 BufferedReader를 사용하자.

일반적으로 다음과 같이 사용한다.

```
BufferedReader br = new BufferedReader(new InputStreamReader(System.in));

int testCase = Integer.parseInt(br.readLine().trim());

for (int t = 0; t < testCase; t++) {
    StringTokenizer st = new StringTokenizer(br.readLine());
    int val1 = Integer.parseInt(st.nextToken());
}
```