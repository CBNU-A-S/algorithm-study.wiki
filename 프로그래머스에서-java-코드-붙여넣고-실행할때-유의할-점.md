[5주차 과제 - 정수 삼각형 문제의 소스 코드](https://github.com/CBNU-A-S/algorithm-study/pull/17/commits/f4b4dcf7b4a27515e9e53b2102ce703b066ad397)를 예시로 들어서 설명하겠습니다.

1. 맨 위 줄에 `package PGS`처럼 package 관련 줄을 삭제한다.

2. 코드 리뷰가 진행되었을 경우 `jinyoung-2 marked this conversation as resolved.` 처럼 코드와 무관한 안내 글도 함께 복사될 수 있으니 이에 유의한다.

3. 맨 마지막에 `public int solution()` 부분을 제출 형식에 맞게 변경해줘야 한다.

    프로그래머스에 요구하는 제출 형식이 `class Solution` 안에 `public int solution()` 형태의 메소드가 들어가 있어야 하기 때문에
예시의 경우 다음과 같이 수정해서 제출하면 된다.

    * `public` 삭제
    * `PGS_43105` -> `Solution`

    ```java
    class Solution {
        public int solution(int[][] triangle) {
            Triangle T = new Triangle(triangle);
            return T.getMaxRoute();
       }
    }
    ```