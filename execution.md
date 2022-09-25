# Control fd
pipe 단위로 끊어지는 command 는 simple cmd 와 redir_iter 로 이루어져 있다. 이때 fd 를 최종적으로 어디로 연결하고 execve 를 실행하나를 고려해야 하는데 그 순서는 다음과 같다.(순서대로 업데이트 해야 한다)
```
1. 기존 standard fd(0 == stdin, 1 == stdout, 2 == strerr)
2. pipe 가 존재하면 그에 따라 이전 cmd 의 출력물을 읽어오거나 다음 cmd 에게 출력물을 넘기기 위해 dup2 해야 한다.
3. redirection 이 존재하면 그 file 로 open 하고 dup2 해야 한다.
```