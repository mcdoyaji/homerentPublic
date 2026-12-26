# DATABASE.md — DB 생성 및 테이블 복원

`loveHome-Rent`의 데이터베이스(`home_rent`)를 생성하고 테이블 구조·초기 데이터를 복원하는 방법을 정리합니다.

---

## 1. 복원용 SQL 파일

- **경로:** `src/main/resources/home_rent.sql`
- **출처:** Navicat Premium으로 MySQL 5.7에서 덤프 (2020-06-05)
- **특징:** `SET NAMES utf8mb4`, `SET FOREIGN_KEY_CHECKS = 0` … `= 1` 로 정상 종료되는 전체 덤프

### 1-1. 포함된 테이블 (12개)
모두 `DROP TABLE` + `CREATE TABLE` 구문을 포함합니다.

`t_collect`, `t_contract`, `t_count`, `t_message`, `t_order`, `t_owner`, `t_permission`, `t_rentget`, `t_rentout`, `t_role`, `t_user`, `t_user_role`

### 1-2. 데이터(INSERT) 현황 — 86건, 7개 테이블에만 존재

| 테이블 | INSERT 건수 |
|--------|------------|
| `t_rentget` | 31 |
| `t_rentout` | 15 |
| `t_owner` | 14 |
| `t_message` | 11 |
| `t_user` | 9 |
| `t_count` | 5 |
| `t_role` | 1 |
| `t_collect`, `t_contract`, `t_order`, `t_permission`, `t_user_role` | 0 (구조만, 데이터 없음) |

---

## 2. 복원 절차

### ⚠️ 사전 주의
`home_rent.sql`에는 **`CREATE DATABASE` / `USE` 구문이 없습니다.** 따라서 **DB를 먼저 직접 생성**한 뒤 임포트해야 합니다.

### 방법 A. MySQL CLI

```bash
# 1) 데이터베이스 생성
mysql -u root -p -e "CREATE DATABASE home_rent CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;"

# 2) 스키마 + 데이터 임포트 (DB를 지정해서 실행)
mysql -u root -p home_rent < src/main/resources/home_rent.sql
```

### 방법 B. Navicat / GUI 도구
1. MySQL에 접속 → `home_rent` 데이터베이스 생성 (문자셋 `utf8mb4`, 콜레이션 `utf8mb4_general_ci`)
2. `home_rent` DB 선택 → 쿼리 실행 창에서 `src/main/resources/home_rent.sql` 열어 실행
   (또는 "SQL 파일 실행" 기능으로 임포트)

### 방법 C. MySQL Workbench
1. `home_rent` 스키마 생성
2. `Server → Data Import` 또는 `File → Run SQL Script`로 `home_rent.sql` 실행

---

## 3. 애플리케이션 설정 연결

`src/main/resources/application.yml`의 datasource가 위 스키마와 일치해야 합니다.

```yaml
spring:
  datasource:
    driver-class-name: com.mysql.jdbc.Driver
    url: jdbc:mysql://localhost:3306/home_rent?serverTimezone=Asia/Shanghai&characterEncoding=utf8&useSSL=false&allowMultiQueries=true
    username: root
    password: root
```

- 스키마명: `home_rent`
- 기본 접속 정보: `localhost:3306`, `root/root` (로컬 개발 기본값)
- 필요 시 위 `username` / `password`를 본인 환경에 맞게 수정합니다.

---

## 4. 복원 검증

임포트 후 아래 쿼리로 테이블/데이터 개수를 확인합니다.

```sql
-- 테이블 12개 확인
SHOW TABLES;

-- 테이블별 로우 수 확인 (데이터가 있는 7개 테이블)
SELECT 't_user'    AS tbl, COUNT(*) AS cnt FROM t_user
UNION ALL SELECT 't_rentout', COUNT(*) FROM t_rentout
UNION ALL SELECT 't_rentget', COUNT(*) FROM t_rentget
UNION ALL SELECT 't_message', COUNT(*) FROM t_message
UNION ALL SELECT 't_owner',   COUNT(*) FROM t_owner
UNION ALL SELECT 't_count',   COUNT(*) FROM t_count
UNION ALL SELECT 't_role',    COUNT(*) FROM t_role;
```

기대값(대략): `t_user` 9, `t_rentout` 15, `t_rentget` 31, `t_message` 11, `t_owner` 14, `t_count` 5, `t_role` 1.

---

## 5. 참고 사항

- **데이터 없는 테이블:** `t_collect`, `t_contract`, `t_order`, `t_permission`, `t_user_role` 은 구조만 복원됩니다(초기 데이터 없음).
- **로그인 계정(초기 데이터 기준):** admin/admin, 123456/123456(임대인), 123132/123456(사용자) — `README.md` 기준.
- **재실행 주의:** 파일에 `DROP TABLE IF EXISTS`가 포함되어 있어 재실행 시 기존 테이블이 삭제되고 다시 생성됩니다. 운영/보존 데이터가 있는 DB에는 실행하지 마세요.
- **DB 스키마 상세**는 [ARCHITECTURE.md](./ARCHITECTURE.md) 5장(데이터 모델) 참고.
