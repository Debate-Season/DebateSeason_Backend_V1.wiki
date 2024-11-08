# 프로젝트 패키지 구조 가이드

## 📁 기본 구조

### 📦 src/main/java/com/ksb/evolvingchat_s  
┣ 📂 common          (공통 유틸리티)  
┣ 📂 config          (설정 파일)  
┣ 📂 domain          (비즈니스 로직)  
┣ 📂 repository      (데이터 접근 계층)  
┣ 📂 security        (보안 관련)  
┗ 📜 Application.java  

## 📦 주요 패키지 설명

### 📦 common               (공통 상수, 유틸리티, 예외처리)  
┣ 📜 Constants.java      (상수 정의)  
┗ 📂 exception           (커스텀 예외)  


### 📦 config                (각종 설정 파일)  
┣ 📜 MariaDBConfig.java   (DB 설정)  
┣ 📜 WebConfig.java       (웹 설정)  
┗ 📜 WebSocketConfig.java       (웹소켓 설정)  


### 📦 domain               (핵심 비즈니스 로직)  
┣ 📂 auth                (인증 관련  
┗ 📂 chat                (채팅 기능)  
   ┣ 📂 controller       (API 엔드포인트)  
   ┣ 📂 model            (데이터 모델)  
   ┗ 📂 service          (비즈니스 로직)  


### 📦 repository         (데이터베이스 연동)  
┣ 📂 entity              (JPA 엔티티)  
┗ 📜 *Repository.java    (데이터 접근 인터페이스)  


### 📦 security            (보안 관련 기능)  
┣ 📜 Hasher.java        (암호화)  
┗ 📜 JWTProvider.java   (JWT 관리)  

## 🎯 패키지 구조 목표
- 각 패키지는 단일 책임을 갖도록 한다.
- 관련된 기능끼리 모듈화하여 관리할 수 있도록한다.
- 확장성과 유지보수를 고려해 패키지를 생성한다.