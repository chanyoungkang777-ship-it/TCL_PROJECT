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

---

## 1. TCL이란?

- TCL은 Tool Command Language의 약자이다.
- 여러 명령어를 스크립트로 작성하여 반복적인 작업을 자동화할 수 있다.
- 반도체 설계와 같은 엔지니어링 작업에서 활용된다.

### 컴파일 방식과 인터프리터 방식

| 구분 | 컴파일 방식 | 인터프리터 방식 |
|---|---|---|
| 실행 방식 | 실행 전에 코드를 번역 | 실행하면서 코드를 해석 |
| 특징 | 실행 성능이 중요한 작업에 적합 | 빠르게 명령을 시험하고 수정하기 편리 |
| 예시 | C | TCL |

### TCL 실행하기

```bash
tclsh # TCL 인터프리터 실행
```

명령어를 한 줄씩 입력하여 결과를 확인할 수 있다. 여러 명령을 반복해서 실행하려면 `.tcl` 파일에 저장한다.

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

## 3. 연산자와 수학 함수

### 3-1. 산술 연산자

| 연산자 | 기능 |
|---|---|
| `+` | 덧셈 |
| `-` | 뺄셈 |
| `*` | 곱셈 |
| `/` | 나눗셈 |
| `%` | 나머지 |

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

---

[← 1_LINUX](../1_LINUX/README.md) | [메인 페이지](../README.md) | [3_MAKEFILE →](../3_MAKEFILE/)
