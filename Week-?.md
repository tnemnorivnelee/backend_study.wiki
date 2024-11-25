# nohup(no hangup)

## 정의
- 리눅스/유닉스 명령어
- 사용자가 로그아웃하거나 세션이 종료되어도 실행 중인 프로세스를 계속 실행하도록 한다.

## 사용 목적
- 장시간 실행되는 프로세스를 백그라운드에서 실행할 때 사용
- 일반적으로 로그아웃 후에도 서버가 동작하도록 하기 위해 사용
- ex) `nohup java -jar demo-0.0.1-SNAPSHOT.jar &`
- ex) nohup java -jar 빌드된파일명.jar &(백그라운드에서 실행)


# EC2(Elastic Compute Cloud)

## 정의
- AWS에서 제공하는 클라우드 기반의 가상 서버(인스턴스)

## 사용 목적
- 앱을 실행할 컴퓨팅 리소스를 제공하며, 온프레미스 서버 없이도 클라우드 상에서 가상 머신을 생성, 실행
- 온프레미스 서버란, 기업이 자체적으로 서버를 자체적으로 보유하여 직접 설치 및 운영하는 방식을 의미

## 사용 사례
- `.jar` 파일을 실행하는 애플리케니션 서버 배포
- 웹 서버, API 서버 등 다양한 역할 수행

## 관련 기술
- 리눅스/우분투 OS와 함께 사용
- EC2에 `nohup` 명령으로 애플리케이션 서버를 실행

# RDS(Relational Database Service)

## 정의
- AWS에서 제공하는 관리형 관계형 DB 서비스

## 사용 목적
- DB 서버의 설치, 설정, 백업, 유지보수 등의 작업을 자동화하여 애플리케이션에서 DB를 쉽게 사용 가능

## 지원 가능한 DB 엔진
- MYSQL
- PostgreSQL
- MariaDB
- Oracle
- Microsoft SQL Server
- ...

## 사용 사례
- EC2에서 실행되는 애플리케이션의 데이터 저장소로 사용

# jar 파일

## 정의
- Java 애플리케이션을 패키징한 파일 형식
- Java Archive의 약자

## 사용 목적
- Java 프로그램(ex: Spring Boot Application)을 실행 가능한 형태로 배포하기 위해 사용

## 실행 방법
- JRE(Java Runtime Environment) 또는 JDK(Java Delevoplemt Kit)를 사용하여 실행

# nohup, EC2, RDS, jar 관계
1. 개발된 애플리케이션과 RDS 연결
    1. application.yml 에 RDS 연결 설정
2. EC2에 배포
    1. EC2에서 애플리케이션 `git clone`
    2. 서버 내에서 애플리케이션 `build`
3. 빌드된 jar 파일 백그라운드 실행
    1. `nohup` 명령어를 통해 빌드된 jar 파일을 백그라운드에서 유지되도록 설정

