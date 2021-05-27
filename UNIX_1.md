# 1. function

### a. signal
- 시그널은 소프트웨어 인터럽트로, 프로세스에 알리는 메시지를 비동기적으로 보낸다.
- 시그널에 따른 미리 지정된 기본 동작을 수행할 수 있다.
- 사용자가 미리 정의해 놓은 홤수에 의해서 무시하거나, 특별한 처리가 가능하다.
- ex) Ctrl + c, Ctrl + d, kill ... 명령이 내려지면 시그널이 발생한다.

> [freebsd - man signal](https://www.freebsd.org/cgi/man.cgi?sektion=3&query=signal)

### b. kill
```c
int kill(pid_t pid, int sig);
```
- 프로세스를 종료하는 명령어
- 터미널에서 특정 프로세스를 종료 시킬 경우 사용한다.
- 또는 다른 프로세스에 시그널을 전달할 때 사용한다.
- ex) kill PID (kill 1024)
- kill -l 로 시그널 목록을 볼 수 있다.

> [freebsd - man kill](https://www.freebsd.org/cgi/man.cgi?query=kill&sektion=1&format=html)

### c. getpid
- 현재 프로세스의 ID를 얻는 함수이다.
- 프로세스의 ID는 프로세스가 생성된 순서대로 번호를 순차적으로 할당한다.
- 번호가 작은 프로세스를 종료해도 우선적으로 사용하지 않는다.
- 최대 프로세스 ID에 도달하면, 1번 부터 사용하지 않는 프로세스 ID를 찾아 할당한다.

> [freebsd - man getpid](https://www.freebsd.org/cgi/man.cgi?query=getpid&sektion=2&apropos=0&manpath=FreeBSD+13.0-RELEASE+and+Ports)

### + getppid
- 부모 프로세스의 ID를 얻는 함수이다.
- 부모 프로세스가 fork() 할 때 자식 프로세스가 생성되며, 생성된 자식 프로세스에서는 생성한 부모 프로세스의 ID를 언제든지 조회 가능하다.
- 자식 프로세스보다 부모 프로세스가 먼저 종료되면 자식 프로세스의 부모 프로세스는 init으로 변경되며, init 프로그램의 PID인 1로 변경된다.

### + fork
- 현재 실행중인 프로세스와 동일한 기능을 하는 새로운 프로세스를 생성한다.
- 새로운 프로세스를 자식 프로세스라고 한다.
- 부모 프로세스와 자식 프로세스는 PID가 서로 다르다.
- 자식 프로세스의 PPID는 부모 프로세스의 PID와 같다.
- 시그널 설정은 상속되지 않는다.
- open된 파일은 유지되지만, file lock은 자식 프로세스에서 해제된다.

> [freebsd - man fork](https://www.freebsd.org/cgi/man.cgi?query=fork&apropos=0&sektion=3&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)

### d. pause
- 퍼즈 함수를 호출하면 시그널을 수신할 때까지 대기 상태가 된다.
- 어떤 시그널이 발생하기 전까지 대기상태를 유지할 때 사용하면 유용하다.

> [freebsd - man pause](https://www.freebsd.org/cgi/man.cgi?query=pause&sektion=3&apropos=0&manpath=FreeBSD+13.0-RELEASE+and+Ports)

### e. sleep
- 지정된 초 만큼 대기하는 함수이다.
- second

> [freebsd - man sleep](https://www.freebsd.org/cgi/man.cgi?query=sleep&apropos=0&sektion=3&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)

### + usleep
- 지정된 밀리초 만큼 대기하는 함수이다.
- millisecond

> [freebsd - man usleep](https://www.freebsd.org/cgi/man.cgi?query=usleep&apropos=0&sektion=3&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)

### f. exit
- 프로세스를 종료할 때 사용된다.
- return과 exit는 시스템의 입장에서는 동일하다.
- 프로세스의 종료 상태를 함수의 인자로 지정하여 사용한다.
- 부모 프로세스에게 알려줄 수 있는 값이다.
- ex) exit(-1) == 오류상태임을 알림

> [freebsd - man exit](https://www.freebsd.org/cgi/man.cgi?query=exit&apropos=0&sektion=3&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)

### g. sigaction
```c
int sigaction(int sig, const struct sigaction *restrict act, struct sigaction *oact);
```
- 특정 시그널의 수신에 대해서 취할 액션을 설정하거나 변경하기 위해서 사용된다.
- `sig`는 시그널을 명시한다. SIGKILL, SIGSTOP을 제외한 모든 시그널이 가능하다.
- `act`가 `null`이 아니라면 `sig`번호를 가지는 시그널에 대해서 act함수가 설정된다.
- `oact`가 `null`이 아니라면 이전의 액션은 `oact`에 저장된다.

### h. SIGUSR1, SIGUSR2
- 사용자 정의 시그널, kill을 통해 시그널 전달.

### 참고
[sigaction](https://www.joinc.co.kr/w/man/2/sigaction)\
[ch6-signal](https://www.joinc.co.kr/w/Site/system_programing/Book_LSP/ch06_Signal)\
[signal - kill](https://m.blog.naver.com/PostView.naver?blogId=it_sion&logNo=220821117699&proxyReferer=https:%2F%2Fwww.google.co.jp%2F)\
[signal 정리](https://m.blog.naver.com/PostView.naver?blogId=shheroes&logNo=220410775078&proxyReferer=https:%2F%2Fwww.google.co.jp%2F)