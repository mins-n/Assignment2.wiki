## 기능
text1, text2 두 파일의 수정 시간(시/분)을 서로 비교하는 함수
## 코드
```
void timecmp(){
    printf("time compare\n");

    // 시간 비교
    if (time1.tm_hour < time2.tm_hour) printf("text1 is early\n");
    else if (time1.tm_hour > time2.tm_hour) printf("text2 is early\n");
    
    // 분 비교
    else if (time1.tm_min < time2.tm_min) printf("text1 is early\n");
    else if (time1.tm_min > time2.tm_min) printf("text2 is early\n");
    else printf("same time\n");
}
```
## 요약
timecmp() 함수는 struct tm을 사용하여 시간 및 분 값을 기준으로 text1 및 text2 두 텍스트 파일의 수정 시간을 비교합니다. 함수는 어떤 파일이 이전에 수정되었는지 또는 두 파일이 동시에 수정되었는지를 나타내는 메시지를 출력합니다.
## 결과
```
time compare
text1 is early
```
