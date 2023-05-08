## 요약
text1, text2 두 파일의 수정 날짜(연도/월/일)를 비교하는 함수

## 코드
```
void datecmp(){
    printf("date compare\n");

    // 연도 비교
    if (time1.tm_year < time2.tm_year) printf("text1 is early\n\n");
    else if(time1.tm_year > time2.tm_year) printf("text2 is early\n\n");
    // 월 비교
    else if (time1.tm_mon < time2.tm_mon) printf("text1 is early\n\n");
    else if (time1.tm_mon > time2.tm_mon) printf("text2 is early\n\n");
    // 날짜 비교
    else if (time1.tm_mday < time2.tm_mday) printf("text1 is early\n\n");
    else if (time1.tm_mday > time2.tm_mday) printf("text2 is early\n\n");
    else printf("same date\n\n");
}
```
## 기능
text1과 text2 두 파일의 month와 date를 비교한다. 결과를 printf를 사용하여 출력한다.
연도, 월, 날짜 : tm_year, tm_mon, tm_mday

## 결과 예시
```
date compare
text1 is early
```