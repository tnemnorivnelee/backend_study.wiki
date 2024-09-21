# Representational State Transfer API(REST API)
* 리소스의 이름으로 구분하여 해당 리소스의 데이터를 안전하게 교환하기 위해 사용한다.
* 표준 HTTP 프로토콜을 사용하여 GET(조회), POST(생성), PUT(수정), DELETE(삭제) 메소드를 사용할 수 있다.

***

## RESTful API 설계 규칙
1. '/'(슬래시) 는 계층 관계를 나타낸다.
2. URI 마지막 문자로 '/'를 포함시키지 않는다.
3. '-'(하이픈) 은 URI 가독성을 높이기 위해 사용한다.
4. '_'(언더바) 는 URI에 사용하지 않는다.
5. 대문자 사용을 피해야 한다.
6. URI에 파일의 확장자 명을 표기하지 않는다.
7. RESTful URI는 동사가 아닌 명사로 구성하는 것이 좋다.

***

# JavaScript Object Notation(JSON) & eXtensible Markup Language(XML)
* JSON : key-value 쌍으로 이루어진 데이터 객체 방식을 이용하는 텍스트 기반 데이터 포맷 방식.
* XML : Tag를 정의하여 데이터를 저장하고 교환할 수 있는 유연한 구조의 방식.

## JSON vs XML
* JSON 특징
    1. 간결하고 경량화된 데이터 포맷.
    2. 비동기 통신에 적합.
    3. 다양한 프로그래밍 언어에서 해당 포맷 지원.
    4. 계층적인 구조로 인해 데이터 검색, 수정이 용이.

* XML 특징
    1. 데이터 정의를 위한 마크업 언어로, HTML과 유사한 계층적 구조.
    2. 복잡한 데이터 구조를 표현이 가능하기에 대규모 시스템이나 기업 간의 데이터 교환에 용이.

***

# Data Transfer Object(DTO) & Data Access Object(DAO) & Value Object(VO)
* DTO : 데이터의 일관성을 유지하고 정보 보안을 강화하기 위해 사용하는 순수 데이터 전송 객체.
* DAO : 데이터베이스에 접근하여 데이터를 조작하는 데이터 접근 객체.
* VO : DTO와 유사하지만 주로 읽기 전용(setter 미포함)으로 사용되는 경량화된 객체.

***

# Annotation
* 데이터에 주석을 다는 작업.
* 소스 코드가 컴파일되거나 실행될 때 컴파일러 및 다른 프로그램에게 필요한 정보를 전달해 주는 문법 요소.
* 보통 앞에 '@'를 붙여서 사용한다.
* 자바에서 표준, 메타, 사용자 어노테이션이 있다.

## Constructor Annotation
1. @RequiredArgsConstructor : final이나 @NonNull 어노테이션이 붙은 필드 값을 파라미터로 가지는 생성자 어노테이션.
2. @NoArgsConstructor : 파라미터가 없는 경우 사용하는 생성자 어노테이션.
3. @AllArgsConstructor : 모든 필드를 파라미터로 가지는 생성자 어노테이션.

## Controller Annotation
1. @Controller : 주로 MVC 패턴을 따르는 웹 앱에서 사용.
2. @RestController : 주로 RESTful 웹 서비스를 구현하는데 사용.

## ???
1. @MappedSuperclass
    * DB 테이블과 관계 없이 객체의 입장에서 공통 매핑 정보가 필요할 때 사용.
    * 부모 클래스에 선언하고 속성만 상속 받아 사용하는 경우에 사용.

2. @EnableJpaAuditing
    * JPA Auditing 기능은 데이터의 생성 시간, 수정 시간과 같은 자주 사용되는 데이터의 상태, 추적, 검사 등의 작업을 자동으로 처리할 수 있도록 하는 것.
    * 스프링 부트 Main 메서드 클래스에 어노테이션 선언

2. @Transactional
   * 데이터에 대한 작업을 하나의 묶음으로 처리, 수정 후 등록하는 사이에 오류(예외)가 발생하면 처음 상태로 되돌아감.

