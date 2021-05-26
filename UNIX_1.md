# 1. function

### a. signal
- 시그널은 소프트웨어 인터럽트로, 프로세스에 알리는 메시지를 비동기적으로 보낸다.
- 시그널에 따른 미리 지정된 기본 동작을 수행할 수 있다.
- 사용자가 미리 정의해 놓은 홤수에 의해서 무시하거나, 특별한 처리가 가능하다.
- ex) Ctrl + c, Ctrl + d, kill ... 명령이 내려지면 시그널이 발생한다.

> [freebsd - man signal](https://www.freebsd.org/cgi/man.cgi?sektion=3&query=signal)

### b. kill
- 프로세스를 종료하는 명령어
- 터미널에서 특정 프로세스를 종료 시킬 경우 사용한다.
- ex) kill PID (kill 1024)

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
