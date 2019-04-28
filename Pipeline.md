## Pipeline

![pipe](https://github.com/promisemee/Shell/blob/master/img/pipe.png)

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