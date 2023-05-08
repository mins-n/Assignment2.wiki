## 요약
text1, text2 두 파일의 크기를 비교한다.

## 기능
text1과 text2 두 파일의 stat.st_size를 비교한다. 결과를 printf를 사용하여 출력한다.

## 결과 예시
```
size compare
sizes are equal
```

## 코드
```
void sizecmp(){
    printf("size compare\n");

    if (stat1.st_size > stat2.st_size)
        printf("text1 is bigger\n\n");
    else if (stat1.st_size < stat2.st_size)
        printf("text2 is bigger\n\n");
    else
        printf("sizes are equal\n\n");
}
```