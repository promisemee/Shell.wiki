## exit

![exit](https://github.com/promisemee/Shell/blob/master/img/exit.png)

쉘을 종료한다. 'exit' 외에도 'q'를 입력하여 종료시킬 수 있다.

## Code
```
void shell_exit(int argc, char* argv[]){
  exit(0);
  return;
}
```