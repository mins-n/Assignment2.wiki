# 광운대학교 소프트웨어공학 Project2
프로젝트 목적은 주어진 스켈레톤 코드를 사용하여 Linux Ubuntu(18.04 LTS)상에서 두 개의 파일을 비교하는 프로그램을 구현이다.

## filestat1(), filestat2()
### stat()
```
#include <sys/types.h>
#include <sys/stat.h>
#include <unistd.h>
```
int stat(const char *path, struct stat *buf);

파일의 크기, 파일의 권한, 파일의 생성일시, 파일의 최종 변경일 등, 파일의 상태나 파일의 정보를 얻는 함수.
stat(2) 함수는 symbolic link인 파일을 path로 넘기면 그 원본 파일의 정보를 얻는다.

구조체 stat의 구조
```
struct stat {
dev_t st_dev; /* ID of device containing file /
ino_t st_ino; / inode number /
mode_t st_mode; / 파일의 종류 및 접근권한 /
nlink_t st_nlink; / hardlink 된 횟수 /
uid_t st_uid; / 파일의 owner /
gid_t st_gid; / group ID of owner /
dev_t st_rdev; / device ID (if special file) /
off_t st_size; / 파일의 크기(bytes) /
blksize_t st_blksize; / blocksize for file system I/O /
blkcnt_t st_blocks; / number of 512B blocks allocated /
time_t st_atime; / time of last access /
time_t st_mtime; / time of last modification /
time_t st_ctime; / time of last status change */
};
```

return 값
```
0 : 정상적으로 파일의 정보를 조회하였다.
-1 : 오류가 발생하였으며, 상세한 오류내용은 errno 전역변수에 설정된다.
```

### filestat 코드
```
void filestat1(){
    const char* File1 = "text1";
    if (stat(File1, &stat1) < 0) {
        printf("File name %s does not exist\n", File1);
        _exit(0);
    }
}

void filestat2(){
    const char* File2 = "text2";
    if (stat(File2, &stat2) < 0) {
        printf("File name %s does not exist\n", File2);
        _exit(0);
    }
}
```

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

## [sizecmp()](https://github.com/mins-n/Assignment2/wiki/sizecmp)

## [blockcmp()](https://github.com/mins-n/Assignment2/wiki/blockcmp)

## datecmp()

## timecmp()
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
