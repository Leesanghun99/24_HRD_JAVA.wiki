# 객체 지향프로그래밍 기초
# 자바 01
24.08.06


//작년 자료들: https://github.com/heegyun/HRD_Java
// 코딩테스트, 채용공고: https://programmers.co.kr/
// 코드업: https://codeup.kr/index.php
// 이클립스: https://www.eclipse.org/downloads/

* 1. 자바 환경설정
https://www.oracle.com/kr/java/technologies/downloads/#jdk22-windows

[첫번째 예제](https://github.com/Leesanghun99/24_HRD_JAVA/blob/main/Hello.java)


가장먼저 우선되어야 할 선언문 : 패키지

그다음으로 나올것 : 클래스 선언문

자바는 중괄호를 같은줄에 붙인다

println 출력(ln 줄바꿈)
\n(제어문자) 줄바꿈

:=콜론 ;=세미콜론

int x; : 변수 x선언
x = 1; //변수 x에 1값을 저장
int y = 2; //변수 y를 선언하고 2 값을 저장
int result = x + y; //변수 result를 선언하고 변수 x와 y를 더한 값을 저장
System.out.println(result); //콘솔에 변수의 값을 출력하는 println()메소드(함수) 호출
변수에 문자는(_언더바)만 인정된다.

int : [정수형 변수] 메모리 확보(4바이트)

double(8바이트) : 실수형 변수 //보통 더블을 많이쓴다.(기본형)
float(4바이트) : 실수형 변수 //뒤에 플로트의 문자를 써야한다 f(ex = float weight = 65.3f;)

System.out.print("키:"+height+"\n몸무게:"+weight); //문자열과 변수의값을 같이 출력할때는 +를 꼭 붙인다.

문자형 변수 = char

문자형 변수에서는 작은따옴표를 써야한다 (ex : char blood = 'O';)

문자열 변수 = String(대문자 유의)
String name = "이상헌";

논리형 변수 = boolean형
boolean stop = true; (소문자를 써야된다)


==(비교해라 라는뜻)
if (stop == true) {
			System.out.println("중지합니다.");
			
		}else {
			System.out.println("시작합니다.");
		}


자동 타입 변환
- 데이터 타입을 다른타입으로 변환하는것
- 값의허용범위가 작은 타입이 허용범위가 큰 타입으로 대입될 때 발생
byte < short, char < int < long < float < double
-정수 타입이 실수 타입으로 대입되면 무조건 자동 타입 변환이 됨
-예외: char 타입보다 허용범위가 작은 byte타입은 char 타입으로 자동 변환될 수 없음

강제형 변환
double k = 3.141592;
		
		j = j + (int)k;
		System.out.println("j:"+ j + "\nk:" + k);

//숫자 연산
		int result1 = 10 + 2 + 8;
		System.out.println("result1:" + result1);  //20
		
		//결합 연산
		String result2 = 10 + 2 + "8";
		System.out.println("result2:" + result2);  //128
		
		String result3 = 10 + "2" + 8;
		System.out.println("result3:" + result3); //1028

		String result4 = "10"+ 2 + 8;
		System.out.println("result4:" + result4); // 1010
		
		String result5 = "10" + (2 + 8);
		System.out.println("result5:" + result5);  //1010

	}

패키지 가져오기 import
자주쓰는 스캐너 임포트 import java.util.Scanner;
Scanner scan = new Scanner(System.in); [앞에있는 스캐너는 뒤에있는 생성자와 일치해야한다]


int x;
x = 5;
System.out.print("첫번째 정수 입력:");
		
		x = scan.nextInt();
			
		int y = 8;
        System.out.print("두번째 정수 입력:");
name = scan.nextLine(); 문자는 넥스트라인 추천
		
		y = scan.nextInt();


## 1일차 예제

