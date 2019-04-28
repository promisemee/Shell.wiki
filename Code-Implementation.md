## Code

1. [shell.c](https://github.com/promisemee/Shell/blob/master/shell.c) : main 함수가 있는 파일. 프로그램의 전체적인 흐름을 볼 수 있으며 사용자의 입력을 읽고 처리한다
  - main() : 메인 함수. shell_loop()를 실행한다
  - shell_loop() : 'exit' 이나 'q'를 입력 받기 전까지 쉘을 무한루프 돌린다
  - read_line()  : 사용자의 입력을 받는다
  - check_line() : 사용자의 입력을 default, pipe, redirection으로 분류한다
  - parse_line() : default 입력을 ' '를 기준으로 나눈다
  - parse_rp()   : pipe와 redirection 입력을 해당 심볼('<', '>', '|')를 기준으로 나눈다
  - handler()    : ^C와 ^Z를 입력해도 쉘이 종료되지 않도록 처리한다
  - error()  : 에러 처리

2. [execute.c](https://github.com/promisemee/Shell/blob/master/execute.c) : 쉘에서 명령어를 실행할 때 필요한 함수가 있는 파일
  - run_default(): default 입력의 명령문을 실행한다
  - run_pipe() : pipe 입력을 실행한다
  - run_redirection() : redirection 입력을 실행한다
  - execute_child() : run_pipe()와 run_redirection() 함수에서 fork()한 child process에서 명령을 실행하기 위한 함수 
  - token_count() : command_builtin() 함수를 위해 token 수를 카운트한다(수정 필요)
  - check_builtin() : 빌트인 함수인지 확인한다
  - command_builtin() : 빌트인 함수를 실행한다

3. [builtin.c](https://github.com/promisemee/Shell/blob/master/builtin.c) : 쉘의 빌트인 함수를 정리해둔 파일. 빌트인 함수에 대해서는 각 문서 참조
  - struct command bulild[] :
  - shell_exit()
  - shell_cd()
  - shell_hi()
  - shell_history()
  - shell_help()
  - shell_bulitin()