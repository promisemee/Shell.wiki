# Pipeline('|')

## Screenshot
![pipe](https://github.com/promisemee/Shell/blob/master/img/pipe.png)

파이프는 인터프로세스 커뮤니케이션의 한 방법으로 한 데이터 처리의 출력이 다음 데이터의 입력으로 이어지는 형태로 연결되는 구조를 말한다. pipe()함수를 이용하여 구현하며 본 쉘에서는 fork() 함수와 while 루프를 이용하여 한 커맨드 라인에 파이프를 여러개 쓸 수 있도록 만들었다.

## Code 
```
//execute.c
void run_pipe(int pn, char ** tokens){
  int fd[2];
  pid_t pid, mpid;
  int fd_b, i;
  i = 0;
  int status;
  char ** command = malloc(BUFSIZE * sizeof(char*));
  char ** temp = malloc(BUFSIZE * sizeof(char*));

  parse_line(tokens[i], command);

  mpid = fork();

  if (mpid<0) error("can't fork:");

  if (mpid == 0){
    while(command != NULL){   //repeat untill end of command
      pipe(fd);
      pid = fork();
      if (pid<0){
        error("can't fork : ");
      }
      if (pid == 0){
        dup2(fd_b, 0);
        if (tokens[i+1]!='\0'){
          dup2(fd[1], 1);
        }
        close(fd[0]);
        execute_child(command);
        exit(0);
      }
      else{
        wait(NULL);
        close(fd[1]);
        fd_b = fd[0];
        i++;
        if (tokens[i] == '\0')  command = NULL;
        else  parse_line(tokens[i], command);
      }
    }
    exit(0);
  }
  else{
    waitpid(mpid, &status, 0);
  }
}
```