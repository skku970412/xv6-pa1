# xv6 x86 · 프로세스 우선순위와 상태 조회

성균관대학교 운영체제 과제에서 x86용 xv6에 `getnice`, `setnice`, `ps` 시스템 호출을 추가했습니다. 프로세스가 생성될 때 기본 nice 값은 20입니다.

## 시스템 호출을 따라가는 순서

1. [user.h](user.h)와 [usys.S](usys.S)에서 사용자 프로그램의 호출 선언과 진입점을 확인합니다.
2. [syscall.h](syscall.h)와 [syscall.c](syscall.c)에서 호출 번호 22~24가 어떤 커널 함수로 연결되는지 확인합니다.
3. [sysproc.c](sysproc.c)에서 인자를 읽고, [proc.c](proc.c)에서 PID에 맞는 프로세스를 찾아 nice 값을 읽거나 변경합니다.

## 빌드와 실행

32비트 x86 ELF를 지원하는 GCC와 binutils, QEMU가 있는 환경에서 실행합니다.

```sh
make qemu-nox
```

부팅 후 xv6 셸에서 `ls`로 포함된 프로그램을 확인할 수 있습니다. 새 호출을 시험할 사용자 프로그램은 [Makefile](Makefile)의 `UPROGS` 목록에 추가합니다.

[기반 코드와 빌드 환경](README) · [라이선스](LICENSE)
