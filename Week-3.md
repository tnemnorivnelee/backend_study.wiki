# Spring Security

* Authentication(인증)과 Authorization(권한부여)를 주요 기능으로 제공하는 spring 보안 프레임워크.

## 주요 개념
1. Authentication
    * 로그인 할 때 사용자 확인

2. Authorization
    * 사용자가 특정 데이터에 접근하거나 어떤 행위에 대한 권한이 있는지 확인
    * Role 기반으로 접근 제어 
    * 세부적인 권한 부여 설정 가능

3. Filter Based Architecture
    * `Servlet Filter Chain`을 사용하여 보안 적용
    * 각 요청이 서버에 도달하기 전에 미리 가로채어 인증 및 권한 부여를 처리
    
4. SecurityContext
    * 사용자의 인증 정보 객체 보관함?
    * 인증이 성공하면 `Authentication` 객체가 `SecurityContext`에 저장되며, 이 정보는 `SecurityContextHolder`가 관리한다.

5. UserDetailsService
    * `Spring Security`에서 사용자 정보를 얻고자 할 때 사용하는 인터페이스
    * 응답으로 `UserDetails` 객체가 반환되며, 해당 객체에는 사용자 `ID, PW, Authorization` 등의 정보가 포함된다.

6. 비밀번호 암호화
    * `PasswordEncoder` 인터페이스를 활용하여 비밀번호 해시
    * 일반적으로 `BCryptPasswordEncoder` 사용

## 동작 흐름
1. 사용자가 요청을 보냄. 
2. 필터 체인 동작. 
3. 인증 후 SecurityContext에 저장
4. 요청 처리 후 응답

* 동작 흐름 예시
    1. 로그인 또는 리소스 접근 요청
    2. 서버에 요청이 가기 전에 필터 체인이 요청을 사로채어 인증 또는 권한 부여를 수행
    3. 성공적으로 인증되면, 인증 정보를 SecurityContext에 저장
    4. 인증 및 권한 부여가 완료되면, 요청이 실제로 처리되고 서버는 응답을 반환

![로그인 구조](https://yummi-image-1.s3.amazonaws.com/image-11e9ea95-90aa-4905-b6e8-6a6c88ab00f7.jpg)


# Session

* Http 프로토콜은 connectionless와 stateless 특성을 지니므로 서버와의 연결이 발생하고 난 뒤에 끊어진다.
* 서버와의 연결이 끊어지면 상태 정보가 유지되지 않는다.
* 이런 상태 정보를 유지하기 위해 일정 시간 동안 브라우저로부터 들어오는 일련의 요구를 하나의 상태로 보고, 그 상태를 유지시키는 기술이다.
* 쿠키는 클라이언트에 상태 저장 파일을 지니지만, 세션은 웹 서버에 저장되는 쿠키이다.
* 쿠키보다 비교적 보안적으로 우수하다.
* 만료 시점은 클라이언트가 로그아웃을 하거나, 설정 시간동안 반응이 없으면 무효화되어 정확한 시점을 알 수 없다 -> 쿠키 방식보다 보안적으로 우수


## Session 단점
1. 서버에 요청을 보내면 해당 세션id가 존재하는지 계속해서 확인해야하므로 서버 부담 증가
2. 새로운 장치로 로그인하면 또 다른 세션id가 생성되기 때문에 세션 테이블의 데이터가 계속해서 만들어짐 -> 서버 부담 증가

# JWT
> Json Web Token

* JSON 객체를 사용해 정보를 안전하게 전달하기 위한 표준.
* 인증 및 정보 교환 목적으로 사용하며 디지털 서명으로 보호되어 있어 데이터의 무결성을 보장.
* Base64 방식을 이용하여 header, payload, signature 인코딩하여 각각을 `.`으로 연결.

## JWT 장점
* 앱서버 단에서 토큰 값을 비교하여 인증하기 때문에 데이터베이스에 접근할 필요가 없다. -> 서버의 부담 하락.


## 구성방식
`header.payload.signature`

1. header
    * 토큰의 타입과 해싱 알고리즘을 정의
    * 구조 : 키값(kid), 타입(typ), 암호화 알고리즘(alg)

2. payload
    * 본문 데이터 부분
    * 클레임(claim)이라 불리는 사용자의 인증/인가 정보가 담기는 위치
    * 여러 개의 클레임이 담길 수 있음
    * 구조 : 토큰 발급자(iss), 토큰 제목(sub), 토큰 발급 시간(iat), 토큰 만료 시간(exp), 권한(roles)

3. signature
    * header에서 정의한 알고리즘 방식 사용
    * header 와 payload를 조합하여 비밀키로 해시한 값
    * 이를 통해 토큰의 위변조 방지
    * header와 payload는 단순히 인코딩 된 값이기에 복호화가 가능하지만, signature은 서버 측에서 관리하는 비밀키가 유출되지 않는 이상 복호화 불가능
