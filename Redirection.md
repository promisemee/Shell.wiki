## Redirection 

![redir](https://github.com/promisemee/Shell/blob/master/img/redirection.png)

## Code 
```
//execute.c
void run_redirection(int flag, char ** token){
  //cannot handle multiple redirection!
  int fd, status;
  pid_t pid;
  
  char ** left = malloc(BUFSIZE*sizeof(char*));
  char ** right = malloc(BUFSIZE*sizeof(char*));
  parse_line(token[0], left); 
  parse_line(token[1], right);

  if (flag == 1){   //redirection for >
    pid = fork();
    if (pid<0) error("can't fork");
    if (pid==0){
      fd = open(right[0], O_WRONLY | O_CREAT | O_TRUNC, 0644);
      if (fd<0) error("File Error");
      dup2(fd, STDOUT_FILENO);
      execute_child(left);
      close(fd);
      exit(0);
    }
    else{
      waitpid(pid, &status, 0);
    }
  }
  if (flag == 2){   //redirection for <
    pid = fork();
    if (pid<0) error("can't fork");
    if (pid==0){
      fd = open(right[0], O_RDONLY);
      if (fd<0) error("File Error");
      if (dup2(fd, STDIN_FILENO)==-1){
        perror("dup error");
      }
      execute_child(left);
      close(fd);
      exit(0);
    }
    else waitpid(pid, &status, 0);
  }
}
```