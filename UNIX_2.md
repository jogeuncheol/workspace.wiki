# access
```
#include <unistd.h>

int access(const char *path_name, int mode);
```
파일의 권한을 확인하는 함수

### mode
- 1. F_OK 파일이 존재하는지 확인
- 2. R_OK 읽기 가능한지 확인
- 3. W_OK 쓰기 가능한지 확인
- 4. X_OK 실행 가능한지 확인

### return
- 0 R_W_X 가능하거나 F 파일이 존재함
- -1 mode에 대해 하나 이상 거절되었거나 에러가 있음. 자세한 내용은 errno에 세팅됨

### 참고
- [access()](http://forum.falinux.com/zbxe/index.php?document_srl=412987&mid=C_LIB)

# unlink
```
#include <unistd.h>

int unlink(const char *path_name);
```
시스템 호출을 사용하여 파일에 대한 디렉토리 항목을 지우고 링크 개수를 감소시키는 함수

파일의 디렉토리 항목에 포함된 모든 디렉토리에 대해 쓰기와 실행 권한이 필요하다


# waitpid / wait
```
#include <sys/wait.h>

pid_t wait(int *wstatus);
pid_t waitpid(pid_t pid, int *wstatus, int options);
```

waitpid 함수는 인수로 주어진 pid 번호의 자식프로세스가 종료되거나, 시그널 함수를 호출하는 신호가 전달될때까지 waitpid 호출한 영역에서 일시 중지 된다.

정확하게는 시스템이 종료된 자식 프로세스에 대한 상태 정보를 얻을 때 까지 프로세스를 중지한다.

waitpid 함수를 호출 할 때 적절한 자식 프로세스에 대한 상태 정보가 이미 시스템에 있는 경우 waitpid 함수는 즉시 리턴된다.

자식 프로세스의 종료상태를 회수할 때 사용된다.

waitpid 함수는 자식 프로세스가 종료될 때 까지 차단되는 것을 원하지 않을 경우, 옵션을 사용하여 차단을 방지할 수 있다.

만약 pid로 지정된 자식 프로세스가 waitpid 함수 호출전에 이미 종료 되었다면, 함수는 즉시 리턴하고 자식 프로세스는 좀비프로세스로 남는다.

- pit_t pid
대기해야하는 자식 프로세스를 지정한다.
- 1. 0보다 큰 경우 waitpid 함수는 프로세스 ID가 pid와 동일한 특정 프로세스의 종료를 기다린다.
- 2. 0인경우 프로세스의 그룹 ID가 pid와 같은 프로세스의 종료를 기다린다.
- 3. -1인 경우 자식 프로세스의 종료를 기다린다.
- 4. -1보다 작은 경우 그룹 ID가 pid의 절대 값과 동일한 프로세스의 종료를 기다린다.

