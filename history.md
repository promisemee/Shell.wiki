## history
![history](https://github.com/promisemee/Shell/blob/master/img/history.png)

사용자가 사용한 명령어의 목록을 보여준다. history -c 명령어를 이용하면 history 목록이 초기화 된다.

## Code
```
//shell.h
char history[BUFSIZE][LINESIZE];		
int i;
```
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