# 인공지능 제어 프로그래밍
# DAY01

24.09.06


print("Hello world") -> argument

자바에는 함수가 없다. 클래스에 종속되지 않기때문에 메소드가 존재한다.

요즘언어는 함수지향언어가 전망이 좋다.

처음 파이썬을 배울때는 a:int = 1 , a:float = 1.0 이런식으로 적는게 좋다.(동적 dynamic programming)

파이썬은 줄을 잘 맞춰야한다.(현대언어의 특징은 세미콜론을 잘 안붙인다.)

value_of_a : int = 1; (스네이크 케이스) 자주쓰고, 선호한다 (소문자_언더바)

파이썬의 주석처리는 #(샵)이다. # 기호를 주석으로 처리하고자 하는 부분 앞에 붙임
여러줄 주석을 하려면 ''' or """ 을해야한다

= -> assigment operator(연산자)

변수란?
변수(Variable)는 값을 저장하는 박스
• 변수를 만든다는 것은 숫자나 문자열과 같은 데이터를 저장할
수 있는 공간을 마련하는 것
• 수학의 방정식에서의 x + y = 3 에서 x와 y는 어떤 변하는 값을
가지게 되는 변수
• 컴퓨터에서 변수도 수학 변수의 개념과 유사

animal: str = '사자'
number1: float = 10.7
number2: float = 5.7
등을 pascalnotation 이라고 한다.

숫자연산자
• 사칙 연산자 : 더하기(+), 빼기(-), 곱하기(*), 나누기(/)
• 나머지 연산자(%) : 어떤 수로 나눈 나머지를 계산
• 소수점 절삭 연산자(//) : 소수점 이하를 절삭
• 제곱 연산자(**) : 어떤 수의 제곱

숫자 연산자 정리
+ 더하기
- 빼기
* 곱하기
/ 나누기
% 나머지 연산
// 나눈 후 소수점 이하 절삭
** 제곱 구하기

문자열
• 문자열(String) : 하나 또는 여러 개의 문자로 구성된 데이터형
• 문자들의 앞과 뒤에 쌍 따옴표(") 또는 단 따옴표(')를 붙임
• "안녕하세요."와
'안녕하세요.'는 동일

데이터 형 변환에 사용되는 함수
· int()
함수 int()는 실수Floating point나 문자열String을 정수형 숫자로 변환
· float()
함수 float()는 정수나 문자열을 실수로 변환
· str()
함수 str()은 정수형이나 실수형 숫자를 문자열로 변환

화면에 출력하기 : print()
• 컴퓨터 화면에 결과를 출력할 때 print() 함수 사용
• print() 함수를 사용법 4가지
1. print() 함수의 기본 사용
2. 파라미터 sep을 사용
3. 문자열 연결 연산자 +를 사용
4. 문자열 포맷 코드 %를 사용

print() 함수의 기본 사용법
• print() 함수의 각 항목을 콤마(,)로 구분
print(…, 변수, …., 수식, …., 값, …. )

sep을 이용한 출력
• 키워드 sep은 'seperator'의 약어로서 항목 사이에 삽입할 문자열을 지정하는 데 사용

NULL이란?
• 컴퓨터에 NULL은 값이 없는 것을 의미
• "" 또는 ''와 같이 표기
• 0은 정수의 0 값을 의미
• 공백 ＇ ＇은 따옴표(＇) 사이에 하나의 공백 문자가 들어가 있음

주석문
• 프로그램을 짤 때 프로그램의 작성자, 작성한 날짜, 프로그램의 기능, 코드에
대한 주석, 즉 설명 글을 다는 데 사용되는 문장
• 파이썬 주석문의 두 가지 방식
'#' 한 줄의 주석 처리
""" 또는 ''' 여러 줄의 주석 처리

조건문이란?
• 조건문 : 해당 조건에 따라 다른 코드를 실행
• ‘만약 ~하면 ~ 하다’와 같은 상황에서 사용
• 사용 예
1) 만약 점수가 80점 이상이면 합격이고 80점 미만이면 불합격이다
2) 만약 나이가 65세 이상일 경우에는 입장료가 무료이다
3) 주민번호 앞자리가 1이면 남성이다
4) 비밀번호가 맞으면 로그인된다

