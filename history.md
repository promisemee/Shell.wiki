## history
![history](https://github.com/promisemee/Shell/blob/master/img/history.png)

사용자가 사용한 명령어의 목록을 보여준다. history -c 명령어를 이용하면 history 목록이 초기화 된다.

## Code

history 버퍼를 만들어 사용자 입력을 버퍼사이즈만큼 저장하며 i로 입력된 수를 저장한다. 

```
//shell.h
char history[BUFSIZE][LINESIZE];		
int i;
```


반복문을 통해 history 버퍼에 저장된 사용자 입력을 출력한다. 만약 history -c 입력이 들어온다면 history 버퍼를 초기화한다. 

사용자 입력이 버퍼 사이즈를 초과하였을 때는 고려하지 않았다. 실질적으로 초과할 일이 없을 것이라 예상했다.


```
//builtin.c
void shell_history(int argc, char * argv[]){
  int k = 0;
  int j = 1;
  if (argc>1){    //has argument
    if (strcmp(argv[1], "-c")==0){   //clear history
      i = 0;
      for(int p = 0; p<=i;p++){
        strcpy(history[p], "\0");
      }
    }
    return;
  }

  while(k<i){
    if (strcmp(history[k], "\0")==0) k++;   //pass empty line
    else{
      printf("  %d    %s\n", j, history[k]);
      j++;
    }
    k++;
  }
}

```