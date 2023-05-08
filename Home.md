# 광운대학교 소프트웨어공학 Project2
프로젝트 목적은 주어진 스켈레톤 코드를 사용하여 Linux Ubuntu(18.04 LTS)상에서 두 개의 파일을 비교하는 프로그램을 구현이다.

## filestat1(), filestat2()

## filetime1(), filetime2()
### localtime()
```
#include <time.h>
struct tm *localtime(const time_t *timep);
```
localtime(3)함수는 time_t type의 시간을 지역 시간(locale정보)의 struct tm type으로 변환하는 함수이다. time_t type은 주로 time(2)함수를 이용하여 얻습니다.

구조체 struct tm의 구조 
```
struct tm {
int tm_sec; /* 초: 0 ~ 59,(60,61윤초)/
int tm_min; / 분: 0 ~ 59*/
int tm_hour; /* 시: 0 ~ 23 /
int tm_mday; / 일: 1 ~ 31 /
int tm_mon; / 월: 0 ~ 11 (따라서 +1해야 함*/
int tm_year; /* 년: + 1900을 해야 함*/
int tm_wday; /* 요일: 0 ~ 6 /
int tm_yday; / 1월1일부터 경과된 날수: 0 ~ 365 /
int tm_isdst; / daylight적용여부: 0:적용안됨, -값:유효하지 않음 +값:적용시간*/
};
```
timep
```
- 주로 time(2)함수의 return값이나 gettimeofday(2)의 struct timeval의 tv_sec 등으로 
초 단위의 시간을 저장한 변수`
```
RETURN값
```
NOT NULL
- 정상적으로 변환
NULL
- 오류가 발생
```
### filetime 코드
```
void filetime1(){
    time1 = *localtime(&stat1.st_mtime);
}

void filetime2(){
    time2 = *localtime(&stat2.st_mtime);
}
```

## sizecmp()

## blockcmp()

## datecmp()

## [timecmp()](https://github.com/mins-n/Assignment2/wiki/timecmp)
