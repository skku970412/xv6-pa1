# xv6 x86 · 프로세스 상태와 nice 제어

기존 x86용 xv6에 PID로 우선순위를 조회하고 변경하는 인터페이스를 추가한 성균관대학교 운영체제 과제입니다.

## 1. 사용자 프로그램에서 보이는 기능

| 호출 번호 | 인터페이스 | 역할 |
| ---: | --- | --- |
| 22 | `getnice(pid)` | 지정한 프로세스의 nice 값 읽기 |
| 23 | `setnice(pid, value)` | 허용 범위 안에서 nice 값 변경 |
| 24 | `ps(pid)` | 이름, PID, 상태, nice 값 출력 |

## 2. 호출이 커널에 도달하는 경로

1. [user.h](user.h)와 [usys.S](usys.S)에서 사용자 프로그램의 호출 선언과 진입점을 확인합니다.
2. [syscall.h](syscall.h)와 [syscall.c](syscall.c)에서 호출 번호 22~24가 어떤 커널 함수로 연결되는지 확인합니다.
3. [sysproc.c](sysproc.c)에서 인자를 읽고, [proc.c](proc.c)에서 PID에 맞는 프로세스를 찾아 nice 값을 읽거나 변경합니다.

## 3. 직접 확인하기

32비트 x86 ELF를 지원하는 GCC, binutils와 QEMU를 준비합니다. 아래 코드를 xv6용 사용자 테스트 프로그램의 본문에 넣으면, 자기 프로세스의 nice 값을 읽고 같은 값으로 다시 설정한 뒤 상태를 출력합니다.

```c
int pid = getpid();
int value = getnice(pid);
if (value >= 0 && setnice(pid, value) == 0)
  ps(pid);
```

기존 사용자 프로그램과 같은 헤더와 종료 처리를 갖춘 뒤 [Makefile](Makefile)의 `UPROGS`에 등록합니다. 호스트에서 `make qemu-nox`로 부팅하고 xv6 셸에서 프로그램을 실행하세요. 출력한 PID와 nice 값을 처음 읽은 값과 비교합니다.

[기반 코드와 빌드 환경](README) · [라이선스](LICENSE)
