# 객체 지향프로그래밍 기초
## 자바01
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



[사칙연산](https://github.com/Leesanghun99/24_HRD_JAVA/commit/3cc6af58a8505390ed7d3ec4f5a9291c0f671b1f)


[만 나이 계산](https://github.com/Leesanghun99/24_HRD_JAVA/blob/main/%EB%A7%8C%EB%82%98%EC%9D%B4%20%EA%B3%84%EC%82%B0)


## 자바 02
