# 💻 TCL 기초 및 실습 (2_TCL)

반도체 설계 과정에서 반복적인 작업을 자동화하기 위해 사용하는 TCL의 기본 문법과 연산자, 조건문, 반복문에 대해 배운 내용을 정리하였다.

[← 메인 페이지로 돌아가기](../README.md)

## 목차

1. [TCL이란?](#1-tcl이란)
2. [기본 문법과 변수](#2-기본-문법과-변수)
3. [연산자와 수학 함수](#3-연산자와-수학-함수)
4. [문자열 처리](#4-문자열-처리)
5. [조건문](#5-조건문)
6. [반복문](#6-반복문)
7. [리스트와 foreach](#7-리스트와-foreach)
8. [비트 연산과 진법](#8-비트-연산과-진법)
9. [부동소수점 표현](#9-부동소수점-표현)
10. [형식 지정 출력](#10-형식-지정-출력)
11. [반도체 설계에서 TCL 활용](#11-반도체-설계에서-tcl-활용)

---

## 1. TCL이란?

- TCL은 Tool Command Language의 약자이다.
- 여러 명령어를 스크립트로 작성하여 반복적인 작업을 자동화할 수 있다.
- 반도체 설계 도구를 제어하거나 반복 작업을 자동화하고, 로그에서 필요한 정보를 추출하는 데 활용된다.
- 문법을 무작정 외우기보다 직접 명령어를 입력하고 결과와 오류의 원인을 확인하며 학습한다.

### 컴파일 방식과 인터프리터 방식

| 구분 | 컴파일 방식 | 인터프리터 방식 |
|---|---|---|
| 실행 방식 | 실행 전에 코드를 번역 | 실행하면서 코드를 해석 |
| 특징 | 실행 성능이 중요한 작업에 적합 | 빠르게 명령을 시험하고 수정하기 편리 |
| 예시 | C | TCL |

### TCL 실행하기

```bash
ls                    # 파일 목록 확인
cd 프로젝트_디렉터리  # 실제 프로젝트 경로로 이동
tclsh                 # TCL 인터프리터 실행
```

셸에서 Tab 키로 경로를 자동 완성할 수 있고, `clear`로 화면을 정리할 수 있다.

대화형 모드에서는 명령어를 한 줄씩 입력하여 결과를 확인할 수 있다. 명령의 반환값도 자동으로 표시될 수 있다. 여러 명령을 반복해서 실행하려면 `.tcl` 파일에 저장한다.

```bash
tclsh example.tcl # 작성한 TCL 파일 실행
```

<details>
<summary>💡 추가 개념</summary>

Linux 셸 명령어와 TCL 명령어는 서로 다른 문법을 사용한다. 예를 들어 `ls -al`은 Linux 셸 명령어이며 TCL에서 외부 명령을 실행하려면 별도의 호출 방식이 필요하다.

Windows와 Linux의 줄바꿈 표현에도 차이가 있을 수 있으므로 스크립트 파일을 다른 환경에서 사용할 때 확인해야 한다.

</details>

## 2. 기본 문법과 변수

### 2-1. 문자열 출력하기 (puts)

`puts`는 문자열이나 변수의 값을 화면에 출력하는 명령어이다.

```tcl
# 화면에 Hello 출력
puts "Hello"
```

<details>
<summary>출력 결과</summary>

```text
Hello
```

</details>

### 2-2. 변수 설정하기 (set)

`set`을 사용하여 변수에 값을 저장하고 `$`를 붙여 저장된 값을 불러올 수 있다.

```tcl
set a 10 ;# 변수 a에 10 저장
puts $a  ;# 변수 a의 값 출력
```

<details>
<summary>출력 결과</summary>

```text
10
```

</details>

### 2-3. 변수를 활용하여 계산하기 (expr)

```tcl
set a 10
# 변수 a에 1을 더한 결과 출력
puts [expr {$a + 1}]
```

<details>
<summary>출력 결과</summary>

```text
11
```

</details>

<details>
<summary>💡 추가 개념</summary>

- `$a` : 변수 a에 저장된 값을 가져온다.
- `[ ]` : 내부 명령을 실행하고 그 결과를 바깥 명령에 전달한다.
- `{ }` : 여러 문자를 하나의 인수로 묶는다. `expr`에 전달할 수식을 묶는 데 사용한다.
- `#` : 명령 시작 위치에서 주석을 작성한다. 명령 뒤에 주석을 넣을 때는 `;#`을 사용한다.

</details>

### 2-4. 여러 변수 출력과 명령 치환

문자열 안에 여러 변수의 값을 넣거나 `[ ]`를 사용하여 명령의 실행 결과를 가져올 수 있다.

```tcl
set name "Kim"
set age 20
set height 168
puts $name
puts "age: $age, height: $height"
puts [set age] ;# set age의 반환값 출력
puts name      ;# 변수명이 그대로 출력됨
```

<details>
<summary>출력 결과</summary>

```text
Kim
age: 20, height: 168
20
name
```

</details>

### 2-5. 변수 증가 및 감소 (incr)

`incr`은 변수 값을 기본적으로 1 증가시키며, 증가량을 직접 지정할 수도 있다.

```tcl
set count 0
incr count    ;# 1 증가
incr count -1 ;# 1 감소
incr count 10 ;# 10 증가
puts $count
```

<details>
<summary>출력 결과</summary>

```text
10
```

</details>

<details>
<summary>💡 추가 개념</summary>

오프셋(offset)? : 기준값에서 이동하는 양을 의미한다.

</details>

### 2-6. 두 변수의 값 교환하기

한쪽 값을 임시 변수에 저장하여 두 변수의 값을 교환한다.

```tcl
set A 10
set B 20
set temp $A ;# A의 기존 값 저장
set A $B
set B $temp
puts "A=$A, B=$B"
```

<details>
<summary>출력 결과</summary>

```text
A=20, B=10
```

</details>

### 2-7. 변수 존재 확인 및 삭제 (info exists, unset)

변수가 존재하면 1, 존재하지 않으면 0을 반환한다. `unset`은 변수를 삭제한다.

```tcl
set name "Kim"
puts [info exists name]
puts [info exists phone]

if {![info exists phone]} {
    set phone "알려져 있지 않습니다"
}
puts $phone

set count 0
unset count ;# 변수 삭제
puts [info exists count]
```

<details>
<summary>출력 결과</summary>

```text
1
0
알려져 있지 않습니다
0
```

</details>

<details>
<summary>💡 추가 개념</summary>

정의되지 않은 변수를 읽으면 오류가 발생할 수 있으므로 존재 여부를 먼저 확인하면 좋다. 사용이 끝난 변수를 정리하면 다른 스크립트에 값이 남는 문제도 줄일 수 있다.

</details>

### 2-8. 환경 변수 확인하기

`env` 배열을 사용하여 운영체제의 환경 변수를 확인할 수 있다.

```tcl
puts $env(HOME) ;# 홈 디렉터리
if {[info exists env(SHELL)]} {
    puts $env(SHELL) ;# 셸 정보
}
```

<details>
<summary>예상 출력 결과 (환경에 따라 다름)</summary>

```text
/home/user
/bin/bash
```

</details>

## 3. 연산자와 수학 함수

### 3-1. 산술 연산자

| 연산자 | 기능 |
|---|---|
| `+` | 덧셈 |
| `-` | 뺄셈 |
| `*` | 곱셈 |
| `/` | 나눗셈 |
| `%` | 나머지 |
| `**` | 거듭제곱 |

```tcl
set a 10
set b 3
puts [expr {$a + $b}] ;# 덧셈
puts [expr {$a - $b}] ;# 뺄셈
puts [expr {$a * $b}] ;# 곱셈
puts [expr {$a / $b}] ;# 정수 나눗셈
puts [expr {$a % $b}] ;# 나머지
```

<details>
<summary>출력 결과</summary>

```text
13
7
30
3
1
```

</details>

### 3-2. 수학 함수 사용하기

```tcl
puts [expr {sqrt(16)}] ;# 제곱근
puts [expr {abs(-3)}]  ;# 절댓값
```

<details>
<summary>출력 결과</summary>

```text
4.0
3
```

</details>

### 3-3. 정수 나눗셈과 실수 나눗셈

정수끼리 나누면 정수 결과가 나오므로 소수 부분까지 구하려면 실수로 변환한다.

```tcl
set A 7
set B 2
puts [expr {$A / $B}]         ;# 정수 나눗셈
puts [expr {double($A) / $B}] ;# 실수 나눗셈
```

<details>
<summary>출력 결과</summary>

```text
3
3.5
```

</details>

<details>
<summary>💡 추가 개념</summary>

타입 캐스팅(type casting)? : 자료형을 명시적으로 변환하는 것을 의미한다.

</details>

### 3-4. 나머지와 거듭제곱

`%`는 나머지를 구하고 `**`는 거듭제곱을 계산한다.

```tcl
puts [expr {7 % 2}]  ;# 나머지
puts [expr {2 ** 3}] ;# 2의 3제곱
```

<details>
<summary>출력 결과</summary>

```text
1
8
```

</details>

### 3-5. 연산 결과를 변수에 저장하기

명령 치환을 활용하여 계산 결과를 변수에 저장할 수 있다.

```tcl
set n 10
set double [expr {$n * 3}]
puts $double
```

<details>
<summary>출력 결과</summary>

```text
30
```

</details>

### 3-6. 비교 연산자와 논리 연산자

비교식은 참이면 1, 거짓이면 0을 반환한다.

| 연산자 | 의미 |
|---|---|
| `>`, `<` | 크다, 작다 |
| `>=`, `<=` | 크거나 같다, 작거나 같다 |
| `==`, `!=` | 같다, 다르다 |
| `&&` | AND: 두 조건 모두 참 |
| `\|\|` | OR: 하나 이상 참 |
| `!` | NOT: 참과 거짓을 반대로 바꿈 |

```tcl
set a 7
set b 2
puts [expr {$a > $b && $b < 3}] ;# 두 조건 모두 참
puts [expr {$a < $b && $b < 3}]
puts [expr {!($a > $b)}]
puts [expr {$a < $b || $b < 3}]
```

<details>
<summary>출력 결과</summary>

```text
1
0
0
1
```

</details>

### 3-7. 추가 수학 함수 (round, int, max, pow)

| 함수 | 기능 |
|---|---|
| `round(x)` | 반올림 |
| `int(x)` | 정수로 변환 |
| `max(a,b,...)` | 최댓값 |
| `pow(x,y)` | 거듭제곱 |

```tcl
puts [expr {round(2.6)}]
puts [expr {int(9.9)}]
puts [expr {max(2, 4, 3)}]
puts [expr {pow(2, 10)}]
```

<details>
<summary>출력 결과</summary>

```text
3
9
4
1024.0
```

</details>

### 3-8. 삼항 연산자 (?:)

`조건 ? 참일 때 값 : 거짓일 때 값` 형태로 조건에 따라 값을 선택한다.

```tcl
set score 85
set result [expr {$score >= 60 ? "PASS" : "FAIL"}]
puts $result

set n 13
set parity [expr {$n % 2 == 0 ? "EVEN" : "ODD"}]
puts $parity
```

<details>
<summary>출력 결과</summary>

```text
PASS
ODD
```

</details>

## 4. 문자열 처리

### 4-1. 문자열 비교하기

문자열을 비교할 때 `eq`와 `ne`를 사용한다.

| 연산자 | 의미 |
|---|---|
| `eq` | 문자열이 같음 |
| `ne` | 문자열이 다름 |

```tcl
set a "apple"
set b "apple"

if {$a eq $b} {
    puts "같은 문자열"
}
if {$a ne $b} {
    puts "다른 문자열"
}
```

<details>
<summary>출력 결과</summary>

```text
같은 문자열
```

</details>

```tcl
puts [expr {"ABC" eq "ABC"}] ;# 문자열이 같음
puts [expr {"ABC" ne "ABD"}] ;# 문자열이 다름
```

<details>
<summary>출력 결과</summary>

```text
1
1
```

</details>

### 4-2. 특수 문자 출력하기

```tcl
# 역슬래시를 이용하여 따옴표 출력
puts "따옴표: \""
```

<details>
<summary>출력 결과</summary>

```text
따옴표: "
```

</details>

### 4-3. 파일 이름의 패턴 검색하기 (string match)

```tcl
set filename "test.jpg"
# 파일 이름이 .jpg로 끝나는지 확인
if {[string match "*.jpg" $filename]} {
    puts "JPG 파일"
}
```

<details>
<summary>출력 결과</summary>

```text
JPG 파일
```

</details>

<details>
<summary>💡 추가 개념</summary>

와일드카드 `*`는 길이에 관계없이 임의의 문자열과 대응한다. `*.jpg`를 사용하면 이름을 하나씩 비교하지 않고 JPG 확장자를 가진 파일을 확인할 수 있다.

</details>

### 4-4. 문자열 연결하기 (append, ${변수명})

변수명과 뒤따르는 문자를 구분하려면 `${변수명}`을 사용한다. `append`로 기존 문자열에 내용을 덧붙일 수도 있다.

```tcl
set fruit "banana"
puts "I like ${fruit}s"

set msg "Hello"
append msg " " "World" ;# 공백과 문자열 추가
puts $msg
```

<details>
<summary>출력 결과</summary>

```text
I like bananas
Hello World
```

</details>

### 4-5. 문자열 길이와 부분 추출, 대소문자 변환

문자열의 길이를 구하거나 필요한 부분만 추출할 수 있다.

```tcl
set text "Hello World"
puts [string length $text] ;# 문자열 길이
puts [string range $text 0 4] ;# 0~4번 문자 추출
puts [string toupper [string range $text 0 4]]
puts [string tolower "HELLO"]
```

<details>
<summary>출력 결과</summary>

```text
11
Hello
HELLO
hello
```

</details>

<details>
<summary>💡 추가 개념</summary>

문자열 파싱(parsing)? : 문자열을 분석하여 필요한 정보를 추출하는 작업이다. 인덱스는 0부터 시작하며, 설계 도구의 로그 분석에도 활용할 수 있다.

</details>

### 4-6. 문자열 반복과 여러 줄 입력

`string repeat`은 문자열을 지정한 횟수만큼 반복한다. 줄 끝의 역슬래시를 이용하면 긴 명령을 여러 줄에 작성할 수 있다.

```tcl
puts [string repeat "Hello World " 5]
puts [string repeat \
    "Hello " 5]
```

<details>
<summary>출력 결과</summary>

```text
Hello World Hello World Hello World Hello World Hello World 
Hello Hello Hello Hello Hello 
```

</details>

### 4-7. 이스케이프 시퀀스

역슬래시를 이용하여 탭, 줄바꿈 또는 특별한 의미를 가진 문자를 표현할 수 있다.

```tcl
puts "Hello\tWorld"
puts "Hello\nWorld"
puts "\$name"
puts "\[expr {1 + 1}\]"
puts "따옴표: \"문자\""
```

<details>
<summary>출력 결과</summary>

```text
Hello	World
Hello
World
$name
[expr {1 + 1}]
따옴표: "문자"
```

</details>

<details>
<summary>💡 추가 개념</summary>

`\t`는 탭, `\n`은 줄바꿈을 의미한다. `$`, `[ ]`, 따옴표를 문자 그대로 출력할 때도 역슬래시를 사용한다.

</details>

### 4-8. 문자열을 코드로 실행하기 (eval)

중괄호로 묶은 코드를 문자열로 저장한 뒤 `eval`을 사용하면 Tcl 명령으로 실행할 수 있다.

```tcl
set name "Tcl"
set code {puts $name}
puts $code ;# 저장된 문자열 출력
eval $code ;# 문자열을 Tcl 코드로 실행
```

<details>
<summary>출력 결과</summary>

```text
puts $name
Tcl
```

</details>

## 5. 조건문

### 5-1. if와 else

조건이 참이면 `if` 내부의 코드를 실행하고 거짓이면 `else` 내부의 코드를 실행한다.

```tcl
set score 75
if {$score > 60} {
    puts "통과"
} else {
    puts "재시험"
}
```

<details>
<summary>출력 결과</summary>

```text
통과
```

</details>

### 5-2. switch

여러 경우 중 하나를 선택할 때 사용한다.

```tcl
set fruit "banana"
switch -- $fruit {
    apple   { puts "사과" }
    banana  { puts "바나나" }
    default { puts "기타 과일" }
}
```

<details>
<summary>출력 결과</summary>

```text
바나나
```

</details>

<details>
<summary>💡 추가 개념</summary>

수업에서는 조건 선택을 하드웨어로 구현할 때 비교 회로를 줄이는 것이 효율적일 수 있다는 점을 배웠다. 다만 실제 회로 구조는 HDL의 표현과 합성 결과에 따라 달라지며, TCL의 `switch` 자체가 회로로 합성되는 것은 아니다.

</details>

### 5-3. 여러 조건 검사하기 (elseif)

위에서부터 조건을 검사하고 처음으로 참인 분기를 실행한다.

```tcl
set score 82
if {$score >= 90} {
    puts "A"
} elseif {$score >= 80} {
    puts "B"
} else {
    puts "C 이하"
}
```

<details>
<summary>출력 결과</summary>

```text
B
```

</details>

### 5-4. 논리 연산자를 이용한 조건문

AND와 OR를 사용하여 여러 조건을 결합할 수 있다.

```tcl
set age 20
set hasTicket 1
if {$age >= 19 && $hasTicket} {
    puts "입장 가능"
}
set day "SAT"
if {$day eq "SAT" || $day eq "SUN"} {
    puts "주말"
}
```

<details>
<summary>출력 결과</summary>

```text
입장 가능
주말
```

</details>

### 5-5. switch에서 여러 값에 같은 처리 적용하기

`-`를 사용하면 다음 패턴의 실행 구문을 함께 사용할 수 있다.

```tcl
set month 2
switch -- $month {
    12 -
    1 -
    2 {set season "winter"}
    3 -
    4 -
    5 {set season "spring"}
    6 -
    7 -
    8 {set season "summer"}
    default {set season "fall"}
}
puts $season
```

<details>
<summary>출력 결과</summary>

```text
winter
```

</details>

### 5-6. 파일 확장자 분류하기 (switch -glob)

`-glob` 옵션을 사용하면 와일드카드 패턴을 비교할 수 있다.

```tcl
set file "photo.jpg"
switch -glob -- $file {
    "*.jpg" -
    "*.png" {set kind "이미지"}
    "*.mp3" {set kind "음악"}
    "*.mp4" {set kind "비디오"}
    "*.txt" {set kind "텍스트"}
    default {set kind "기타"}
}
puts [format "%-10s %s" $kind $file]
```

<details>
<summary>출력 결과</summary>

```text
이미지        photo.jpg
```

</details>

## 6. 반복문

### 6-1. for 반복문

초깃값, 반복 조건, 증감식을 설정하여 조건이 참인 동안 코드를 반복한다.

```tcl
# i가 1부터 10까지 증가하며 출력
for {set i 1} {$i <= 10} {incr i} {
    puts $i
}
```

<details>
<summary>출력 결과</summary>

```text
1
2
3
4
5
6
7
8
9
10
```

</details>

### 6-2. 짝수와 홀수 구분하기

```tcl
for {set i 1} {$i <= 10} {incr i} {
    # 2로 나눈 나머지가 0이면 짝수
    if {$i % 2 == 0} {
        puts "$i 는 짝수"
    } else {
        puts "$i 는 홀수"
    }
}
```

<details>
<summary>출력 결과</summary>

```text
1 는 홀수
2 는 짝수
3 는 홀수
4 는 짝수
5 는 홀수
6 는 짝수
7 는 홀수
8 는 짝수
9 는 홀수
10 는 짝수
```

</details>

### 6-3. 중첩 반복문을 활용하여 구구단 출력하기

```tcl
# 2단부터 3단까지 반복
for {set dan 2} {$dan <= 3} {incr dan} {
    # 각 단에서 1부터 5까지 곱하기
    for {set n 1} {$n <= 5} {incr n} {
        puts "$dan * $n = [expr {$dan * $n}]"
    }
}
```

<details>
<summary>출력 결과</summary>

```text
2 * 1 = 2
2 * 2 = 4
2 * 3 = 6
2 * 4 = 8
2 * 5 = 10
3 * 1 = 3
3 * 2 = 6
3 * 3 = 9
3 * 4 = 12
3 * 5 = 15
```

</details>

### 6-4. while 반복문

조건이 참인 동안 반복하며, 조건이 거짓이 되면 종료한다.

```tcl
set i 1
while {$i <= 3} {
    puts $i
    incr i ;# 1 증가
}
```

<details>
<summary>출력 결과</summary>

```text
1
2
3
```

</details>

### 6-5. 줄바꿈 없이 출력하기 (puts -nonewline)

`puts`는 기본적으로 줄바꿈을 하지만 `-nonewline`을 사용하면 줄바꿈 없이 출력한다.

```tcl
for {set i 0} {$i < 5} {incr i} {
    puts -nonewline "$i "
}
puts ""
```

<details>
<summary>출력 결과</summary>

```text
0 1 2 3 4 
```

</details>

### 6-6. 1부터 10까지의 합 구하기

반복할 때마다 현재 값을 sum에 더한다.

```tcl
set sum 0
for {set i 1} {$i <= 10} {incr i} {
    set sum [expr {$sum + $i}]
}
puts $sum
```

<details>
<summary>출력 결과</summary>

```text
55
```

</details>

### 6-7. 감소하는 반복문

증가량을 음수로 설정하여 값을 감소시킬 수 있다.

```tcl
for {set i 10} {$i > 0} {incr i -2} {
    puts $i
}
```

<details>
<summary>출력 결과</summary>

```text
10
8
6
4
2
```

</details>

### 6-8. 문자열 반복을 이용하여 별 출력하기

반복할 때마다 별의 개수를 하나씩 늘려 출력한다.

```tcl
for {set i 1} {$i <= 4} {incr i} {
    puts [string repeat "*" $i]
}
```

<details>
<summary>출력 결과</summary>

```text
*
**
***
****
```

</details>

### 6-9. format을 활용한 구구단 출력하기

중첩 반복문과 format을 함께 사용하여 출력 위치를 정리한다.

```tcl
for {set d 2} {$d <= 3} {incr d} {
    for {set k 1} {$k <= 9} {incr k} {
        puts [format "%d x %d = %-3d" $d $k [expr {$d * $k}]]
    }
    puts ""
}
```

<details>
<summary>출력 결과</summary>

```text
2 x 1 = 2  
2 x 2 = 4  
2 x 3 = 6  
2 x 4 = 8  
2 x 5 = 10 
2 x 6 = 12 
2 x 7 = 14 
2 x 8 = 16 
2 x 9 = 18 

3 x 1 = 3  
3 x 2 = 6  
3 x 3 = 9  
3 x 4 = 12 
3 x 5 = 15 
3 x 6 = 18 
3 x 7 = 21 
3 x 8 = 24 
3 x 9 = 27 
```

</details>

## 7. 리스트와 foreach

### 7-1. 리스트의 항목을 하나씩 출력하기

```tcl
foreach fruit {apple banana grape} {
    puts $fruit ;# 리스트에서 항목을 하나씩 가져와 출력
}
```

<details>
<summary>출력 결과</summary>

```text
apple
banana
grape
```

</details>

### 7-2. break와 continue

| 명령어 | 기능 |
|---|---|
| `break` | 반복문을 즉시 종료 |
| `continue` | 현재 회차의 나머지 코드를 건너뛰고 다음 회차로 이동 |

```tcl
foreach value {5 8 3 -1 7 2} {
    # 음수를 만나면 반복 종료
    if {$value < 0} {
        break
    }
    puts $value
}
```

<details>
<summary>출력 결과</summary>

```text
5
8
3
```

</details>

```tcl
foreach value {5 8 3 -1 7 2} {
    # 음수는 건너뛰고 다음 항목 처리
    if {$value < 0} {
        continue
    }
    puts $value
}
```

<details>
<summary>출력 결과</summary>

```text
5
8
3
7
2
```

</details>

### 7-3. 여러 리스트를 함께 사용하기

```tcl
foreach fruit {apple banana grape} count {1 2 3} {
    puts "$fruit : $count"
}
```

<details>
<summary>출력 결과</summary>

```text
apple : 1
banana : 2
grape : 3
```

</details>

### 7-4. 한 리스트에서 여러 항목씩 가져오기

반복 변수를 두 개 지정하면 리스트에서 두 항목씩 가져올 수 있다.

```tcl
foreach {name score} {Alex 91 Lee 75 Park 88} {
    puts "$name: $score"
}
```

<details>
<summary>출력 결과</summary>

```text
Alex: 91
Lee: 75
Park: 88
```

</details>

### 7-5. continue를 활용하여 짝수만 출력하기

홀수일 때 continue를 실행하여 출력을 건너뛴다.

```tcl
for {set i 1} {$i <= 10} {incr i} {
    if {$i % 2 == 1} {
        continue
    }
    puts $i
}
```

<details>
<summary>출력 결과</summary>

```text
2
4
6
8
10
```

</details>

## 8. 비트 연산과 진법

### 8-1. 비트 이동 (Shift)

양의 정수를 왼쪽으로 한 자리 이동하면 2를 곱하는 효과가 있고, 오른쪽으로 한 자리 이동하면 2로 나눈 정수 몫과 같은 효과가 있다.

```tcl
set value 5
puts [expr {$value << 1}] ;# 왼쪽으로 1비트 이동
puts [expr {$value >> 1}] ;# 오른쪽으로 1비트 이동
```

<details>
<summary>출력 결과</summary>

```text
10
2
```

| 연산 | 2진수 | 10진수 |
|---|---|---:|
| 연산 전 | 0101 | 5 |
| 왼쪽 이동 | 1010 | 10 |
| 오른쪽 이동 | 0010 | 2 |

</details>

### 8-2. 비트 AND 연산

두 값의 같은 위치에 있는 비트가 모두 1일 때 결과가 1이 된다.

```tcl
set a 6
set b 3
puts [expr {$a & $b}]
```

<details>
<summary>출력 결과</summary>

```text
2
```

```text
  0110  (6)
& 0011  (3)
------
  0010  (2)
```

</details>

### 8-3. 16진수 알아보기

16진수 한 자리는 2진수 4비트에 해당한다.

```tcl
puts [expr {0x1F}] ;# 16진수를 10진수로 계산
```

<details>
<summary>출력 결과</summary>

```text
31
```

</details>

<details>
<summary>💡 추가 개념</summary>

비트 이동은 하드웨어에서 특정 곱셈과 나눗셈을 단순하게 구현하는 데 활용될 수 있다. 실제 연산 결과는 자료형과 부호 처리 방식에 따라 달라질 수 있으므로 주의해야 한다.

</details>

### 8-4. 2진수 표기와 비트 마스크

`0b`는 2진수, `0x`는 16진수를 나타낸다.

```tcl
puts [expr {0b1111}] ;# 2진수 1111
puts [expr {1 << 4}] ;# 왼쪽으로 4비트 이동
puts [expr {0b1111 & 0b1010}] ;# 비트 마스크 적용
```

<details>
<summary>출력 결과</summary>

```text
15
16
10
```

</details>

<details>
<summary>💡 추가 개념</summary>

비트 마스크? : 특정 비트를 확인하거나 지우기 위해 사용하는 값이다. AND 연산에서 마스크의 비트가 0이면 결과의 해당 비트도 0이 된다.

</details>

## 9. 부동소수점 표현

컴퓨터는 실수를 유한한 비트로 표현하기 때문에 일부 소수를 정확하게 저장하지 못한다.

| 구성 | 의미 |
|---|---|
| 부호 | 양수와 음수 구분 |
| 지수부 | 수의 크기 표현 |
| 가수부 | 수의 유효 숫자 표현 |

<details>
<summary>💡 추가 개념</summary>

`float`와 `double`은 실수를 표현하는 정밀도가 다르다. 일반적으로 가수의 유효 비트가 많을수록 더 정밀하게 표현할 수 있다. 따라서 컴퓨터의 실수 연산 결과가 수학적으로 정확한 값과 완전히 일치하지 않을 수 있다.

</details>

## 10. 형식 지정 출력

`format`은 값을 지정한 형식의 문자열로 만들어 출력 위치나 폭을 조정할 때 활용한다.

```tcl
set filename "test.jpg"
# 첫 번째 문자열을 10칸 폭으로 왼쪽 정렬
puts [format "%-10s %s" "File" $filename]
```

<details>
<summary>출력 결과</summary>

```text
File       test.jpg
```

</details>

<details>
<summary>💡 추가 개념</summary>

- `%s` : 문자열을 지정한 위치에 넣는다.
- `%-10s` : 문자열을 최소 10칸의 폭으로 왼쪽 정렬한다.
- 형식 문자열에 있는 자리 표시자와 실제 인수의 순서 및 개수를 맞춰야 한다.

</details>

### 10-1. 실수 출력 자릿수 지정하기

| 형식 | 의미 |
|---|---|
| `%f` | 실수 출력 |
| `%.1f` | 소수점 아래 한 자리 |
| `%.2f` | 소수점 아래 두 자리 |
| `%d` | 정수 출력 |

```tcl
set r 3.0
set pi 3.14159
set area [expr {$pi * $r * $r}]
puts [format "반지름: %.1f, 넓이: %.2f" $r $area]
```

<details>
<summary>출력 결과</summary>

```text
반지름: 3.0, 넓이: 28.27
```

</details>

### 10-2. 섭씨를 화씨로 변환하기

계산 결과와 단위를 함께 출력해 보자.

```tcl
set c 25
set f [expr {$c * 9.0 / 5 + 32}]
puts [format "%.1f F" $f]
```

<details>
<summary>출력 결과</summary>

```text
77.0 F
```

</details>

<details>
<summary>💡 추가 개념</summary>

format은 출력 문자열의 형식을 지정하는 명령어이며, 원래 변수에 저장된 실수의 값을 변경하지 않는다.

</details>

## 11. 반도체 설계에서 TCL 활용

- 반복적인 설계 작업을 스크립트로 자동화할 수 있다.
- 설계 도구의 명령어를 이용하여 작업을 제어할 수 있다.
- 문자열 처리 기능을 활용하여 로그에서 필요한 정보를 추출할 수 있다.

예제를 직접 실행하고 결과를 확인하며, 오류가 발생하면 원인을 찾아 수정하는 과정이 중요하다.

---

[← 1_LINUX](../1_LINUX/README.md) | [메인 페이지](../README.md) | [3_MAKEFILE →](../3_MAKEFILE/)
