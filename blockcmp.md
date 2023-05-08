## 요약
파일의 블럭 수를 비교하는 함수

## 기능
stat1과 stat2의 st_blocks를 비교해서 어느 파일의 블락이 더 큰지 혹은 서로 같은지 출력한다.

## 결과 예시
```
block compare
text1 is bigger
```

## 코드
```
void blockcmp(){
    printf("block compare\n");
    if (stat1.st_blocks > stat2.st_blocks) printf("text1 is bigger\n\n");
    else if (stat1.st_blocks < stat2.st_blocks) printf("text2 is bigger\n\n");
    else printf("sizes are equal\n\n");
}
```