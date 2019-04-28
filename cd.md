## cd

![cd](https://github.com/promisemee/Shell/blob/master/img/cd.png)

다른 디렉토리로 이동할 수 있으며 이동에 성공할 경우 현재 경로를 출력한다.

## Code
```
void shell_cd(int argc, char * argv[]){
  char path[BUFSIZE];
  if (argc<2){
    printf("Wrong Usage : cd [dir]\n");
    return;
  }
  if (strcmp(argv[1], "~")==0){   //move to /home/(username)
    char *buf = getlogin();
    char cd[BUFSIZE] = "/home/";
    strcat(cd, buf);
    chdir(cd);
  }
  else if (chdir(argv[1])==-1){
    printf("No such directory : %s\n", argv[1]);
    return;
  }
  printf("%s\n", getcwd(path, sizeof(path)));
  return;
}
```

