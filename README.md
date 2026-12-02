<div align="center">

# philosophers

**식사하는 철학자 문제를 스레드와 뮤텍스(필수), 프로세스와 세마포어(보너스)로 푼 42서울 과제**

![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![pthread](https://img.shields.io/badge/pthread_·_mutex-555555?style=flat-square)
![semaphore](https://img.shields.io/badge/POSIX_semaphore_·_fork-555555?style=flat-square)
![42Seoul](https://img.shields.io/badge/42Seoul-3서클-000000?style=flat-square)
![score](https://img.shields.io/badge/score-125%25-2EA44F?style=flat-square)

</div>

> 동료 평가 코멘트: "AI나 기존 code를 참조하여 copy한 것이 아니고 고민하셔서 직접 작성하신 code임을 알 수 있었습니다." (125%, 보너스 포함)

## 과제 소개

둥근 테이블에 철학자들이 앉아 먹고, 자고, 생각하기를 반복합니다. 포크는 철학자 사이에 하나씩 있고, 양손에 포크를 쥐어야 먹을 수 있습니다. 정해진 시간 안에 먹지 못한 철학자가 생기면 시뮬레이션이 끝납니다. 철학자끼리는 대화할 수 없고, 아무도 굶어 죽지 않게 해야 합니다.

| 구분 | 철학자 | 포크 |
|:--|:--|:--|
| 필수 | 스레드 하나 | 철학자 사이에 하나씩, 뮤텍스로 보호 |
| 보너스 | 프로세스 하나 (부모 프로세스는 철학자가 아님) | 테이블 가운데에 모아 두고 세마포어로 개수 관리 |

## 필수: 스레드와 뮤텍스

- 모든 철학자가 공유하는 `t_info` 구조체에 생존 여부, 식사 목표를 채운 인원, 출력 가능 여부를 두고, 이 값을 읽거나 쓸 때는 항상 뮤텍스를 잡습니다.
- 포크마다 사용 상태(`USE`/`UNUSED`)와 뮤텍스를 따로 둡니다. 뮤텍스를 잡은 상태에서 포크가 비어 있을 때만 집습니다.
- 메인 스레드가 `MUTEX_LIVE`를 잡은 채 철학자 스레드를 모두 만들고, 시작 시간을 기록한 뒤 풀어서 모든 철학자가 같은 시각에 출발합니다.
- 별도의 감시 스레드 없이, 각 철학자가 포크를 기다리는 동안과 먹고 자는 동안 스스로 굶은 시간을 확인합니다.
- 출력은 상태(생각, 포크, 식사, 수면, 사망)마다 뮤텍스를 나눠 출력 대기가 한곳에 몰리지 않게 했습니다. 누군가 죽으면 출력 뮤텍스를 모두 잡고 `died`를 찍은 뒤 출력 불가로 바꿔, 사망 이후에는 아무것도 출력되지 않습니다.

**교착 상태 막기.** 짝수 번호 철학자가 먼저 포크를 잡고, 짝수가 모두 잡고 나면 홀수가 출발합니다. 인원이 홀수일 때 마지막 철학자는 짝수와 같이 출발해서 1번과 포크를 두고 다투지 않게 했습니다.

**시간 맞추기.** `usleep`은 요청한 시간보다 늦게 깨어날 수 있습니다. 그래서 기다릴 시간의 80%만 `usleep`으로 자고, 나머지는 `gettimeofday`로 시각을 확인하며 100µs씩 끊어 기다립니다. 기다리는 중에도 사망 여부를 확인해 사망을 10ms 안에 감지하도록 했습니다.

## 보너스: 프로세스와 세마포어

- `fork`로 철학자 프로세스를 만들고, 포크 개수(`fork`), 출력 권한(`print`), 식사 완료(`all_eat`), 출발 순서(`start_wait`) 세마포어 4개를 씁니다.
- 각 철학자 프로세스 안에 감시 스레드를 하나 두고 200µs마다 굶은 시간을 확인합니다.
- 프로세스를 만드는 데 시간이 걸려 출발 시각이 어긋났습니다. 반복문 한 번에 평균 100µs 정도 걸리는 것을 확인하고, `인원 수 × 100µs + 5ms`를 시작 시각에 더해 모든 프로세스가 그 시각까지 기다렸다가 출발하게 했습니다.
- 홀수 번호가 먼저 출발하고, 홀수 한 명이 포크를 다 잡을 때마다 `start_wait`을 올려 짝수 한 명이 출발합니다.
- 부모 프로세스는 `all_eat`을 인원 수만큼 기다린 뒤 자식을 모두 종료합니다. 식사 횟수 인자가 없으면 한 번 더 기다리게 해서 사망으로만 끝나게 했습니다.
- 철학자가 굶으면 사망 메시지를 출력한 뒤 `print`를 돌려주지 않아 다른 프로세스의 출력을 막고, `all_eat`을 인원 수보다 하나 더 올려 부모가 바로 정리하게 합니다.

**어려웠던 부분.** `sem_open`은 이름으로 세마포어를 만들기 때문에, 이전 실행에서 `sem_unlink`를 하지 않고 끝나면 같은 이름이 남아 있습니다. `sem_unlink`는 이미 열린 세마포어 동작에 영향을 주지 않으므로 `sem_open` 직후에 바로 `unlink`했습니다.

## 버전 기록

처음에는 뮤텍스 개념을 제대로 이해하지 못해 구현을 세 번 다시 만들었습니다.

| 폴더 | 내용 |
|:--|:--|
| `philo/` | 첫 구현. 감시 스레드(`monitoring.c`)가 철학자 상태를 확인 |
| `philo_2/` | 두 번째 구현 |
| `philo_bonus/` | 보너스 초기 시도 |
| **`mk3/`** | 최종 구현. `mandatory/`(스레드), `bonus/`(프로세스) |

## 실행 가이드

아래 화면은 GitHub Actions 가상 머신에서 실제로 실행한 결과입니다. 창 제목에 macOS가 붙은 화면과 빌드 화면 일부는 Apple Silicon Mac(macOS, Apple clang 21)에서, 나머지는 Ubuntu(x86_64, gcc 15)에서 찍었습니다. 최종 구현은 `mk3/` 폴더에 있습니다.

### 준비물

| 운영체제 | 설치 명령 |
|:--|:--|
| macOS | `xcode-select --install` |
| Ubuntu | `sudo apt install build-essential git` |

```bash
uname -sm
cc --version
make --version
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/philosophers/m00-env.png" width="720" alt="도구 확인 (macOS)">

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/philosophers/00-env.png" width="720" alt="도구 확인 (Ubuntu)">

### 1단계. 코드 받기

```bash
git clone https://github.com/duckgii/philosophers.git
cd philosophers
ls . mk3
```

`mk3/` 안에 `mandatory/`(필수)와 `bonus/`(보너스)가 있으면 됩니다. `philo/`, `philo_2/`, `philo_bonus/`는 이전 버전입니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/philosophers/01-clone.png" width="720" alt="코드 받기">

### 2단계. 필수(philo) 빌드

```bash
cd mk3/mandatory
make
```

이 코드는 42서울 클러스터의 컴파일러 기준으로 작성했습니다. 최신 clang과 gcc는 `free2.c`의 쓰지 않는 변수 `idx`를 경고로 잡고, `-Werror` 때문에 빌드가 멈춥니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/philosophers/90-mac-build-error.png" width="720" alt="macOS 기본 make 실패">

`-Werror`만 빼고 빌드하면 `philo`가 만들어집니다. macOS와 Ubuntu 모두 같은 명령입니다.

```bash
make CFLAGS='-Wall -Wextra'
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/philosophers/m03-make.png" width="720" alt="macOS make 성공">

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/philosophers/03-make.png" width="720" alt="Ubuntu make 성공">

### 3단계. 인자 형식과 잘못된 인자

```bash
./philo <철학자 수> <죽는 시간> <먹는 시간> <자는 시간> [각자 먹을 횟수]
```

시간 단위는 ms입니다. 인자가 4개나 5개가 아니거나, 0 이하이거나, 숫자가 아니면 `Arguments are invalid!!`를 출력하고 종료 코드 1로 끝납니다.

```bash
./philo 5 800 200
./philo 5 -800 200 200
./philo 0 800 200 200
./philo 5 800 abc 200
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/philosophers/04-args-error.png" width="720" alt="잘못된 인자">

### 4단계. 아무도 죽지 않는 경우

```bash
./philo 5 800 200 200
```

출력은 `시작 후 경과 시간(ms) 철학자 번호 상태` 형식입니다. 5명이 먹고, 자고, 생각하기를 반복하며 멈추지 않습니다. 끝내려면 `Ctrl+C`를 누릅니다. 아래 화면은 3초 동안 나온 출력입니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/philosophers/u05-no-death.png" width="720" alt="5 800 200 200">

### 5단계. 먹을 횟수를 정해 끝내기

다섯 번째 인자를 주면 모두 그 횟수만큼 먹었을 때 스스로 끝납니다.

```bash
./philo 5 800 200 200 3
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/philosophers/u05c-mandatory-must-eat.png" width="720" alt="5 800 200 200 3">

출력을 파일로 받아 철학자마다 몇 번 먹었는지 세어 보면, 세 번 돌려 세 번 모두 아무도 죽지 않고 7번 이상씩 먹은 뒤 끝났습니다.

```bash
./philo 5 800 200 200 7 > eat.txt
grep 'is eating' eat.txt | awk '{print $2}' | sort | uniq -c
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/philosophers/m08-must-eat-count.png" width="720" alt="7번씩 먹기 (macOS, 3회)">

더 오래 돌려도 죽지 않는지 확인했습니다. 20번씩 먹는 동안 약 10초, 511줄이 출력됐고 사망은 없었습니다. 여유가 10ms뿐인 `4 410 200 200`도 세 번 모두 아무도 죽지 않았습니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/philosophers/u05b-no-death-count.png" width="720" alt="20번씩 먹기">

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/philosophers/u06-410.png" width="720" alt="4 410 200 200 세 번">

### 6단계. 죽는 경우

철학자가 1명이면 포크가 하나뿐이라 먹지 못하고, 죽는 시간인 800ms에 `died`가 찍힙니다.

```bash
./philo 1 800 200 200
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/philosophers/m09-death-1.png" width="720" alt="철학자 1명">

`4 310 200 100`은 먹는 데 200ms, 자는 데 100ms가 걸려 다음 차례를 기다리는 사이에 310ms가 지나 버립니다. 사망 메시지 뒤에는 아무것도 출력되지 않습니다.

```bash
./philo 4 310 200 100
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/philosophers/m10-death-4.png" width="720" alt="4 310 200 100 사망">

### 7단계. 보너스(philo_bonus) 빌드

```bash
cd ../bonus
make
```

필수와 같은 이유로 `-Werror`에서 멈춥니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/philosophers/m11-bonus-default.png" width="720" alt="보너스 기본 make 실패 (macOS)">

macOS에서는 `-Werror`만 빼면 됩니다.

```bash
make CFLAGS='-Wall -Wextra'
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/philosophers/m12-bonus-make.png" width="720" alt="보너스 make (macOS)">

Ubuntu에서는 `O_CREAT`가 선언되지 않았다는 에러가 하나 더 납니다. macOS에서는 다른 헤더를 통해 `O_CREAT`가 함께 선언되지만, Linux에서는 `fcntl.h`를 따로 불러와야 하기 때문입니다. 코드를 고치지 않고 `-include fcntl.h`로 헤더를 붙여 빌드합니다.

```bash
make CFLAGS='-Wall -Wextra -pthread -include fcntl.h'
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/philosophers/11-bonus-default.png" width="720" alt="보너스 기본 make 실패 (Ubuntu)">

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/philosophers/12-bonus-make.png" width="720" alt="보너스 make (Ubuntu)">

### 8단계. 보너스 실행

인자는 필수와 같습니다. 철학자 하나가 프로세스 하나입니다.

```bash
./philo_bonus 5 800 200 200
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/philosophers/u13-bonus-run.png" width="720" alt="보너스 5 800 200 200">

```bash
./philo_bonus 5 800 200 200 3
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/philosophers/u14-bonus-must-eat.png" width="720" alt="보너스 5 800 200 200 3">

7번씩 먹게 하고 횟수를 세면 모두 7번 이상 먹고 사망 없이 끝났습니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/philosophers/u14b-bonus-must-eat-count.png" width="720" alt="보너스 7번씩 먹기 집계">

죽는 경우도 필수와 같은 결과가 나옵니다.

```bash
./philo_bonus 4 310 200 100
./philo_bonus 1 800 200 200
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/philosophers/u15-bonus-death-4.png" width="720" alt="보너스 4 310 200 100 사망">

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/philosophers/u16-bonus-death-1.png" width="720" alt="보너스 철학자 1명">

### 9단계. 정리

```bash
cd ../mandatory && make fclean
cd ../bonus && make fclean
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/philosophers/17-fclean.png" width="720" alt="make fclean">

### 자주 나는 문제

**`make`가 `variable 'idx' set but not used` 같은 에러로 멈춥니다.**

최신 컴파일러가 경고를 더 많이 잡고 `-Werror`가 그 경고를 에러로 바꾼 것입니다. 2단계, 7단계처럼 `make CFLAGS='-Wall -Wextra'`로 빌드하세요.

**Ubuntu에서 보너스 빌드가 `O_CREAT undeclared`로 멈춥니다.**

7단계의 `-include fcntl.h`를 붙여 빌드하세요.

**보너스 출력을 파일이나 파이프로 받으면 아무것도 안 나옵니다.**

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/philosophers/m13-bonus-no-death.png" width="720" alt="보너스 출력을 파일로 받았을 때">

철학자 프로세스는 `printf`로 출력하고, 부모 프로세스가 끝날 때 `kill`로 정리됩니다. 터미널에 바로 찍을 때는 줄마다 출력되지만, 파일이나 파이프로 보내면 출력이 버퍼에 쌓여 있다가 프로세스와 함께 사라집니다. 보너스는 터미널에서 직접 실행해서 보세요. 결과를 파일로 남기고 싶다면 `script` 명령으로 터미널 출력을 그대로 기록하면 됩니다(위 8단계 집계 화면이 그렇게 만든 것입니다).

Ubuntu에서 실제로 쓴 명령입니다.

```bash
script -qefc './philo_bonus 5 800 200 200 7' eat.txt
```

**가상 머신에서 출력을 파일로 받으면 가끔 철학자가 죽습니다.**

가상 머신에서 출력을 파일로 받으며 돌렸을 때 사망이 찍힌 적이 있습니다. 위 4~5단계 화면을 찍을 때는 사망이 없었습니다.

- macOS 가상 머신(CPU 3개)에서 `./philo 4 410 200 200 > log.txt`: 한 번 410ms에 사망
- Ubuntu 가상 머신에서 `./philo 5 800 200 200 7 > eat.txt`: 두 번 돌려 두 번 모두 한 명이 사망(1000ms, 3402ms)

시간 여유가 적거나 컴퓨터가 바쁘면 결과가 달라질 수 있으니, 평가하듯 확인하려면 다른 프로그램을 끄고 터미널에서 직접 여러 번 돌려 보세요.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/philosophers/m06-no-death-4.png" width="720" alt="macOS에서 4 410 200 200">

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/philosophers/08-must-eat-count.png" width="720" alt="Ubuntu에서 5 800 200 200 7 파일 출력">

## 공부한 개념

- **Data race.** 둘 이상의 스레드가 같은 데이터에 동시에 접근하고 그중 하나 이상이 값을 바꾸는 상황입니다. 실행 순서에 따라 결과가 달라지는 race condition의 한 종류입니다.
- **뮤텍스.** 공유 자원이나 임계 영역에 한 번에 하나의 스레드만 들어가게 합니다.
- **세마포어.** 정해진 개수만큼 동시에 접근을 허용합니다. 각 프로세스가 값을 확인하고 바꿀 수 있어 프로세스 사이의 동기화에 씁니다.
