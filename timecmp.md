## 기능
text1, text2 두 파일의 수정 시간(시/분)을 서로 비교하는 함수
## 요약
text1과 text2 두 파일의 수정 시간 hour와 minute를 서로 비교하여 어느 쪽이 더 먼저 수정되었는지 혹은 서로 같은 시간에 수정되었는지를 출력한다.
hour는 struct tm의 tm_hour, minute은 struct tm의 tm_min이다.
## 결과
```
time compare
text1 is early
```
