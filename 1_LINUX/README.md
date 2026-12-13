# 🐧 Linux 기초 및 실습 (1_LINUX)

반도체 설계 환경에서 사용하는 Linux의 기본 명령어와 셸 스크립트, Vim 편집기, Git을 활용한 형상관리에 대해 배운 내용을 정리하였다.

[← 메인 페이지로 돌아가기](../README.md)

## 목차

1. [Linux와 반도체 설계 환경](#1-linux와-반도체-설계-환경)
2. [파일 시스템과 경로](#2-파일-시스템과-경로)
3. [기본 명령어](#3-기본-명령어)
4. [파일 및 디렉터리 관리](#4-파일-및-디렉터리-관리)
5. [VI와 Vim 편집기](#5-vi와-vim-편집기)
6. [파일 압축 및 해제](#6-파일-압축-및-해제)
7. [명령어 연결과 리다이렉션](#7-명령어-연결과-리다이렉션)
8. [파일 권한과 프로세스 관리](#8-파일-권한과-프로세스-관리)
9. [셸 스크립트와 자동화](#9-셸-스크립트와-자동화)
10. [Git과 GitHub](#10-git과-github)
11. [SSH 인증 및 저장소 연결](#11-ssh-인증-및-저장소-연결)
12. [Git을 활용한 협업](#12-git을-활용한-협업)

---

## 1. Linux와 반도체 설계 환경

### Linux란?

- 소스 코드가 공개된 오픈소스 운영체제 계열이다.
- 서버, 임베디드 장비, Android 기기 등 다양한 환경에서 활용된다.

### 반도체 설계에서 Linux를 사용하는 이유?

반도체 설계 프로그램은 많은 연산 자원과 저장 공간이 필요할 수 있다. 또한 여러 엔지니어가 함께 작업하기 때문에 공용 서버에 접속하여 설계 파일과 작업 환경을 공유하는 방식이 효율적이다.

<details>
<summary>💡 추가 개념</summary>

**서버(Server)** : 데이터를 저장하거나 프로그램을 실행하는 컴퓨터

**클라이언트(Client)** : 네트워크를 통해 서버에 접속하여 자원을 이용하는 컴퓨터

**CPU 아키텍처** : 프로그램을 설치할 때 사용하는 컴퓨터에 맞는 버전을 선택해야 한다. 일반적인 Intel·AMD PC는 x64, x86_64, amd64 등의 표기를 사용하고 ARM 기반 기기는 ARM64, aarch64 등의 표기를 사용한다.

</details>

## 2. 파일 시스템과 경로

Linux의 파일 시스템은 `/`를 가장 위에 두고 여러 디렉터리가 연결되는 계층 구조이다.

| 기호 | 의미 |
|---|---|
| `/` | 최상위 디렉터리(Root) |
| `~` | 사용자의 홈 디렉터리 |
| `.` | 현재 디렉터리 |
| `..` | 상위 디렉터리 |

### 절대 경로와 상대 경로

- 절대 경로 : `/`부터 목적지까지 전체 경로를 나타낸다.
- 상대 경로 : 현재 작업 위치를 기준으로 목적지를 나타낸다.

현재 위치가 `/home/user`라고 가정하고 경로를 이동해 보자.

```bash
cd /home/user/test1 # 절대 경로로 이동
cd ..              # 상위 디렉터리로 이동
cd test1           # 상대 경로로 이동
pwd                # 현재 위치 확인
```

<details>
<summary>예상 출력 결과</summary>

```text
/home/user/test1
```

</details>

> 위 예시는 test1 디렉터리가 이미 존재한다고 가정한 것이다.

## 3. 기본 명령어

### 3-1. 현재 작업 위치 확인하기 (pwd)

```bash
pwd # 현재 작업 중인 디렉터리의 경로 출력
```

<details>
<summary>예상 출력 결과</summary>

```text
/home/user
```

</details>

### 3-2. 파일 목록 확인하기 (ls)

| 명령어 | 기능 |
|---|---|
| `ls` | 파일 및 디렉터리 목록 출력 |
| `ls -a` | 숨김 항목까지 출력 |
| `ls -l` | 권한 등 상세 정보 출력 |
| `ls -al` | 숨김 항목을 포함한 상세 정보 출력 |

<details>
<summary>💡 추가 개념</summary>

Linux에서는 이름 앞에 `.`이 붙은 파일을 숨김 파일로 취급한다. 설정 정보가 들어 있을 수 있으므로 함부로 수정하거나 삭제하지 않도록 주의한다.

</details>

### 3-3. 명령어 사용법 확인하기 (man)

```bash
man ls # ls 명령어의 매뉴얼 확인
```

매뉴얼에서는 Space로 아래쪽 이동, `b`로 위쪽 이동, `/검색어`로 검색, `q`로 종료할 수 있다.

## 4. 파일 및 디렉터리 관리

### 4-1. 디렉터리 생성하기 (mkdir)

```bash
mkdir test1                 # test1 디렉터리 생성
mkdir -p test1/test2/test3  # 여러 단계의 디렉터리 생성
ls test1                   # test1 내부 확인
```

<details>
<summary>예상 출력 결과</summary>

```text
test2
```

생성된 디렉터리 구조

```text
test1/
└── test2/
    └── test3/
```

</details>

<details>
<summary>💡 추가 개념</summary>

`-p` 옵션 : 상위 디렉터리가 존재하지 않아도 필요한 디렉터리를 함께 생성할 수 있다.

</details>

### 4-2. 파일 복사하기 (cp)

```bash
cp README.md test1/       # README.md 파일을 test1에 복사
cp *.md test1/            # md 확장자를 가진 파일을 모두 복사
cp -r source_dir test1/  # 디렉터리 내부까지 복사
```

<details>
<summary>💡 추가 개념</summary>

**와일드카드(`*`)** : 여러 파일 이름에 대응하는 기호이다.

**재귀 옵션(`-r`)** : 디렉터리와 그 내부의 파일 및 하위 디렉터리까지 처리하는 옵션이다.

</details>

### 4-3. 파일 이동 및 이름 변경하기 (mv)

```bash
mv file.txt test1/ # 파일을 test1 디렉터리로 이동
mv old.txt new.txt # 파일 이름 변경
```

### 4-4. 파일 삭제하기 (rm)

```bash
rm file.txt      # 파일 삭제
rm -r test_dir   # 디렉터리와 내부 내용 삭제
```

> [!CAUTION]
> 삭제한 파일은 복구하기 어려울 수 있으므로 실습용 파일인지, 대상 경로가 정확한지 확인한 뒤 실행한다.

### 4-5. 파일 내용 확인하기

```bash
cat result.txt       # 파일 내용 전체 출력
more result.txt      # 페이지 단위로 내용 확인
less result.txt      # 페이지 단위로 탐색 (q로 종료)
tail -n 3 result.txt # 마지막 세 줄 출력
```

<details>
<summary>💡 추가 개념</summary>

**링크(Link)** : 특정 파일이나 위치를 가리키는 연결이다. 수업에서는 바로가기와 C언어의 포인터에 비유하여 설명하였다.

</details>

## 5. VI와 Vim 편집기

터미널에서 파일을 생성하거나 수정할 때 사용하는 편집기이다. 입력 모드와 일반 모드를 구분하여 사용하는 것이 중요하다.

### 5-1. 파일 작성하기

```bash
vi result.txt # 파일 열기 (파일이 없으면 새로 작성 가능)
```

1. `i`를 눌러 입력 모드로 전환한다.
2. `Hello Linux`를 입력한다.
3. `Esc`를 눌러 일반 모드로 돌아간다.
4. `:wq`를 입력하여 저장 후 종료한다.

```bash
cat result.txt # 저장된 파일 내용 확인
```

<details>
<summary>예상 출력 결과</summary>

```text
Hello Linux
```

</details>

### 5-2. 편집기 단축키

| 명령 | 기능 |
|---|---|
| `i` | 현재 커서 위치에서 입력 |
| `a` | 커서 다음 위치에서 입력 |
| `Esc` | 일반 모드로 돌아가기 |
| `:w` | 저장 |
| `:q` | 종료 |
| `:wq` | 저장 후 종료 |
| `:q!` | 저장하지 않고 강제 종료 |
| `h`, `j`, `k`, `l` | 왼쪽, 아래, 위, 오른쪽 이동 |
| `yy` | 현재 줄 복사 |
| `p` | 붙여넣기 |
| `Ctrl+w` | 분할 창 조작에 사용하는 명령 |

<details>
<summary>💡 추가 개념</summary>

Vim의 비주얼 모드를 활용하면 수정하거나 복사할 영역을 선택할 수 있다. 분할 창을 활용하면 여러 파일을 비교하면서 작업할 수 있다.

</details>

## 6. 파일 압축 및 해제

- `tar` : 여러 파일과 디렉터리를 하나의 파일로 묶는다.
- `gzip` : 파일의 용량을 줄이는 압축 방식이다.

### 6-1. 파일 압축하기

```bash
tar -czvf test.tar.gz test1 # test1 디렉터리를 묶고 압축
```

### 6-2. 압축 해제하기

```bash
tar -xzvf test.tar.gz # 현재 디렉터리에 압축 해제
ls                   # 생성된 파일 및 디렉터리 확인
```

<details>
<summary>💡 추가 개념</summary>

| 옵션 | 기능 |
|---|---|
| `c` | 아카이브 생성 |
| `x` | 아카이브 해제 |
| `z` | gzip 압축 또는 해제 |
| `v` | 처리 과정 출력 |
| `f` | 아카이브 파일 이름 지정 |

`.tar.gz`와 `.tgz`는 gzip으로 압축한 tar 아카이브에 사용하는 확장자이다.

</details>

## 7. 명령어 연결과 리다이렉션

### 7-1. 여러 명령어 연결하기

```bash
ls; pwd           # 성공 여부와 관계없이 순서대로 실행
mkdir test && cd test # mkdir이 성공하면 cd 실행
cd test || pwd    # cd가 실패하면 pwd 실행
```

### 7-2. 파이프 활용하기

파이프(`|`)는 앞 명령어의 출력 결과를 다음 명령어의 입력으로 전달한다.

```bash
ls -al | grep readme # 목록 중 readme가 포함된 항목 검색
```

### 7-3. 명령어 결과를 파일에 저장하기

```bash
pwd > result1.txt    # 현재 경로를 파일에 저장 (덮어쓰기)
ls -al >> result1.txt # 파일 끝에 목록을 추가 (이어 쓰기)
cat result1.txt      # 저장된 결과 확인
```

| 기호 | 기능 |
|---|---|
| `>` | 새로 쓰거나 기존 내용을 덮어씀 |
| `>>` | 기존 내용을 유지하고 끝에 추가 |

<details>
<summary>💡 추가 개념</summary>

**표준 입력(Standard Input)** : 일반적으로 키보드를 통해 입력하는 데이터

**표준 출력(Standard Output)** : 일반적으로 터미널 화면에 표시되는 결과

C언어에서는 `stdio.h` 헤더 파일을 통해 표준 입출력에 필요한 선언을 사용할 수 있다. Linux에서는 리다이렉션을 이용해 화면에 표시될 결과를 파일에 기록할 수 있다.

</details>

## 8. 파일 권한과 프로세스 관리

### 8-1. 파일 권한 알아보기

| 구분 | 의미 |
|---|---|
| `u` (User) | 파일 소유자 |
| `g` (Group) | 소유자가 속한 그룹 |
| `o` (Other) | 기타 사용자 |

| 권한 | 의미 | 숫자 |
|---|---|---:|
| `r` | 읽기 | 4 |
| `w` | 쓰기 | 2 |
| `x` | 실행 | 1 |

### 8-2. chmod를 활용하여 권한 변경하기

```bash
chmod 760 result1.txt # 소유자 7, 그룹 6, 기타 사용자 0
ls -l result1.txt    # 변경된 권한 확인
```

<details>
<summary>예상 출력 결과</summary>

권한 표시 부분만 나타내면 다음과 같다.

```text
-rwxrw----
```

| 사용자 | 계산 | 권한 |
|---|---|---|
| User | 4 + 2 + 1 = 7 | rwx |
| Group | 4 + 2 = 6 | rw- |
| Other | 0 | --- |

</details>

```bash
chmod u-x result1.txt # 소유자의 실행 권한 제거
chmod o+r result1.txt # 기타 사용자의 읽기 권한 추가
```

공용 서버에서 사용하는 설계 파일은 여러 사람이 함께 이용하므로 권한 설정에 주의해야 한다.

### 8-3. 프로세스 확인 및 종료하기

```bash
ps          # 프로세스 목록 확인
kill PID    # 해당 프로세스에 종료 요청
kill -9 PID # 일반 종료가 되지 않을 때 강제 종료
```

`PID`는 실제 확인한 프로세스 번호로 바꾸어 사용한다. 본인의 프로세스인지 확인한 후 종료한다.

<details>
<summary>💡 추가 개념</summary>

**PID(Process ID)** : 실행 중인 프로세스를 구분하기 위한 번호이다.

</details>

## 9. 셸 스크립트와 자동화

### 셸(Shell)이란?

사용자가 입력한 명령을 운영체제에 전달하는 인터페이스이다. Bash, Csh 등 여러 종류가 있다.

### 9-1. 반복 작업을 스크립트로 실행하기

여러 명령어를 매번 입력하는 대신 파일에 저장하여 한 번에 실행할 수 있다.

`my_script` 파일 작성 예시 (Bash 환경)

```bash
#!/bin/bash
ls   # 파일 목록 확인
pwd  # 현재 작업 경로 확인
date # 현재 날짜와 시간 확인
```

```bash
chmod +x my_script # 실행 권한 추가
./my_script        # 현재 디렉터리의 스크립트 실행
```

<details>
<summary>💡 추가 개념</summary>

`source my_script` : 스크립트 내용을 현재 셸에서 실행한다. 셸에 따라 문법이 다를 수 있으므로 현재 사용하는 환경을 확인해야 한다.

</details>

### 9-2. 별칭(alias) 활용하기

자주 사용하는 명령어를 짧게 설정할 수 있다.

```bash
alias ll='ls -al' # Bash에서 ls -al을 ll로 설정
ll               # 설정한 별칭 실행
```

터미널을 종료하면 임시 별칭은 사라질 수 있다. 계속 사용하려면 셸 설정 파일에 등록한다.

## 10. Git과 GitHub

### 형상관리란?

프로젝트 파일의 변경 이력을 기록하고 관리하는 방법이다. 여러 사람이 작업할 때 누가 무엇을 수정했는지 확인할 수 있다.

- Git : 로컬 프로젝트의 변경 이력을 관리하는 도구
- GitHub : Git 저장소를 온라인에서 보관하고 공유하는 서비스

### Git의 기본 작업 흐름

```text
Working Directory → Staging Area → Local Repository → Remote Repository
                  add            commit             push
```

| 명령어 | 기능 |
|---|---|
| `git status` | 변경 및 스테이징 상태 확인 |
| `git add 파일명` | 지정한 파일의 변경 사항을 스테이징 |
| `git add .` | 현재 경로 아래 변경 사항을 스테이징 |
| `git commit -m "메시지"` | 변경 이력 기록 |
| `git push` | 원격 저장소에 커밋 반영 |
| `git pull` | 원격 저장소 변경 사항 가져오기 및 반영 |
| `git log` | 커밋 이력 확인 |
| `git restore` | 파일의 변경 사항을 되돌릴 때 사용 |

<details>
<summary>💡 추가 개념</summary>

**Working Directory** : 실제 파일을 수정하는 작업 공간

**Staging Area** : 다음 커밋에 포함할 변경 사항을 준비하는 공간

**Commit** : 변경 내용을 메시지와 함께 기록하는 것

`git add .`를 실행하기 전에는 불필요한 파일이 포함되지 않았는지 확인한다. `git restore`를 실행하기 전에도 변경 상태와 대상을 확인해야 한다.

</details>

## 11. SSH 인증 및 저장소 연결

### 11-1. SSH 키 생성하기

```bash
ssh-keygen -t rsa -b 4096 -C "GitHub 계정 이메일"
ls ~/.ssh              # 생성된 키 파일 확인
cat ~/.ssh/id_rsa.pub  # 공개키 내용 확인
```

GitHub의 Settings → SSH and GPG keys → New SSH key에서 공개키를 등록한다.

<details>
<summary>💡 추가 개념</summary>

**공개키(Public Key)** : GitHub 계정에 등록하는 키

**개인키(Private Key)** : 자신의 컴퓨터에 보관하는 키

개인키인 `id_rsa`는 다른 사람에게 공유하거나 GitHub에 업로드하지 않는다. Windows와 Linux 서버에서 각각 작업한다면 각 환경의 인증 설정을 확인한다.

</details>

### 11-2. 저장소 복제 및 작성자 설정하기

```bash
# 실제 저장소 SSH 주소로 바꾸어 실행
git clone <저장소의 SSH 주소>
```

```bash
git config --global user.name "이름"
git config --global user.email "이메일 주소"
```

## 12. Git을 활용한 협업

README.md를 수정한 뒤 GitHub에 반영하는 과정을 정리해 보겠다.

```bash
git pull                         # 작업 전 최신 변경 사항 반영
vi README.md                     # README 파일 수정
git status                      # 변경된 파일 확인
git add README.md               # 수정한 파일 스테이징
git commit -m "Update README"   # 변경 이력 기록
git push                        # GitHub에 반영
```

GitHub 저장소에서 수정한 README.md가 반영되었는지 확인한다.

<details>
<summary>💡 추가 개념</summary>

Windows에서 Git GUI 프로그램을 사용하더라도 Stage → Commit → Push라는 기본 원리는 터미널에서 사용하는 것과 같다.

공개 저장소에 자료를 올릴 때는 개인정보와 코드의 라이선스를 확인한다. README.md는 프로젝트 설명과 학습 내용을 정리하는 문서로 활용할 수 있다.

</details>

수업에서 강조한 협업 습관은 **퇴근 전 Push, 출근 후 Pull**이다. Windows와 Linux 서버에서 같은 저장소를 사용할 때 최신 변경 사항을 반영하고 작업 내용을 공유하는 것이 중요하다.

---

[← 0_DOCS](../0_DOCS/README.md) | [메인 페이지](../README.md) | [2_TCL →](../2_TCL/README.md)
