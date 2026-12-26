## Java + Spring Boot 기반 주택 임대 관리 시스템 (소스코드 + 데이터베이스 + 9000자 문서) 121

## 1. 시스템 소개
이 프로젝트에는 SSM 버전도 있으며, 사용자·임대인(집주인)·관리자 세 가지 역할로 구분됩니다.

### 1) 사용자:
- 회원가입, 로그인, 매물 목록, 매물 상세, 임대 정보 등록, 구하기 목록, 내 구하기, 임대 신청, 메시지 작성, 내 메시지함, 비밀번호 변경, 개인정보, 임대인 신청

### 2) 임대인(집주인):
- 사용자의 모든 기능, 매물 등록, 내 매물

### 3) 관리자:
- 사용자 관리, 구하기 관리, 매물 관리, 메시지 관리, 임대인 신청 관리, 내 매물 목록, 매물 등록, 내 구하기, 내 메시지함, 데이터 통계, 개인정보, 비밀번호 변경

### 논문 스크린샷
![contents](./picture/picture1.png)

## 2. 사용 기술

백엔드 기술 스택: Spring Boot, MyBatis, MySQL, Maven

프론트엔드 기술 스택: JSP, AJAX

## 3. 환경 소개

기본 환경: IDEA/Eclipse, JDK 1.8, MySQL 5.7 이상, Maven 3.6

모든 프로젝트와 소스코드는 직접 디버깅 및 실행하여 문제없음을 확인했으며, 원격 디버깅 실행도 지원합니다.

## 4. 페이지 스크린샷
### 1) 사용자:
![contents](./picture/picture2.png)
![contents](./picture/picture3.png)
![contents](./picture/picture4.png)
![contents](./picture/picture5.png)
![contents](./picture/picture6.png)
![contents](./picture/picture7.png)
![contents](./picture/picture8.png)
![contents](./picture/picture9.png)
![contents](./picture/picture10.png)
![contents](./picture/picture11.png)
![contents](./picture/picture13.png)
![contents](./picture/picture14.png)
![contents](./picture/picture15.png)
![contents](./picture/picture16.png)
![contents](./picture/picture17.png)
![contents](./picture/picture18.png)
![contents](./picture/picture19.png)
![contents](./picture/picture20.png)
### 2) 임대인(호스트):
![contents](./picture/picture12.png)

### 3) 관리자:
![contents](./picture/picture21.png)
![contents](./picture/picture22.png)
![contents](./picture/picture23.png)
![contents](./picture/picture24.png)
![contents](./picture/picture25.png)
![contents](./picture/picture26.png)


## 5. 접속 주소

로그인 주소: http://localhost:9999/main/toIndex

관리자 계정/비밀번호: admin/admin

임대인 계정/비밀번호: 123456/123456

사용자 계정/비밀번호: 123132/123456

## 6. 배포 방법
1. Navicat 또는 기타 도구를 사용하여 MySQL에 해당 이름의 데이터베이스를 생성하고, 프로젝트의 SQL 파일을 실행합니다.
2. IDEA/Eclipse로 love-Home-Rent 프로젝트를 가져오고, Maven 프로젝트라면 Maven을 선택한 뒤 의존성 다운로드가 완료될 때까지 기다립니다.
3. application.yml의 데이터베이스 설정을 수정하고 백엔드 프로젝트를 실행합니다.