[사칙연산](https://github.com/Leesanghun99/24_HRD_JAVA/commit/3cc6af58a8505390ed7d3ec4f5a9291c0f671b1f)


[만 나이 계산](https://github.com/Leesanghun99/24_HRD_JAVA/blob/main/%EB%A7%8C%EB%82%98%EC%9D%B4%20%EA%B3%84%EC%82%B0)





# 자바 02


24.08.07

*코드 실행 흐름 제어

코드가 실행되는 흐름 제어하기
실행 흐름: main() 메소드의 시작 중괄호({)에서 끝 중괄호(})까지 위부터 아래로 실행되는 흐름
흐름 제어문: 실행 흐름을 개발자가 원하는 방향으로 바꿀 수 있도록 해주는 것
루핑: 반복문이 실행 완료된 경우 제어문 처음으로 다시 되돌아가 반복 실행되는 것

조건에 따라 실행되는 if 문
If 문: 조건식의 결과에 따라 블록 실행 여부가 결정
조건식에는 true 또는 false 값을 산출할 수 있는 연산식이나 boolean 변수가 올 수 있음
 조건식이 true이면 블록을 실행하고 false이면 블록을 실행하지 않음
if-else 문:  조건식이 true이면 if 문 블록이 실행되고, false이면 else 블록이 실행

변수값에 따라 case를 실행하는 switch 문
switch 문: 괄호 안의 변수값에 따라 해당 case로 가서 실행문을 실행. 
변수값과 동일한 값을 갖는 case가 없으면 default로 가서 실행문을 실행하며, default 생략 가능
break는 다음 case를 실행하지 않고 switch 문을 빠져나갈 때 사용. break가 없다면 다음 case가 연달아 실행

실행문을 반복하는 for 문
 for 문은 실행문을 여러 번 반복 실행해주기 때문에 코드를 간결하게 만들어줌
①초기화식이 제일 먼저 실행 ②조건식을 평가해서 true이면 ③실행문을 실행시키고, false이면 for 문을 종료하고 블록을 건너뜀. 
②조건식이 true가 되어 ③실행문을 모두 실행하면 ④증감식이 실행. 
다시 ②조건식을 평가. 평가 결과가 다시 true이면 ③ → ④ → ②로 다시 진행하고, false이면 for 문이 끝남
초기화식에서 부동 소수점을 쓰는 float 타입을 사용하지 않도록 주의

조건식에 따라 실행문을 반복하는 while 문
조건식이 true일 경우에 계속해서 반복하고, false가 되면 반복을 멈추고 while 문을 종료 
while 문이 처음 실행될 때 ①조건식을 평가. 평가 결과가 true이면 ②실행문을 실행한다. 
②실행문이 모두 실행되면 조건식으로 되돌아가서 ①조건식을 다시 평가. 다시 조건식이 true라면 ② → ①로 진행하고, false라면 while 문을 종료.
조건식에 true를 사용하면 while(true) {...}가 되어서 무한 반복. 이 경우 while 문을 빠져나가기 위한 코드 필요



## 2일차 예제

[if문 성적프로그램 예제](https://github.com/Leesanghun99/24_HRD_JAVA/blob/main/IfExam.java)

[[if문 구매자,판매자 예제]](https://github.com/Leesanghun99/24_HRD_JAVA/blob/main/IfExam3.java)

[for문 예제1](https://github.com/Leesanghun99/24_HRD_JAVA/blob/main/ForExam1.java)

[for문 예제2](https://github.com/Leesanghun99/24_HRD_JAVA/blob/main/ForExam2.java)

[while문 예제1](https://github.com/Leesanghun99/24_HRD_JAVA/blob/main/WhileExam3.java)

[while문 예제2](https://github.com/Leesanghun99/24_HRD_JAVA/blob/main/WhileExam4.java)

[while문 예제3](https://github.com/Leesanghun99/24_HRD_JAVA/blob/main/WhileExam5.java)

[DoWhile문 예제1](https://github.com/Leesanghun99/24_HRD_JAVA/blob/main/DoWhileExam6.java)

[DoWhile문 예제2](https://github.com/Leesanghun99/24_HRD_JAVA/blob/main/DoWhileExam7.java)

[Random문 예제1](https://github.com/Leesanghun99/24_HRD_JAVA/blob/main/RandomExam.java)

[랜덤문 예제2 (가위바위보)](https://github.com/Leesanghun99/24_HRD_JAVA/blob/main/Game.java)

[객체, 연결문 예제](https://github.com/Leesanghun99/24_HRD_JAVA/blob/main/RefType.java)


# 자바 03


24.08.08


객체

객체란 물리적으로 존재하거나개념적인 것 중에서 다른 것과 식별 가능한 것
객체는 속성과 동작으로 구성. 자바는 이러한 속성과 동작을 각각 필드와 메소드라고 부름


객체 지향 프로그래밍(OOP)

객체 객체들을 먼저 만들고, 이 객체들을 하나씩 조립해서 완성된 프로그램을 만드는 기법


객체의 상호작용

객체 지향 프로그램에서도 객체들은 다른 객체와 서로 상호작용하면서 동작
객체가 다른 객체의 기능을 이용할 때 이 메소드를 호출해 데이터를 주고받음
매개값: 객체가 전달하고자 하는 데이터이며, 메소드 이름과 함께 괄호()안에 기술
리턴값: 메소드의 실행의 결과이며, 호출한 곳으로 돌려주는 값


객체 지향 프로그래밍의 특징

캡슐화: 객체의 데이터(필드), 동작(메소드)을 하나로 묶고 실제 구현내용을 외부에 감추는 것
상속 : 부모 객체가 자기 필드와 메소드를 자식 객체에게 물려줘 자식 객체가 사용할수 있게 함
->코드 재사용성 높이고 유지보수 시간 최소화
다형성: 사용방법은 동일하지만 실행 결과가 다양함


메소드에서 반환을 할때는 무조건 (return)을 포함해야한다.

int add(int x, int y) {
		return x + y;
	}


## 3일차 예제들

[1](https://github.com/Leesanghun99/24_HRD_JAVA/blob/e3fc7afef64f2db0d8c8da1a09db713f2e9d6f79/ArrayCreatByValueListExample.java)

[2](https://github.com/Leesanghun99/24_HRD_JAVA/blob/e3fc7afef64f2db0d8c8da1a09db713f2e9d6f79/ArrayCreatByValueListExample2.java)

[3](https://github.com/Leesanghun99/24_HRD_JAVA/blob/e3fc7afef64f2db0d8c8da1a09db713f2e9d6f79/ArrayCreatByValueListExample3.java)

[4](https://github.com/Leesanghun99/24_HRD_JAVA/blob/e3fc7afef64f2db0d8c8da1a09db713f2e9d6f79/Solution.java)

[5](https://github.com/Leesanghun99/24_HRD_JAVA/blob/e3fc7afef64f2db0d8c8da1a09db713f2e9d6f79/Week.java)

[6](https://github.com/Leesanghun99/24_HRD_JAVA/blob/e3fc7afef64f2db0d8c8da1a09db713f2e9d6f79/WeekExample.java)

[7](https://github.com/Leesanghun99/24_HRD_JAVA/blob/68befeb2236d6781a392995d831ae95eb205c406/Calculator.java)

[8](https://github.com/Leesanghun99/24_HRD_JAVA/blob/68befeb2236d6781a392995d831ae95eb205c406/CalculatorTest.java)

[9](https://github.com/Leesanghun99/24_HRD_JAVA/blob/68befeb2236d6781a392995d831ae95eb205c406/Car.java)

[10](https://github.com/Leesanghun99/24_HRD_JAVA/blob/68befeb2236d6781a392995d831ae95eb205c406/CarExam.java)

[11](https://github.com/Leesanghun99/24_HRD_JAVA/blob/68befeb2236d6781a392995d831ae95eb205c406/JopApp.java)

[12](https://github.com/Leesanghun99/24_HRD_JAVA/blob/68befeb2236d6781a392995d831ae95eb205c406/Member.java)

[13](https://github.com/Leesanghun99/24_HRD_JAVA/blob/68befeb2236d6781a392995d831ae95eb205c406/MemberService.java)

[14](https://github.com/Leesanghun99/24_HRD_JAVA/blob/68befeb2236d6781a392995d831ae95eb205c406/MemberServiceTest.java)

[15](https://github.com/Leesanghun99/24_HRD_JAVA/blob/68befeb2236d6781a392995d831ae95eb205c406/MemberTest1.java)

[16](https://github.com/Leesanghun99/24_HRD_JAVA/blob/68befeb2236d6781a392995d831ae95eb205c406/Person.java)


# 자바 04


24.08.09

부모 생성자 호출
- 자식 객체를 생성하면 부모 객체가 먼저생성된 다음에 자식 객체가 생성
- 부모 생성자는 자식 생성자의 맨 첫 줄에 숨겨져 있는 super()에 의해 호출


메소드 오버라이딩
- 상속된 메소드를 자식 클래스에서 재정의하는 것. 해당 부모 메소드는 숨겨지고, 자식 메소드가 우선적으로 사용
- 부모 메소드의 선언부(리턴타입, 메소드 이름, 매개변수)와 동일해야 함
- 접근 제한을 더 강하게 오버라이딩 할 수 없음(public -> private 으로 변경 불가)
- 새로운 예외를 throws 할수없음

부모 메소드 호출
- 자식 메소드 내에서 super 키워드와 도트 연산자를 사용하면 숨겨진 부모 메소드를 호출
- 부모 메소드를 재사용함으로써 자식 메소드의 중복잡업내용을 없애는 효과


final 클래스
- final 클래스는 부모 클래스가 될 수 없어 자식 클래스를 만들 수 없음

final 메소드
- 메소드를 선언할 때 final 키워드를 붙이면 오버라이딩 할 수 없음
- 부모 클래스를 상속해서 자식 클래스를 선언할 대, 부모 클래스에 선언된 final 메소드는 자식 클래스에서 재정의 할 수 없음.


protected 접근 제한자
- protected는 상속과 관련이 있고, public과 default의 중간쯤에 해당하는 접근 제한
- protected는 같은 패키지에서는 default처럼 접근이 가능하나, 다른 패키지에서는 자식 클래스만 접근을 허용

자동 타입 변환
- 자동적으로 타입 변환이 일어나는 것
- 자식은 부모의 특징과 기능을 상속받기 때문에 부모와 동일하게 취급

강제 타입 변환
- 부모타입은 자식 타입으로 자동 변환되지 않음. 대신 캐스팅 연산자로 강제 타입 변환 가능
- 자식 객체가 부모 타입으로 자동 변환하면 부모 타입에 선언된 필드와 메소드만 사용 가능


다형성
- 사용방법은 동일하지만 실행 결과가 다양하게 나오는 성질
- 다형성을 구현하기 위해서는 자동 타입 변환과 메소드 재정의가 필요


필드 다형성
- 필드 타입은 동일하지만, 대입되는 객체가 달라져서 실행 결과가 다양하게 나올 수 있는 것

## 4일차 예제
[계좌 예제](https://github.com/Leesanghun99/24_HRD_JAVA/blob/main/Account.java)

[계좌 예제2](https://github.com/Leesanghun99/24_HRD_JAVA/blob/main/Account1.java)

[은행 어플 예제](https://github.com/Leesanghun99/24_HRD_JAVA/blob/main/BankApplication.java)

[은행 어플 예제2](https://github.com/Leesanghun99/24_HRD_JAVA/blob/main/BankApplication1.java)

[자동차 예제](https://github.com/Leesanghun99/24_HRD_JAVA/blob/main/CarExample.java)

[게임 캐릭터, 스킬만들기(게임예제)](https://github.com/Leesanghun99/24_HRD_JAVA/blob/main/GameCharacterTest.java)

[고용어플 예제](https://github.com/Leesanghun99/24_HRD_JAVA/blob/main/JobApp.java)

[타이어 자식 예제(한국)](https://github.com/Leesanghun99/24_HRD_JAVA/blob/main/HankookTire.java)

[타이어 자식 예제(금호)](https://github.com/Leesanghun99/24_HRD_JAVA/blob/main/KumhoTire.java)

[타이어 부모 예제](https://github.com/Leesanghun99/24_HRD_JAVA/blob/main/Tire.java)

[메인 예제](https://github.com/Leesanghun99/24_HRD_JAVA/blob/main/Main.java)

[메인 테스트 예제](https://github.com/Leesanghun99/24_HRD_JAVA/blob/main/Maintest.java)

[Person 예제](https://github.com/Leesanghun99/24_HRD_JAVA/blob/main/Person.java)

[Phone 예제](https://github.com/Leesanghun99/24_HRD_JAVA/blob/main/Phone.java)

[스마트폰 예제](https://github.com/Leesanghun99/24_HRD_JAVA/blob/main/SmartPhone.java)



# 자바 05

24.08.12

추상 클래스
- 객체를 생성할 수 있는 실체 클래스들의 공통적인 필드나 메소드를 추출해서 선언한 클래스
- 추상 클래스는 실체 클래스의 부모 역할. 공통적인 필드나 메소드를 불려받을 수 있음.

추상 클래스 선언
- 클래스 선언에 abstract 키워드를 붙임
- new 연산자를 이용해서 객체를 직접 만들지 못하고 상속을 통해 자식 클래스만 만들 수 있다.

추상 메소드와 재정의
- 자식 클래스들이 가지고 있는 공통 메소드를 뽑아내어 추상 클래스로 작성할 때, 메소드 선언부만
동일하고 실행 내용은 자식클래스마다 달라야 하는 경우 추상 메소드를 선언할 수 있음
- 일반 메소드 선언과의 차이점은 abstract 키워드가 붙고, 메소드 실행 내용인 중괄호{}가 없다.

final 키워드 (변수, 메소드와 클래스에 적용된다.)
변수에 적용되는 경우
- 값을 상수로 만든다.
- 값의 변경이 허락되지 않는다.

인터페이스
- 두 객체를 연결하는 역할
- 다형성 구현에 주된 기술

인터페이스 선언
- 인터페이스 선언은 class 키워드 대신 interface 키워드를 사용
- 접근 제한자로는 클래스와 마찬가지로 같은 패키지 내에서만 사용 가능한 default, 패키지와
상관없이 사용하는 public을 붙일 수 있음

구현 클래스 선언
- 인터페이스에 정의된 추상 메소드에 대한실행 내용이 구현

변수 선언과 구현 객체 대입
- 인터페이스는 참조 타입에 속하므로 인터페이스 변수에는 객체를 참조하고 있지 않다는 뜻으로
null을 대입할 수 있음
- 인터페이스를 통해 구현 객체를 사용하려면, 인터페이스 변수에 구현 객체의 번지를 대입해야 함

상수 필드
- 인터페이스는 public static final 특성을 갖는 불변의 상수 필드를 멤버로 가질 수 있음
- 인터페이스에 선언된 필드는 모두 public static final 특성을 갖기 때문에 public static final을
생략해도 자동으로 컴파일 과정에서 붙음
- 상수명은 대문자로 작성하되, 서로 다른 단어로 구성되어 있을 경우에는 언더바(_)로 연결

추상 메소드
- 리턴타입, 메소드명, 매개변수만 기술되고 중괄호{}를 붙이지 않는 메소드
- public abstract를 생략하더라도 컴파일 과정에서 자동으로 붙음
- 추상 메소드는 객체A가 인터페이스를 통해 어떻게 메소드를 호출할 수 있는지 방법을 알려주는
역할

디폴트 메소드
- 인터페이스에는 완전한 실행코드를 가진 디폴트 메소드를 선헌할 수 있음
- 추상 메소드는 실행부(중괄호 {})가 없지만 디폴트 메소드는 실행부가 있음.
default 키워드가 리턴 타입 앞에 붙음
- 디폴트 메소드의 실행부에는 상수 필드를 읽거나 추상 메소드를 호출하는 코드를 작성할 수 있음

정적 메소드
- 구현 객체가 없어도 인터페이스만으로 호출할 수 있음
- 선언시 public을 생략하더라도 자동으로 컴파일 과정에서 붙음
- 정적 실행부를 작성할 때 상수 필드를 제외한 추상메소드, 디폴트메소드, private메소드 등을 
호출할 수 없음

private 메소드
- 인터페이스의 상수필드, 추상 메소드, 디폴트 메소드, 정적 메소드는 모두 public 접근 제한을 가짐
public을 생략하더라도 항상 외부에서 접근이 가능
- 인터페이스에 외부에서 접근할 수 없는 private 메소드 선언도 가능
- private 메소드는 디폴트 메소드 안에서만 호출이 가능
- private 정적 메소드는 정적 메소드 안에서도 호출이 가능

다중 인터페이스
- 구현 객체는 여러 개의 인터페이스를 통해 구현 객체를 사용할 수 있음
- 구현 클래스는 인터페이스A와 인터페이스B를 implements 뒤에 쉼표로 구분해서 작성해,
모든 인터페이스가 가진 추상 메소드를 재정의

인터페이스 상속
- 인터페이스도 다른 인터페이스를 상속할 수 있음. 다중 상속을 허용
- extends 키워드 뒤에 상속할 인터페이스들을 나열
- 자식 인터페이스의 구현 클래스는 자식 인터페이스의 메소드뿐만 아니라 부모 인터페이스의 모든
추상 메소드를 재정의
- 구현 객체는 다음과 같이 자식 및 붙모 인터페이스 변수에 대입될 수 있음

자동 타입 변환
- 자동으로 타입변환이 일어나는 것
- 부모 클래스가 인터페이스를 구현하고 있다면 자식 클래스도 인터페이스 타입으로
자동 타입 변환될 수 있음

강제 타입 변환
- 캐스팅 기호를 사용해서 인터페이스 타입을 구현 클래스 타입으로 변환시키는 것
- 구현 객체가 인터페이스 타입으로 자동 변환되면, 인터페이스에 선언된 메소드만 사용 가능

다형성
- 사용 방법은 동일하지만 다양한 결과가 나오는 성질
- 인터페이스 역시 다형성을 구현하기 위해 재정의와 자동 타입 변환 기능을 이용

필드의 다형성
(매개변수의 다형성)
- 매개변수 타입을 인터페이스로 선언하면 메소드 호출 시 다양한 구현 객체를 대입할수 있음

instanceof 연산자
- 인터페이스에서도 객체 타입을 확인하기 위해 instanceof 연산자를 사용 가능
- Java 12부터는 instanceof 연산의 결과가 true일 경우, 우측 타입 변수를 사용할수 있기 때문에,
강제타입 변환이 필요없음.

sealed 인터페이스
- Java 15부터 무분별한 자식 인터페이스 생성을 방지하기 위해 봉인된 인터페이스 사용
- sealed 키워드를 사용하면 permits 키워드 뒤에 상속 가능한 자식 인터페이스를 지정. non-sealed는
봉인을 헤제한다는 뜻.


## 5일차 예제

[강아지 고양이 예제](https://github.com/Leesanghun99/24_HRD_JAVA/blob/21bf6a10f58b73ea9075dcfe5aa624d705e7bc60/AnimalTest.java)

[버튼 예제](https://github.com/Leesanghun99/24_HRD_JAVA/blob/21bf6a10f58b73ea9075dcfe5aa624d705e7bc60/ButtonExample.java)

[DB예제](https://github.com/Leesanghun99/24_HRD_JAVA/blob/21bf6a10f58b73ea9075dcfe5aa624d705e7bc60/DaoExample.java)

[운전자 예제](https://github.com/Leesanghun99/24_HRD_JAVA/blob/21bf6a10f58b73ea9075dcfe5aa624d705e7bc60/DriverTest.java)

[메인](https://github.com/Leesanghun99/24_HRD_JAVA/blob/21bf6a10f58b73ea9075dcfe5aa624d705e7bc60/Main.java)

[사람](https://github.com/Leesanghun99/24_HRD_JAVA/blob/21bf6a10f58b73ea9075dcfe5aa624d705e7bc60/Person.java)

[PrintText](https://github.com/Leesanghun99/24_HRD_JAVA/blob/21bf6a10f58b73ea9075dcfe5aa624d705e7bc60/PrintText.java)

[Printable](https://github.com/Leesanghun99/24_HRD_JAVA/blob/21bf6a10f58b73ea9075dcfe5aa624d705e7bc60/Printable.java)

[학교앱](https://github.com/Leesanghun99/24_HRD_JAVA/blob/21bf6a10f58b73ea9075dcfe5aa624d705e7bc60/SchoolApp.java)

[Staff](https://github.com/Leesanghun99/24_HRD_JAVA/blob/21bf6a10f58b73ea9075dcfe5aa624d705e7bc60/Staff.java)

[Student](https://github.com/Leesanghun99/24_HRD_JAVA/blob/21bf6a10f58b73ea9075dcfe5aa624d705e7bc60/Student.java)

[Swingtest](https://github.com/Leesanghun99/24_HRD_JAVA/blob/21bf6a10f58b73ea9075dcfe5aa624d705e7bc60/SwingTest.java)

[Teacher](https://github.com/Leesanghun99/24_HRD_JAVA/blob/21bf6a10f58b73ea9075dcfe5aa624d705e7bc60/Teacher.java)



# 자바 06

24.08.13

예외와 에러
- 예외 잘못된 사용 또는 코딩으로 인한 오류
- 에러와 달리 예외 처리를 통해 계속실행 상태를 유지할 수 있음
- 일반 예외(Exception) : 컴파일러가 예외 처리 코드 여부를 검사하는 예외
- 실행 예외(Runtime Exception) : 컴파일러가 예외 처리 코드 여부를 검사하지 않는 예외

예외 처리
- 예외 발생 시 프로그램의 갑작스러운 종료를 막고 정상 실행을 유지할 수 있게 처리하는 코드
- 예외 처리 코드는 try-catch-finally 블록으로 구성
- trycatch-finally 블록은 생성자 내부와 메소드 내부에서 작성

다중 catch로 예외 처리하기
- catch 블록의 예외 클래스는 try 블록에서 발생된 예외의 종류를 말함.
해당타입의 예외가 발생하면 catch 블록이 선택되어 실행
- catch 블록이 여러개라도 catch 블록은 단 하나만 실행됨
- 처리해야 할 예외 클래스들이 상속 관계에 있을때는 하위 클래스 catch 블록을 먼저 작성하고
상위클래스 catch 블록을 나중에 작성해야 함

리소스
- 데이터를 제공하는 객체
- 리소스는 사용하기 위해 열어야(open)하며, 사용이 끝난 다음에는 닫아야(close)함
- 리소스를 사용하다가 예외가 발생될 경우에도 안전하게 닫는 것이 중요
- try-with-resources 블록을 사용하면 예외 발생 여부와 상관없이 리소스를 자동으로 닫아줌

예외 떠넘기기
- 메소드 내부에서 예외 발생시 throws 키워드를 이용해 메소드를 호출한 곳으로 예외 떠넘기기
-  throws는 메소드 선언부 끝에 작성, 떠넘길 예외 클래스를 쉼표로 구분해서 나열

입력 스트림과 출력 스트림
- 프로그램을 기준으로 데이터가 들어오면 입력 스트림, 데이터가 나가면 출력 스트림
- 프로그램이 다른 프로그램과 데이터를 교환하려면 양쪽 모두 입력 스트림과 출력 스트림이 필요
- 자바는 데이터 입출력과 관련된 라이브러리를 java.io 패키지에서 제공
- 바이트 입출력 스트림의 최상위 클래스는 InputStream과 OutputStream
- 문자 입출력 스트림의 최상위 클래스는 Reader와 Writer

OutputStream
- OutputStream은 바이트 출력 스트림의 최상위 클래스로 추상 클래스 
- 모든 바이트 출력 스트림 클래스는 이 OutputStream 클래스를 상속받아서 만들어짐
- OutputStream 클래스에는 모든 바이트 출력 스트림이 기본적으로 가져야 할 메소드가 정의됨

1 바이트 출력
- write(int b) 메소드: 매개값 int(4byte)에서 끝 1byte만 출력. 매개변수는 int 타입

바이트 배열 출력
- write(byte[ ] b) 메소드: 매개값으로 주어진 배열의 모든 바이트를 출력
- 배열의 일부분을 출력하려면 write(byte[ ] b, int off, int len) 메소드를 사용 

InputStream
- InputStream은 바이트 입력 스트림의 최상위 클래스로, 추상 클래스 
- 모든 바이트 입력 스트림은 InputStream 클래스를 상속받아 만들어짐
- InputStream 클래스에는 바이트 입력 스트림이 기본적으로 가져야 할 메소드가 정의됨 

1 바이트 입력
- read() 메소드: 입력 스트림으로부터 1byte를 읽고 int(4byte) 타입으로 리턴. 리턴된 4byte 중 끝 1byte에만 데이터가 들어 있음 
- 더 이상 입력 스트림으로부터 바이트를 읽을 수 없다면 read() 메소드는 -1을 리턴. 읽을 수 있는 마지막 바이트까지 반복해서 한 바이트씩 읽을 수 있음

바이트 배열로 읽기
- read(byte[ ] b) 메소드: 입력 스트림으로부터 주어진 배열의 길이만큼 바이트를 읽고 배열에 저장한 다음 읽은 바이트 수를 리턴
- read(byte[ ] b)도 입력 스트림으로부터 바이트를 더 이상 읽을 수 없다면 -1을 리턴. 읽을 수 있는 마지막 바이트까지 반복해서 읽을 수 있음 

문자 출력
- Writer는 문자 출력 스트림의 최상위 클래스로, 추상 클래스. 모든 문자 출력 스트림 클래스는 Writer 클래스를 상속받아서 만들어짐
- Writer 클래스에는 모든 문자 출력 스트림이 기본적으로 가져야 할 메소드가 정의됨

## 6일차 예제

[AccountExample](https://github.com/Leesanghun99/24_HRD_JAVA/blob/8ad62672b16a2cf4e0745bf9c6c574e3a07cde82/AccountExample.java)

[CellPhone](https://github.com/Leesanghun99/24_HRD_JAVA/blob/8ad62672b16a2cf4e0745bf9c6c574e3a07cde82/CellPhone.java)

[DataOutputStream](https://github.com/Leesanghun99/24_HRD_JAVA/blob/8ad62672b16a2cf4e0745bf9c6c574e3a07cde82/DataOutputStream.java)

[FileWriterExample](https://github.com/Leesanghun99/24_HRD_JAVA/blob/8ad62672b16a2cf4e0745bf9c6c574e3a07cde82/FileWriterExample.java)

[IShop](https://github.com/Leesanghun99/24_HRD_JAVA/blob/8ad62672b16a2cf4e0745bf9c6c574e3a07cde82/IShop.java)

[InsufficientException](https://github.com/Leesanghun99/24_HRD_JAVA/blob/8ad62672b16a2cf4e0745bf9c6c574e3a07cde82/InsufficientException.java)

[MyShop](https://github.com/Leesanghun99/24_HRD_JAVA/blob/8ad62672b16a2cf4e0745bf9c6c574e3a07cde82/MyShop.java)

[PayType](https://github.com/Leesanghun99/24_HRD_JAVA/blob/8ad62672b16a2cf4e0745bf9c6c574e3a07cde82/PayType.java)

[Product](https://github.com/Leesanghun99/24_HRD_JAVA/blob/8ad62672b16a2cf4e0745bf9c6c574e3a07cde82/Product.java)

[ReadExample](https://github.com/Leesanghun99/24_HRD_JAVA/blob/8ad62672b16a2cf4e0745bf9c6c574e3a07cde82/ReadExample.java)

[ShopLauncher](https://github.com/Leesanghun99/24_HRD_JAVA/blob/8ad62672b16a2cf4e0745bf9c6c574e3a07cde82/ShopLauncher.java)

[SmartTv](https://github.com/Leesanghun99/24_HRD_JAVA/blob/8ad62672b16a2cf4e0745bf9c6c574e3a07cde82/SmartTV.java)

[User](https://github.com/Leesanghun99/24_HRD_JAVA/blob/8ad62672b16a2cf4e0745bf9c6c574e3a07cde82/User.java)



# 자바 07

24.08.14


스트림의 특징
- Fifo구조
- 단방향(읽는 스트림/ 쓰는 스트림 엄격히 구분)
- 스트림에 들어간 데이터가 처리되기 전에는스트림을 사용하는 스레드는 블럭킹에 빠진다.
= 유연한 구조

스트림의 구분
- 스트림에서 다루는 데이터가 무엇이냐에 따른 구분

+--바이트 기반 스트림(1바이트 단위로 데이터가 이동)
--> XXXOutputStream/InpunStream
|
+-- 캐릭터기반 스트림(2바이트 단위로 데이터가 이동 )
--> XXXWriter/Reader 한글 등 텍스트 기반의 데이터를 써야 할때 씀


=스트림안에 들어온 데이터를 그대로 내보내느냐, 아님 가공절차를 거친 뒤 내보내느냐.
|
+--Node Stream : 노드스트림만이 데이터 소스에 직접 연결이 가능하다. 달걀 그대로 내보내는 
|   스트림 이라면...
+--Filter Stream : 필터스트림은 그 달걀을 가공해서(가령 맥반석 달걀로)

멀티 스레드 개념
- 프로세스: 운영체제는 실행중인 프로그램을 관리
- 멀티 태스킹: 두가지 이상의 작업을 동시에 처리하는 것
- 스레드: 코드의 실행 흐름
- 멀티 스레드: 두 개의 코드 실행흐름. 두 가지 이상의 작업을 처리
- 멀티 프로세스 = 프로그램 단위의 멀티 태스킹 / 멀티 스레드 = 프로그램 내부에서의 멀티테스킹

메인 스레드
- 메인 스레드는 main()메소드의 첫 코드부터 순차적으로 실행
- main()메소드의 마지막 코드를 실행하거나 return문을 만나면 실행을 종료
- 메인 스레드는 추가 작업 스레드들을 맏늘어서 실행시킬 수 있음
- 메인 스레드가 작업 스레드보다 먼저 종료되더라도 작업 스레드가 계속 실행중이라면 프로세스는 종료되지 않음

작업 스레드
- 멀티 스레드 프로그램을 개발 시 먼저 몇 개의 작업을 병렬로 실행할지 결정하고 각 작업별로 스레드를 생성

Thread 클래스로 직접 생성
- java.lang 패키지에 있는 Thread 클래스로부터 작업 스레드 객체를 직접 생성하려면 Runnable 구현 객체를 매개값으로 갖는 생성자를 호출

Thread 자식 클래스로 생성
- Thread 클래스를 상속한 다음 run() 메소드를 재정의해서 스레드가 실행할 코드를 작성하고 객체를 생성
혹은 Thread 익명 자식 객체를 사용 가능

작업 스레드의 이름
- 작업 스레드 이름을 Thread-n 대신 다른 이름으로 설정하려면 Thread 클래스의 setName() 메소드 사용
- 디버깅할 때 어떤 스레드가 작업을 하는지 조사하기 위해 주로 사용
- 어떤 스레드가 실행하고 있는지 확인하려면 정적 메소드인 currentThread()로 스레드 객체의 참조를 얻은 다음 getName() 메소드로 이름을 출력

스레드 상태
- 실행 대기 상태: 실행을 기다리고 있는 상태 
- 실행 상태: CPU 스케쥴링에 따라 CPU를 점유하고 run() 메소드를 실행. 스케줄링에 의해 다시 실행 대기 상태로 돌아갔다가 다른 스레드가 실행 상태 반복
- 종료 상태: 실행 상태에서 run() 메소드가 종료되어 실행할 코드 없이 스레드의 실행을 멈춘 상태

일시 정지 상태
- 스레드가 실행할 수 없는 상태
- 스레드가 다시 실행 상태로 가기 위해서는 일시 정지 상태에서 실행 대기 상태로 가야야 함 
- Thread 클래스의 sleep() 메소드: 실행 중인 스레드를 일정 시간 멈추게 함
- 매개값 단위는 밀리세컨드(1/1000)

다른 스레드에게 실행 양보
- yield() 메소드: 실행되는 스레드는 실행 대기 상태로 돌아가고, 다른 스레드가 실행되도록 양보 
- 무의미한 반복을 막아 프로그램 성능 향상

입력 스트림과 출력 스트림
- 프로그램을 기준으로 데이터가 들어오면 입력 스트림, 데이터가 나가면 출력 스트림
- 프로그램이 다른 프로그램과 데이터를 교환하려면 양쪽 모두 입력 스트림과 출력 스트림이 필요
- 바이트 스트림: 그림, 멀티미디어, 문자 등 모든 종류의 데이터를 입출력할 때 사용
- 문자 스트림: 문자만 입출력할 때 사용

입출력 스트림
- 자바는 데이터 입출력과 관련된 라이브러리를 java.io 패키지에서 제공
- 바이트 입출력 스트림의 최상위 클래스는 InputStream과 OutputStream
- 문자 입출력 스트림의 최상위 클래스는 Reader와 Writer

OutputStream
- OutputStream은 바이트 출력 스트림의 최상위 클래스로 추상 클래스 
- 모든 바이트 출력 스트림 클래스는 이 OutputStream 클래스를 상속받아서 만들어짐
- OutputStream 클래스에는 모든 바이트 출력 스트림이 기본적으로 가져야 할 메소드가 정의됨

1 바이트 출력
- write(int b) 메소드: 매개값 int(4byte)에서 끝 1byte만 출력. 매개변수는 int 타입

바이트 배열 출력
- write(byte[ ] b) 메소드: 매개값으로 주어진 배열의 모든 바이트를 출력
- 배열의 일부분을 출력하려면 write(byte[ ] b, int off, int len) 메소드를 사용 

InputStream
- InputStream은 바이트 입력 스트림의 최상위 클래스로, 추상 클래스 
- 모든 바이트 입력 스트림은 InputStream 클래스를 상속받아 만들어짐
- InputStream 클래스에는 바이트 입력 스트림이 기본적으로 가져야 할 메소드가 정의됨 

1 바이트 입력
- read() 메소드: 입력 스트림으로부터 1byte를 읽고 int(4byte) 타입으로 리턴. 리턴된 4byte 중 끝 1byte에만 데이터가 들어 있음 
- 더 이상 입력 스트림으로부터 바이트를 읽을 수 없다면 read() 메소드는 -1을 리턴. 읽을 수 있는 마지막 바이트까지 반복해서 한 바이트씩 읽을 수 있음

바이트 배열로 읽기
- read(byte[ ] b) 메소드: 입력 스트림으로부터 주어진 배열의 길이만큼 바이트를 읽고 배열에 저장한 다음 읽은 바이트 수를 리턴
- read(byte[ ] b)도 입력 스트림으로부터 바이트를 더 이상 읽을 수 없다면 -1을 리턴. 읽을 수 있는 마지막 바이트까지 반복해서 읽을 수 있음 

문자 출력
- Writer는 문자 출력 스트림의 최상위 클래스로, 추상 클래스. 모든 문자 출력 스트림 클래스는 Writer 클래스를 상속받아서 만들어짐
- Writer 클래스에는 모든 문자 출력 스트림이 기본적으로 가져야 할 메소드가 정의됨

Reader
- Reader는 문자 입력 스트림의 최상위 클래스로, 추상 클래스
- 모든 문자 입력 스트림 클래스는 Reader 클래스를 상속받아서 만들어짐
- Reader 클래스에는 문자 입력 스트림이 기본적으로 가져야 할 메소드가 정의됨

Reader
- Reader는 문자 입력 스트림의 최상위 클래스로, 추상 클래스
- 모든 문자 입력 스트림 클래스는 Reader 클래스를 상속받아서 만들어짐
- Reader 클래스에는 문자 입력 스트림이 기본적으로 가져야 할 메소드가 정의됨

보조 스트림
- 다른 스트림과 연결되어 여러 편리한 기능을 제공해주는 스트림. 자체적으로 입출력을 수행할 수 없기 때문에 입출력 소스로부터 직접 생성된 입출력 스트림에 연결해서 사용
- 입출력 스트림에 보조 스트림을 연결하려면 보조 스트림을 생성할 때 생성자 매개값으로 입출력 스트림을 제공
- 보조스트림 변수 = new 보조스트림(입출력스트림);
- 보조 스트림은 또 다른 보조 스트림과 연결되어 스트림 체인으로 구성할 수 있음
- 보조스트림2 변수 = new 보조스트림2(보조 스트림1);

InputStream을 Reader로 변환
- InputStream을 Reader로 변환하려면 InputStreamReader 보조 스트림을 연결

OutputStream을 Writer로 변환
- OutputStream을 Writer로 변환하려면 OutputStreamWriter 보조 스트림을 연결

메모리 버퍼로 실행 성능을 높이는 보조 스트림
- 프로그램이 중간에 메모리 버퍼buffer와 작업해서 실행 성능 향상 가능
- 출력 스트림의 경우 직접 하드 디스크에 데이터를 보내지 않고 메모리 버퍼에 데이터를 보냄으로써 출력 속도를 향상. 입력 스트림에서도 버퍼를 사용하면 읽기 성능 향상
- 바이트 스트림에는 BufferedInputStream, BufferedOutputStream이 있고 문자 스트림에는 BufferedReader, BufferedWriter가 있음

기본 타입 스트림
- 바이트 스트림에 DataInputStream과 DataOutputStream 보조 스트림을 연결하면 기본 타입(boolean, char, short, int, long, float, double) 값을 입출력할 수 있음

PrintStream과 PrintWriter
- 프린터와 유사하게 출력하는 print(), println(), printf() 메소드를 가진 보조 스트림 
- PrintStream은 바이트 출력 스트림과 연결되고, PrintWriter는 문자 출력 스트림과 연결

직렬화와 역직렬화
- 직렬화: 메모리에 생성된 객체를 파일 또는 네트워크로 출력하기 위해 필드값을 일렬로 늘어선 바이트로 변경하는 것
- 역직렬화: 직렬화된 바이트를 객체의 필드값으로 복원하는 것.
- ObjectOutputStream은 바이트 출력 스트림과 연결되어 객체를 직렬화하고, ObjectInputStream은 바이트 입력 스트림과 연결되어 객체로 복원하는 역직렬화

Serializable 인터페이스
- 멤버가 없는 빈 인터페이스이지만, 객체를 직렬화할 수 있다고 표시하는 역할
- 인스턴스 필드값은 직렬화 대상. 정적 필드값과 transient로 선언된 필드값은 직렬화에서 제외되므로 출력되지 않음

serialVersionUID 필드
- 직렬화할 때 사용된 클래스와 역직렬화할 때 사용된 클래스는 동일한 클래스여야 함 
- 클래스 내용이 다르더라도 두 클래스가 동일한 serialVersionUID 상수값을 가지면 역직렬화 가능 

File 클래스
- File 클래스로부터 File 객체를 생성
- exists() 메소드가 false를 리턴할 경우, 다음 메소드로 파일 또는 폴더를 생성

Files 클래스
- Files 클래스는 정적 메소드로 구성되어 있기 때문에 File 클래스처럼 객체로 만들 필요 없음
- Files의 정적 메소드는 운영체제의 파일 시스템에게 파일 작업을 수행하도록 위임

네트워크
- 네트워크: 여러 컴퓨터들을 통신 회선으로 연결한 것
- LAN: 가정, 회사, 건물, 특정 영역에 존재하는 컴퓨터를 연결한 것 
- WAN: LAN을 연결한 것 = 인터넷

서버와 클라이언트
- 서버: 서비스를 제공하는 프로그램을 
- 클라이언트: 서비스를 요청하는 프로그램
- 먼저 클라이언트가 서비스를 요청하고, 서버는 처리 결과를 응답으로 제공

IP 주소
- IP 주소: 네트워크 어댑터(LAN 카드)마다 할당되는 컴퓨터의 고유한 주소
- ipconfig(윈도우), ifconfig(맥OS ) 명령어로 네트워크 어댑터에 어떤 IP 주소가 부여되어 있는지 확인
- 프로그램은 DNS를 이용해서 컴퓨터의 IP 주소를 검색

Port 번호
- 운영체제가 관리하는 서버 프로그램의 연결 번호. 서버 시작 시 특정 Port 번호에 바인딩

InetAddress
- 자바는 IP 주소를 java.net 패키지의 InetAddress로 표현
- 로컬 컴퓨터의 InetAddress를 얻으려면 InetAddress.getLocalHost() 메소드를 호출
- getByName ( ) 메소드는 DNS에서 도메인 이름으로 등록된 단 하나의 IP 주소를 가져오고, getAllByName() 메소드는 등록된 모든 IP 주소를 배열로 가져옴
- InetAddress 객체에서 IP 주소를 얻으려면 getHostAddress () 메소드를 호출

TCP
- TCP는 연결형 프로토콜로, 상대방이 연결된 상태에서 데이터를 주고 받는 전송용 프로토콜
- 클라이언트가 연결 요청을 하고 서버가 연결을 수락하면 통신 회선이 고정되고, 데이터는 고정 회선을 통해 전달. TCP는 보낸 데이터가 순서대로 전달되며 손실이 발생하지 않음
- ServerSocket은 클라이언트의 연결을 수락하는 서버 쪽 클래스이고, Socket은 클라이언트에서 연결 요청할 때와 클라이언트와 서버 양쪽에서 데이터를 주고 받을 때 사용되는 클래스

TCP 서버
- TCP 서버 프로그램을 개발하려면 우선 ServerSocket 객체를 생성
- 기본 생성자로 객체를 생성하고 Port 바인딩을 위해 bind() 메소드를 호출해도 ServerSocket 생성
- 여러 개의 IP가 할당된 서버 컴퓨터에서 특정 IP에서만 서비스를 하려면 InetSocketAddress의 첫 번째 매개값으로 해당 IP를 줌
- Port가 이미 다른 프로그램에서 사용 중이라면 BindException이 발생. 다른 Port로 바인딩하거나 Port를 사용 중인 프로그램을 종료하고 다시 실행해야 함
- ServerSocket이 생성되면 연결 요청을 수락을 위해 accept( ) 메소드를 실행
- accept()는 클라이언트가 연결 요청하기 전까지 블로킹(실행 멈춘 상태) 클라이언트의 연결 요청이 들어오면 블로킹이 해제되고 통신용 Socket을 리턴
- 리턴된 Socket을 통해 연결된 클라이언트의 IP 주소와 Port 번호를 얻으려면 getRemoteSocketAddress ( ) 메소드를 호출해서 InetSocketAddress를 얻은 다음 getHostName()과 getPort() 메소드를 호출
- ServerSocket의 close() 메소드를 호출해서 Port 번호를 언바이딩해야 서버 종료

TCP 클라이언트
- 클라이언트가 서버에 연결 요청을 하려면 Socket 객체를 생성할 때 생성자 매개값으로 서버 IP 주소와 Port 번호를 제공 
- 로컬 컴퓨터에서 실행하는 서버로 연결 요청을 할 경우에는 IP 주소 대신 localhost 사용 가능
- 도메인 이름을 사용하려면 DNS에서 IP 주소를 검색하는 생성자 매개값으로 InetSocketAddress 제공
- 기본 생성자로 Socket을 생성한 후 connect() 메소드로 연결 요청 가능

입출력 스트림으로 데이터 주고 받기
- 클라이언트가 연결 요청(connect() )을 하고 서버가 연결 수락(accept())했다면, 양쪽의 Socket 객체로부터 각각 InputStream과 OutputStream을 얻을 수 있다.
- 상대방에게 데이터를 보낼 때에는 보낼 데이터를 byte[ ] 배열로 생성하고, 이것을 매개값으로 해서 OutputStream의 write() 메소드를 호출
- 문자열을 좀 더 간편하게 보내고 싶다면 보조 스트림인 DataOutputStream을 연결해서 사용
- 데이터를 받기 위해서는 받은 데이터를 저장할 byte[ ] 배열을 하나 생성하고, 이것을 매개값으로 해서 InputStream의 read() 메소드를 호출 
- read() 메소드는 읽은 데이터를 byte[ ] 배열에 저장하고 읽은 바이트 수를 리턴
- 문자열을 좀 더 간편하게 받고 싶다면 보조 스트림인 DataInputStream을 연결해서 사용


## 7일차 예제

[CliendExample](https://github.com/Leesanghun99/24_HRD_JAVA/blob/6513999f28a2647ba652b3b3bdb17a34bbbed944/ClientExample.java)

[ConsolChatServer](https://github.com/Leesanghun99/24_HRD_JAVA/blob/6513999f28a2647ba652b3b3bdb17a34bbbed944/ConsolChatServer.java)

[EchoClient](https://github.com/Leesanghun99/24_HRD_JAVA/blob/6513999f28a2647ba652b3b3bdb17a34bbbed944/EchoClient.java)

[EchoServer](https://github.com/Leesanghun99/24_HRD_JAVA/blob/6513999f28a2647ba652b3b3bdb17a34bbbed944/EchoServer.java)

[FileCopyAndConsoleOut](https://github.com/Leesanghun99/24_HRD_JAVA/blob/6513999f28a2647ba652b3b3bdb17a34bbbed944/FileCopyAndConsoleOut.java)

[FileExample](https://github.com/Leesanghun99/24_HRD_JAVA/blob/6513999f28a2647ba652b3b3bdb17a34bbbed944/FileExample.java)

[FileOut](https://github.com/Leesanghun99/24_HRD_JAVA/blob/6513999f28a2647ba652b3b3bdb17a34bbbed944/FileOut.java)

[InetAddressExam](https://github.com/Leesanghun99/24_HRD_JAVA/blob/6513999f28a2647ba652b3b3bdb17a34bbbed944/InetAddressExam.java)

[InputStreamTest](https://github.com/Leesanghun99/24_HRD_JAVA/blob/6513999f28a2647ba652b3b3bdb17a34bbbed944/InputStreamTest.java)

[ServerExample](https://github.com/Leesanghun99/24_HRD_JAVA/blob/6513999f28a2647ba652b3b3bdb17a34bbbed944/ServerExample.java)



# 자바 08


24.08.16


컬렉션 프레임워크
- 널리 알려진 자료구조를 바탕으로 객체들을 효율적으로 추가, 삭제, 검색할 수 있도록 관련 인터페이스와 클래스들을 포함시켜 놓은 java.util 패키지
- 주요 인터페이스: List, Set, Map

List 컬렉션
- 객체를 인덱스로 관리하기 때문에 객체를 저장하면 인덱스가 부여되고 인덱스로 객체를 검색, 삭제할 수 있는 기능을 제공

ArrayList
- ArrayList에 객체를 추가하면 내부 배열에 객체가 저장되고 제한 없이 객체를 추가할 수 있음
- 객체의 번지를 저장. 동일한 객체를 중복 저장 시 동일한 번지가 저장. null 저장 가능
- ArrayList 컬렉션에 객체를 추가 시 인덱스 0번부터 차례대로 저장
- 특정 인덱스의 객체를 제거하거나 삽입하면 전체가 앞/뒤로 1씩 당겨지거나 밀림
- 빈번한 객체 삭제와 삽입이 일어나는 곳에선 바람직하지 않음

Vector
- 동기화된 메소드로 구성되어 있어 멀티 스레드가 동시에 Vector() 메소드를 실행할 수 없음 
- 멀티 스레드 환경에서는 안전하게 객체를 추가 또는 삭제할 수 있음

LinkedList
- 인접 객체를 체인처럼 연결해서 관리. 객체 삭제와 삽입이 빈번한 곳에서 ArrayList보다 유리

Set 컬렉션
- Set 컬렉션은 저장 순서가 유지되지 않음
- 객체를 중복해서 저장할 수 없고, 하나의 null만 저장할 수 있음(수학의 집합 개념) 

HashSet
- 동등 객체를 중복 저장하지 않음
- 다른 객체라도 hashCode() 메소드의 리턴값이 같고, equals() 메소드가 true를 리턴하면 동일한 객체라고 판단하고 중복 저장하지 않음
- iterator() 메소드: 반복자를 얻어 Set 컬렉션의 객체를 하나씩 가져옴

Map 컬렉션
- 키와 값으로 구성된 엔트리 객체를 저장
- 키는 중복 저장할 수 없지만 값은 중복 저장할 수 있음. 기존에 저장된 키와 동일한 키로 값을 저장하면 새로운 값으로 대치

HashMap
- 키로 사용할 객체가 hashCode() 메소드의 리턴값이 같고 equals() 메소드가 true를 리턴할 경우 동일 키로 보고 중복 저장을 허용하지 않음

Hashtable
- 동기화된 메소드로 구성되어 있어 멀티 스레드가 동시에 Hashtable의 메소드들을 실행 불가
- 멀티 스레드 환경에서도 안전하게 객체를 추가, 삭제할 수 있다. 

Properties
- Properties는 Hashtable의 자식 클래스. 키와 값을 String 타입으로 제한한 컬렉션
- 주로 확장자가 .properties인 프로퍼티 파일을 읽을 때 사용
- 프로퍼티 파일은 키와 값이 = 기호로 연결된 텍스트 파일(ISO 8859-1 문자셋, 한글은 \u+유니코드)
- Properties 객체를 생성하고, load() 메소드로 프로퍼티 파일의 내용을 메모리로 로드

TreeSet
- 이진 트리를 기반으로 한 Set 컬렉션
- 여러 개의 노드가 트리 형태로 연결된 구조. 루트 노드에서 시작해 각 노드에 최대 2개의 노드를 연결할 수 있음
- TreeSet에 객체를 저장하면 부모 노드의 객체와 비교해서 낮은 것은 왼쪽 자식 노드에, 높은 것은 오른쪽 자식 노드에 저장

TreeSet 컬렉션을 생성하는 방법
- Set 타입 변수에 대입해도 되지만 TreeSet 타입으로 대입한 이유는 검색 관련 메소드가 TreeSet에만 정의되어 있기 때문

TreeMap
- 이진 트리를 기반으로 한 Map 컬렉션. 키와 값이 저장된 엔트리 저장
- 부모 키 값과 비교해서 낮은 것은 왼쪽, 높은 것은 오른쪽 자식 노드에 Entry 객체를 저장

Comparable과 Comparator
- TreeSet에 저장되는 객체와 TreeMap에 저장되는 키 객체를 정렬
- Comparable 인터페이스에는 compareTo() 메소드가 정의. 사용자 정의 클래스에서 이 메소드를 재정의해서 비교 결과를 정수 값으로 리턴
- 비교 기능이 없는 Comparable 비구현 객체를 저장하려면 비교자 Comparator를 제공
- 비교자는 compare() 메소드를 재정의해서 비교 결과를 정수 값으로 리턴

후입선출과 선입선출
- 후입선출(LIFO): 나중에 넣은 객체가 먼저 빠져나가는 구조 
- 선입선출(FIFO): 먼저 넣은 객체가 먼저 빠져나가는 구조
- 컬렉션 프레임워크는 LIFO 자료구조를 제공하는 스택 클래스와 FIFO 자료구조를 제공하는 큐 인터페이스를 제공

Stack
- Stack 클래스: LIFO 자료구조를 구현한 클래스

Queue
- Queue 인터페이스: FIFO 자료구조에서 사용되는 메소드를 정의
- LinkedList: Queue 인터페이스를 구현한 대표적인 클래스

동기화된 컬렉션
- 동기화된 메소드로 구성된 Vector와 Hashtable는 멀티 스레드 환경에서 안전하게 요소를 처리
- Collections의 synchronizedXXX() 메소드: ArrayList, HashSet, HashMap 등 비동기화된 메소드를 동기화된 메소드로 래핑

수정할 수 없는 컬렉션
- 요소를 추가, 삭제할 수 없는 컬렉션. 컬렉션 생성 시 저장된 요소를 변경하고 싶지 않을 때 유용
- List, Set, Map 인터페이스의 정적 메소드인 of()로 생성 
- List, Set, Map 인터페이스의 정적 메소드인 copyOf()을 이용해 기존 컬렉션을 복사
- 배열로부터 수정할 수 없는 List 컬렉션을 만듦


## 8일차 예제


[ConsolChatClient](https://github.com/Leesanghun99/24_HRD_JAVA/blob/4d7ca6b07ca2aafc46a04d1654b90e0c809352d5/ConsolChatClient.java)

[ListExample](https://github.com/Leesanghun99/24_HRD_JAVA/blob/4d7ca6b07ca2aafc46a04d1654b90e0c809352d5/ListExample.java)

[MultiClient](https://github.com/Leesanghun99/24_HRD_JAVA/blob/4d7ca6b07ca2aafc46a04d1654b90e0c809352d5/MultiClient.java)

[MultiServer](https://github.com/Leesanghun99/24_HRD_JAVA/blob/4d7ca6b07ca2aafc46a04d1654b90e0c809352d5/MultiServer.java)

[Product](https://github.com/Leesanghun99/24_HRD_JAVA/blob/4d7ca6b07ca2aafc46a04d1654b90e0c809352d5/Product.java)

[ProductClient](https://github.com/Leesanghun99/24_HRD_JAVA/blob/4d7ca6b07ca2aafc46a04d1654b90e0c809352d5/ProductClient.java)

[ProductServer](https://github.com/Leesanghun99/24_HRD_JAVA/blob/4d7ca6b07ca2aafc46a04d1654b90e0c809352d5/ProductServer.java)


# 자바 10



## 10일차 예제


[Board](https://github.com/Leesanghun99/24_HRD_JAVA/blob/efdd54c3a95d2b33853b6fd9e0358bf4e677ebca/Board.java)

[BoardExample](https://github.com/Leesanghun99/24_HRD_JAVA/blob/efdd54c3a95d2b33853b6fd9e0358bf4e677ebca/BoardExample.java)

[ConnectDB](https://github.com/Leesanghun99/24_HRD_JAVA/blob/efdd54c3a95d2b33853b6fd9e0358bf4e677ebca/ConnectDB.java)

[ConnectDBTest](https://github.com/Leesanghun99/24_HRD_JAVA/blob/efdd54c3a95d2b33853b6fd9e0358bf4e677ebca/ConnectDBTest.java)

[DataModel](https://github.com/Leesanghun99/24_HRD_JAVA/blob/efdd54c3a95d2b33853b6fd9e0358bf4e677ebca/DataModel.java)