If문
• 어떤 수가 양수인지 아닌지를 판단하여 결과를 출력
if x > 0 :
print(‘양수이다!’)
else :
print(‘음수 또는 0이다!’)


## DAY01 예제

[Hello world](https://github.com/Leesanghun99/24_HRD_JAVA/blob/dd47b4d1f60a7c0d67ee9f07b58f14c849ee1bc7/Helloworld.py)

[Ex001](https://github.com/Leesanghun99/24_HRD_JAVA/blob/dd47b4d1f60a7c0d67ee9f07b58f14c849ee1bc7/Ex001.py)

[Ex002](https://github.com/Leesanghun99/24_HRD_JAVA/blob/dd47b4d1f60a7c0d67ee9f07b58f14c849ee1bc7/Ex002.py)

[Ex003](https://github.com/Leesanghun99/24_HRD_JAVA/blob/dd47b4d1f60a7c0d67ee9f07b58f14c849ee1bc7/Ex003.py)

[Ex005](https://github.com/Leesanghun99/24_HRD_JAVA/blob/dd47b4d1f60a7c0d67ee9f07b58f14c849ee1bc7/Ex005.py)



# DAY02

24.09.05

if~ 구문
if 조건식 :
<문장1, 2, …>
• 조건식이 참이면 <문장 1, 2, ….>를 수행
• 조건식이 거짓이면 <문장1, 2, …>를 수행하지 않음

어떤 수가 양수인지 판별
• IDLE 파이썬 쉘에서 상단 메뉴에 있는 File > New File를 클릭하고 다음의 내
용을 작성
• 저장할 파일명 : positive.py
• 프로그램 실행 : 단축키 F5


If문의 세 가지 유형
if문의 유형 사용 형태
⑴ if ~ 구문 만약 이 조건을 만족하면 ~ 해라!
⑵ if ~ else ~ 구문
만약 이 조건을 만족하면 ~ 하고, 그렇지 않으면
~ 해라!
⑶ if ~ elif ~ else ~ 구문
만약 조건1을 만족하면 ~ 하고, 조건2를 만족하면
~하고, …., 그렇지 않으면 ~ 해라!



비교 연산자
a < b a는 b보다 작다
a > b a는 b보다 크다
a == b a는 b는 같다
a != b a는 b는 같지 않다
a <= b a는 b보다 작거나 같다
a >= b a는 b보다 크거나 같다


논리 연산자
조건1 and 조건2 조건1과 조건2가 둘 다 참이어야 전체 결과가 참
조건1 or 조건2 조건1과 조건2 중 하나만 참이어도 전체 결과가 참
not 조건
조건이 참이면 그 결과는 거짓, 조건이 거짓이면 그 결과는 참


## DAY02 예제

[Ex006](https://github.com/Leesanghun99/24_HRD_JAVA/blob/7e1e608d01296a622724c1f365818c6fe656e75e/Ex006.py)

[Ex007](https://github.com/Leesanghun99/24_HRD_JAVA/blob/7e1e608d01296a622724c1f365818c6fe656e75e/Ex007.py)

[Ex008](https://github.com/Leesanghun99/24_HRD_JAVA/blob/7e1e608d01296a622724c1f365818c6fe656e75e/Ex008.py)

[Ex009](https://github.com/Leesanghun99/24_HRD_JAVA/blob/7e1e608d01296a622724c1f365818c6fe656e75e/Ex009.py)


# DAY03

24.09.06

리스트 : 여러 개의 데이터 값을 하나의 변수에 담을
수 있는 데이터 구조
score = [90, 89, 77, 95, 67]
fruit = ['apple', 'banana', 'orange']

리스트 생성과 요소 읽기
ː ː 실행 결과
red
white
['green', 'blue', 'black']
color = ['red', 'green', 'blue', 'black', 'white']
print(color[0])
print(color[4])
print(color[1:4])

튜플이란
• 튜플 : 리스트의 형태와 사용법이 거의 유사
• 튜플이 리스트와 다른 점
1. 튜플에서는 리스트의 대괄호([ ]) 대신에 소괄호(( ))를 사용
2. 튜플에서는 리스트와는 달리 요소들의 수정과 추가가 불가


딕셔너리란?
• 딕셔너리 : 인덱스를 의미하는 '키'와 자료의 내용인 '
값'을 이용하여 자료를 관리
score = {'kor':90, 'eng':89, 'math':95}
member = {'name':'홍길동', 'age':18, 'phone':'01037873146'}

딕셔너리 기본 구조
ː ː 실행 결과
{'name': '황예린', 'age': 22, 'email': 'yerin@codingschool.info'}
황예린
22
길이 : 3
members = {'name': '황예린', 'age': 22, 'email': 'yerin@codingschool.info'}
print(members)
print(members['name'])
print(members['age'])
print('길이 : %d' % len(members))

함수란?
• 함수 : 수학 '함수'의 개념과 영어 단어 function이
가지는 '기능‘의 의미를 포함
함수 예 : print(), input(), range(), list(), append(), remove() 등



## DAY03 예제

[Ex010](https://github.com/Leesanghun99/24_HRD_JAVA/blob/df210a96402f67aa1919c9a3e18990a66fe16859/Ex010.py)

[Ex011](https://github.com/Leesanghun99/24_HRD_JAVA/blob/df210a96402f67aa1919c9a3e18990a66fe16859/Ex011.py)

[Ex012](https://github.com/Leesanghun99/24_HRD_JAVA/blob/df210a96402f67aa1919c9a3e18990a66fe16859/Ex012.py)

[Ex013](https://github.com/Leesanghun99/24_HRD_JAVA/blob/df210a96402f67aa1919c9a3e18990a66fe16859/Ex013.py)

[Ex014](https://github.com/Leesanghun99/24_HRD_JAVA/blob/df210a96402f67aa1919c9a3e18990a66fe16859/Ex014.py)

[Ex015](https://github.com/Leesanghun99/24_HRD_JAVA/blob/df210a96402f67aa1919c9a3e18990a66fe16859/Ex015.py)

[Ex016](https://github.com/Leesanghun99/24_HRD_JAVA/blob/df210a96402f67aa1919c9a3e18990a66fe16859/Ex016.py)

[Ex017](https://github.com/Leesanghun99/24_HRD_JAVA/blob/df210a96402f67aa1919c9a3e18990a66fe16859/Ex017.py)

[Ex018](https://github.com/Leesanghun99/24_HRD_JAVA/blob/df210a96402f67aa1919c9a3e18990a66fe16859/Ex018.py)

[Ex019](https://github.com/Leesanghun99/24_HRD_JAVA/blob/df210a96402f67aa1919c9a3e18990a66fe16859/Ex019.py)

[Ex020](https://github.com/Leesanghun99/24_HRD_JAVA/blob/df210a96402f67aa1919c9a3e18990a66fe16859/Ex020.py)


# DAY04

24.09.09


함수란?
• 함수 : 수학 '함수'의 개념과 영어 단어 function이가지는 '기능‘의 의미를 포함
함수 예 : print(), input(), range(), list(), append(), remove() 등

함수는 항상 위쪽에 있어야 한다.

함수정의
def 함수명():

함수호출
함수명()

함수의 종류
• 사용자 함수 : 사용자가 함수를 직접 정의
• 내장 함수 : 파이썬 프로그램 설치 시 내장
print(), input(), range(), list(), append(), remove(), round(), int(), float(), str(), type()



## DAY04 예제

[Ex021](https://github.com/Leesanghun99/24_HRD_JAVA/blob/87f668efaf7fcfcb5d3898a7eaa77d85013b0b6a/Ex021.py)

[Ex022](https://github.com/Leesanghun99/24_HRD_JAVA/blob/87f668efaf7fcfcb5d3898a7eaa77d85013b0b6a/Ex022.py)

[Ex023](https://github.com/Leesanghun99/24_HRD_JAVA/blob/87f668efaf7fcfcb5d3898a7eaa77d85013b0b6a/Ex023.py)

[Ex024](https://github.com/Leesanghun99/24_HRD_JAVA/blob/87f668efaf7fcfcb5d3898a7eaa77d85013b0b6a/Ex024.py)

[Ex025](https://github.com/Leesanghun99/24_HRD_JAVA/blob/87f668efaf7fcfcb5d3898a7eaa77d85013b0b6a/Ex025.py)

[Ex026](https://github.com/Leesanghun99/24_HRD_JAVA/blob/87f668efaf7fcfcb5d3898a7eaa77d85013b0b6a/Ex026.py)


# DAY05

24.09.11


## DAY05 예제



# DAY06

24.09.12


## DAY06 예제





