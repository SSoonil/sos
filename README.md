# SOS 프로젝트

## 프로젝트 소개

SOS는 Spring MVC 기반으로 제작된 웹 서비스 프로젝트입니다.
회원 관리, 장바구니, 소셜 로그인(구글 OAuth) 기능을 중심으로 구성되어 있으며,
JSP + MyBatis + Spring Framework 구조를 기반으로 동작합니다.

---

# 주요 기능

## 1. 회원 기능

### 회원가입

* 사용자 회원가입 기능 제공
* 아이디 및 사용자 정보 저장
* MyBatis Mapper 기반 DB 연동

### 로그인 / 로그아웃

* 세션(Session) 기반 로그인 처리
* 로그인 상태 유지
* 로그아웃 시 세션 초기화

### 회원정보 수정

* 사용자 정보 수정 기능 제공
* 마이페이지 연동

### 마이페이지

* 사용자 정보 조회
* 장바구니 및 결제 내역 확인 가능

---

## 2. 구글 로그인 기능 (Google OAuth)

### OAuth 기반 소셜 로그인

* Google OAuth 인증 연동
* 구글 계정으로 간편 로그인 가능
* 사용자 인증 후 세션 저장

### 구현 특징

* Spring Controller 기반 OAuth 처리
* 로그인 성공 시 사용자 정보 저장 및 세션 관리
* 일반 로그인과 소셜 로그인 동시 지원

### 관련 파일

```text
SocialController.java
navigation.jsp
head.jsp
root-context.xml
servlet-context.xml
```

---

## 3. 장바구니 기능

### 장바구니 추가

* 상품 또는 강의 데이터를 장바구니에 저장
* 사용자별 장바구니 관리

### 장바구니 조회

* 현재 담긴 상품 목록 확인 가능
* 수량 및 가격 확인 기능

### 장바구니 삭제

* 선택 상품 삭제 가능
* 전체 장바구니 갱신 처리

### 결제 연동

* 장바구니 데이터를 기반으로 결제 페이지 이동
* 결제 완료 후 주문 처리

### 관련 파일

```text
CartController
CartService.java
CartDao.java
CartDao.xml
basket.jsp
payment.jsp
paySuccess.jsp
```

---

# 프로젝트 구조

```text
sos-main
 ┣ java
 ┃ ┗ com.sist.web
 ┃   ┣ controller
 ┃   ┣ service
 ┃   ┣ dao
 ┃   ┣ model
 ┃   ┗ util
 ┣ resources
 ┃ ┗ mapper
 ┣ webapp
 ┃ ┗ WEB-INF
 ┃   ┣ views
 ┃   ┗ config
 ┗ README.md
```

---

# 기술 스택

## Backend

* Java
* Spring MVC
* MyBatis
* JSP / Servlet
* HikariCP

## Frontend

* HTML5
* CSS3
* JavaScript
* jQuery
* Bootstrap

## Database

* Oracle DB

---

# DB 및 환경설정

## 환경설정 파일

```text
WEB-INF/config/env.xml
```

### 설정 항목 예시

```xml
<property name="db.jdbc.url" value="DB_URL" />
<property name="db.username" value="USERNAME" />
<property name="db.password" value="PASSWORD" />
```

---

# 실행 방법

## 1. 프로젝트 Import

* Eclipse 또는 STS(Spring Tool Suite)에서 프로젝트 Import

## 2. 서버 설정

* Apache Tomcat 등록
* 프로젝트를 서버에 추가

## 3. DB 설정

* Oracle DB 생성
* env.xml DB 정보 수정

## 4. 실행

* Tomcat 실행 후 접속

---

# 구현 포인트

* Spring MVC 패턴 기반 Controller/Service/DAO 구조 적용
* MyBatis Mapper를 활용한 DB 연동
* Google OAuth 기반 소셜 로그인 구현
* Session 기반 사용자 인증 처리
* 사용자별 장바구니 데이터 관리
* JSP 기반 화면 구성 및 Bootstrap UI 적용

---

# 향후 개선 예정

* JWT 기반 인증 방식 추가
* Redis 세션 관리
* 결제 API 고도화
* REST API 구조 리팩토링
* React/Vue 프론트엔드 분리

---

# 제작 목적

Spring MVC 기반의 실무형 웹 프로젝트 구조를 학습하고,
회원 관리 및 장바구니, OAuth 로그인 기능을 직접 구현하기 위해 제작된 프로젝트입니다.
