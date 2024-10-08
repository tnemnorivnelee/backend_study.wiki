# Spring Security

# Session

# JWT
> Json Web Token

JSON 객체를 사용해 정보를 안전하게 전달하기 위한 표준.

인증 및 정보 교환 목적으로 사용하며 디지털 서명으로 보호되어 있어 데이터의 무결성을 보장.

## 구성방식
`header.payload.signature`

1. header
    * 토큰의 타입과 해싱 알고리즘을 정의
    * 구조 : 키값(kid), 타입(typ), 암호화 알고리즘(alg)

2. payload
    * 클레임(claim)이라 불리는 사용자의 인증/인가 정보가 담기는 위치
    * 여러 개의 클레임이 담길 수 있음
    * 구조 : 토큰 발급자(iss), 토큰 제목(sub), 토큰 발급 시간(iat), 토큰 만료 시간(exp), 권한(roles)

3. signature
    * header에서 정의한 알고리즘 방식 사용
    * header 와 payload를 조합하여 비밀키로 해시한 값
    * 이를 통해 토큰의 위변조 방지
    * header와 payload는 단순히 인코딩 된 값이기에 복호화가 가능하지만, signature은 서버 측에서 관리하는 비밀키가 유출되지 않는 이상 복호화 불가능
