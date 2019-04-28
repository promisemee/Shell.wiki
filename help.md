## help

![help](https://github.com/promisemee/Shell/blob/master/img/help.png)

쉘의 대략적인 설명을 출력하며 해당 git repository의 주소를 붙여놓았다.

## Code
```
void shell_help(int argc, char *argv[]){
  // printf(ANSI_COLOR_YELLOW);
  printf("\n**If you're finding a list of builtin functions, type 'builtin'**\n\n");
  printf("Shell built by Kim Dain, 2019\n\n");
  printf("This shell can do :\n");
  printf("\t* execute commands with execvp()\n");
  printf("\t* execute commands with builtin functions\n");
  printf("\t* Multiple pipelines ('|')\n");
  printf("\t* Redirection ('<', '>')\n");
  printf("\n");
  printf("Checkout my git repo -> https://github.com/promisemee/Shell\n\n");
  // printf(ANSI_COLOR_RESET);

  printf("\n");
```