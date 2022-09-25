# Control fd
## command 단위
pipe 단위로 끊어지는 command 는 simple cmd 와 redir_iter 로 이루어져 있다. 이때 fd 를 최종적으로 어디로 연결하고 execve 를 실행하나를 고려해야 하는데 그 순서는 다음과 같다.(순서대로 업데이트 해야 한다)
```
1. 기존 standard fd(0 == stdin, 1 == stdout, 2 == strerr)
2. pipe 가 존재하면 그에 따라 이전 cmd 의 출력물을 읽어오거나 다음 cmd 에게 출력물을 넘기기 위해 dup2 해야 한다.
3. redirection 이 존재하면 그 file 로 open 하고 dup2 해야 한다.
```
## cat 의 우선 순위
```
bash-3.2$ ls | cat  b.txt | cat a.txt 
cdaf
r
g
rg
rs
fgr
eg
e
bash-3.2$ cat b.txt 
a.txt
b.txt
c.txt
execve.c
func_test
jayoon
test
```
일단 기본적으로 1) standard fd, 2)pipe, 3) redirection 을 확인하고 update 를 하며 마지막에 인자가 있고, 그 인자가 올바르다면 내부적으로 그 파일의 fd 로 연결되는 모양이다.