3. @RequestBody
    * HTTP 요청 body를 파싱하여 자바 객체로 변환하여 메서드의 파라미터로 전달.

4. @ResponseBody
    * 서버에서 클라이언트로 응답 데이터를 보낼 때 자바 객체에서 JSON 과 같은 형식 변환을 위해 사용.




***

# Class??

## ResponseEntity
* HTTP 응답을 처리하기 위한 클래스, HttpEntity를 상속 받고 있으며 builder 형식의 API 제공.
* 응답 상태 코드, 응답 헤더, 응답 바디, 응답 전송 등을 설정하여 유연하게 응답을 제어할 수 있다.

***

# Pagination
* 데이터베이스에서 가져올 수 있는 정보의 양이 무한하지 않기에, 데이터의 양을 페이지 단위로 나누어 가져올 수 있는 기술.
* 각 페이지마다 인덱스가 존재하여 해당 인덱스로 데이터를 조회 가능.

***


# Computer Science(CS)
* 컴퓨터 과학 지식이란 컴퓨터 시스템, 언어, 알고리즘, 자료 구조, 네트워크 등 컴퓨터 공학 분야에서
필수적인 개념과 원리를 이해하기 위해 알아야 할 지식이다.

***

## Computer System
* 컴퓨터는 작동하기 위해서 하드웨어와 소프트웨어 모두 필요하다.

1. Hardware(HW)
    * 하드웨어는 컴퓨터를 구성하는 물리적인 장치들을 뜻한다.
    * CPU, 주기억장치, 보조기억장치, 입력장치, 출력장치 등으로 구성된다.
2. Software(SW)
     * 소프트웨어는 하드웨어를 제어, 통제하기 위해 만들어진 프로그램이다.
     * 대표적으로 운영체제(os)를 이용하여 하드웨어를 통제한다.

***

## Programming Language
* 컴퓨터와 소통하고 명령어를 실행하도록 만들어진 언어이다.
* 대중적인 언어로는 C, Python, Java, Javascript 등이 있다.


***

## Algorithm
* 어떠한 문제를 해결하기 위한 방법을 의미한다.
* 대표적으로 Search, Sort 등이 있다.


***

## Data Structure
* 데이터를 효율적으로 관리하기 위한 구조이다.
* Array, List, Stack, Queue, Tree, Graph ...

***

## Network
여러 컴퓨터가 서로 데이터를 통신하기 위해 연결된 시스템이다.

1. Local Area Network(LAN)
    * 비교적 가까운 거리의 컴퓨터를 서로 연결한다.
    * 일반적으로 홈 네트워크가 LAN 방식이다.
    * 속도나 안정성이 WAN 보다 높다.

2. Wide Area Network(WAN)
    * LAN보다 먼 거리에 있는 컴퓨터를 서로 연결한다.
    * 일반적으로 여러 개의 연결된 LAN으로 구성되어 있다.

3. Protocol
    * 원활한 통신을 위한 네트워크 내 데이터를 주고 받는 규약이다.
    * TCP/IP, HTTP ...

***

## Database(DB)
* 데이터베이스는 여러 사람이 같이 사용하기 위해 체계적으로 저장하고 관리하는 데이터의 집합이다.
여러 데이터베이스 관리 시스템(DBMS)으로 제어할 수 있다.
* SQL 명령어를 사용하여 조작한다.

### Database Management System(DBMS)
* 데이터베이스 관리 시스템은 DB에 대해 관리 및 CRUD 작업을 수행하는 소프트웨어이다.
* 관계형DB(테이블형식), 비관계형DB(테이블형식x)
* MySQL, PostgreSQL, MongoDB....

***


## Object Oriented Programming(OOP)
* 객체를 이용해 프로그램을 구성한다.
* 클래스, 캡슐화, 정보은닉, 추상화, 다형성, 오버로딩, 오버라이딩, 상속 ...






