# 온디바이스 AI GUI 구현
# DAY01

24.08.21


1. 자바 개발도구설치 - JDK(JAVA SE)
2. 안드로이드 SDK 설치(JAVA EE)
3. 에뮬레이터 설치

Android 스튜디오는 Google에서 빌드하고 배포하는 Android 앱 개발용 공식 통합 개발 환경(IDE)이다

IDE에는 소프트웨어 개발자가 소프트웨어(이 경우 Android 플랫폼용 앱)를 설계, 빌드, 실행, 테스트할 수 있는 도구가 포함되어 있다.

Android 스튜디오는 IntelliJ IDEA에 기반하며 Android 플랫폼에 맞게 특별히 수정된 Android 플러그인이 사전 설치되어 있다.

activity_main.xml: 앱의 레이아웃 즉 화면 구성을 담당하는 파일
MainActivity.java: xml 에 배치된 위젯들의 기능을 구현하는 파일

오버로딩: 같은 이름의 메소드를 매개변수의 타입이나 개수를 다르게 하여 여러 번 정의하는 것을 의미한다.
오버라이딩:  상속받은 메소드의 내용을 자식 클래스에서 변경하는 것을 의미한다.

< /> 태그인데 태그는 열면(열린태그) 닫는다(닫힌태그)

xmlns(xml namespace) : xmlns:<name>=<'url'> (디폴트로 저장된 이름을 사용하는것이 좋다.)

activity_main.xml 저장위치는 res > layout 폴더
MainActivity.java 저장위치는 java > myaplication 폴더


## DAY01 예제

[MyApplication](https://github.com/Leesanghun99/24_HRD_JAVA/blob/b6c5a574d7430dc9c406d82c79096043e868c340/MyApplication.zip)

[MyApplication2](https://github.com/Leesanghun99/24_HRD_JAVA/blob/b6c5a574d7430dc9c406d82c79096043e868c340/MyApplication2.zip)



# DAY02

24.08.22



< />태그인데 태그는 열면(열린태그) 닫는다(닫힌태그)

xmlns(xml namespace) = xmlns:<name>=<"url">
activity_main.xml 저장위치는 res > layout 폴더
MainActivity.java 저장위치는


<LinearLayout 을 쓸때는 android:orientation="vertical" 를 써야한다.

클래스란?
클래스는 프로그램에서 사용될 객체의 틀을 정의하며, 객체를 생성하기 위한 설계도 역할

인터페이스(interface)란?
자식 클래스가 여러 부모 클래스를 상속받을 수 있다면, 다양한 동작을 수행할 수 있다는 장점을 가지게 될 것이다.
하지만 클래스를 이용하여 다중 상속을 할 경우 메소드 출처의 모호성 등 여러 가지 문제가 발생할 수 있어 자바에서는 클래스를 통한 다중 상속은 지원하지 않는다.

메소드(method)란?
(함수의 한 종류)어떠한 문제를 처리하기 위한 방법을 소스 코드로 묶어놓고 필요(호출)에 따라 동작하는 기능 정도로 생각할 수 있다.(다른 언어에서는 함수(function)으로 불린다.)

Button : 이벤트 발생-> 메세지 전송 또는 화면 전환등 어떤 동작을 구현한다 -> 리스너
Listense라는 이름의 인터페이스를 제공
Button을 생성한 후에 onClickListener을 구현하고 각 이벤트처리 
button.setOnClickListener(new View.OnClickListener( )){ }

함수/메소드
클래스/인터페이스
선언/정의/호출
변수/함수

## DAY02 예제




# DAY03

24.08.23


new 는 무엇인가?
-new 연산자는 객체를 Heap이라는 메모리 영역에 메모리 공간을 할당해주고 메모리주소를 반환한 후 생성자를 실행시켜준다

자바에서 객체가 아닌것은?
-원시 데이터타입(primitive type)이다.

로그(log)클래스
-로그는 시스템 로그와 개발자가 디버깅을 하기위한 로그가 주를 이룬다.

클래스를 구성하는 것들은?
멤버변수(필드)
-필드는 다른 말로 멤버변수나 전역변수라고 불린다. 변수라는 말처럼 필드는 어떠한(객체) 데이터를 저장하기 위한 역할을 담당한다.
멤버변수(메소드)
- 특정한 일을 수행하는 행위이다. 멤버필드들의 값을 가지고 작업을 수행할 수도 있으며 메서드도 static 메서드(클래스 메서드)와 instance 메서드라는 두가지 종류가 있다. static 메서드는 메서드를 가지는 객체를 생성하지 않아도 사용 가능하다. instance 메서드는 객체를 생성해야만 사용 가능하다. (처리기능, 순간적)

static이라는 키워드가 붙으면?
- 메모리에 고정적으로 할당된다.
- 객체 생성 없이 사용할 수 있다.
- 프로그램이 시작되면 메모리의 static 영역에 적재되고, 프로그램이 종료될 때 해제된다.
- Static 메서드 내에서는 인스턴스 변수를 사용할 수 없다.

콜백함수란?
- 피호출자(Callee)가 호출자(Caller)를 다시 호출하는 것
- 비동기적 처리를 하기 위한 디자인 패턴의 종류

4가지 상태: 실행(active), 일시정지(pause), 정지(stop), 불실행(Inactive)
--> onCreat(), onStart(), onRestart, onResume(), onPause, onStop, onDestrory()

-과제
EditView로 입력받은 값을 제곱하여 TextView로 출력하세요..... ㅠㅠ



## DAY03 예제




# DAY04


*액티비티 전환
Intent클래스
// 인텐트 객체 생성
Intent intent = new Intent(FirstScreen.this, SeccondScreen.class);
//새로운 화면 생성요청
startActivity(intent);

int a = 10;

manifests -> AndroidManifest 파일에 만들어놓은 엑티비티 파일들이 들어가있어야한다.

바로가기: Intent.FLAG_ACTIVITY_CLEAR_TOP

데이터전달: putExtra("key", value);

*Application class
- 모든 Activity들은 Application에 언제나 접근 가능
  공통된 데이터를 여기에 저장, 로그인, db정보, 네트워크 소켓
  android.app.Application Class를 상속받아서 사용한다.
  MyApplication myApplication = (MyApplication) getApplicationContext();
  onCreat(); onLowMemory(); onConfigurationChanged();

Getter, Setter

과제

ID를 입력하고 ID버튼을 누르면 저장된 ID가 subActivity에 출력되게 하시오...
  


## DAY04 예제



# Day05


progressBar
- 불확정 모드: 정확한 수치나 범위를 계산 못하는 경우
- 확정 모드: 진행중인 상황을 정확히 수치로 표현되는 경우

쓰레드(thread): 또 다른 하나의 실행 단위
- 프로세스: 실행 프로그램
- 프로세스안에 쓰레드가 실행된다.

멀티 프로세스와 멀티 쓰레드의 차이는???
- 프로세스는 독립된 메모리 공간을 할당받는다.
- 쓰레드는 스택영역만 다른 공간으로 할당 받고 나머지 영역은 공유한다.
- 공유자원에 동시에 접근하면 문제가 발생된다.


## Day05 예제
 







