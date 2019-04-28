## builtin

![builtin](https://github.com/promisemee/Shell/blob/master/img/builtin.png)

쉘에서 구현한 builtin 함수의 이름과 간략한 설명을 출력한다. 기존 bash에서 help에 해당하는 명령어이다.

## Code
```
void shell_builtin(int argc, char * argv[]){
  int k = size_built;
  printf("\n* List of Shell Builtin Functions\n\n");
  int i = 0;
  for(int i=0;i<k;i++){
    printf(" %s\n", built[i].builtin);
  }
  printf("\n");
  return;
}
```