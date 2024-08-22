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


# DAY 02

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











