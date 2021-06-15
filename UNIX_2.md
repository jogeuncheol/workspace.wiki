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

### 참고
- [access()](http://forum.falinux.com/zbxe/index.php?document_srl=412987&mid=C_LIB)

# unlink
```
#include <unistd.h>

int unlink(const char *path_name);
```
시스템 호출을 사용하여 파일에 대한 디렉토리 항목을 지우고 링크 개수를 감소시키는 함수

파일의 디렉토리 항목에 포함된 모든 디렉토리에 대해 쓰기와 실행 권한이 필요하다


# 