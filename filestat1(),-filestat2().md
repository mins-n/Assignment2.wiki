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