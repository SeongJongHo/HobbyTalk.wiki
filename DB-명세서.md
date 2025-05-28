# 데이터베이스 스키마

이 문서는 HobbyTalk 서비스의 주요 도메인 테이블을 생성하는 SQL 스크립트 및 ERD 입니다.

---
- ERD

![hobbyErd](https://github.com/user-attachments/assets/aa45b374-23fb-420b-a6e8-60563237b4a6)


## 1. `users` 테이블

사용자 기본 정보(닉네임·휴대폰·아이디·비밀번호 등)를 저장합니다.

```sql
CREATE TABLE IF NOT EXISTS users (
  id INT PRIMARY KEY AUTO_INCREMENT,
  nickname VARCHAR(255) NOT NULL COMMENT '닉네임',
  phone_number VARCHAR(255) NOT NULL COMMENT '핸드폰 번호' UNIQUE,
  password VARCHAR(255) NOT NULL COMMENT '비밀번호',
  username VARCHAR(255) NOT NULL COMMENT '유저 아이디' UNIQUE,
  profile_image VARCHAR(255) COMMENT '프로필 이미지',
  is_deleted INT NOT NULL DEFAULT 0 COMMENT '삭제 여부',
  deleted_time TIMESTAMP NULL COMMENT '삭제 날짜',
  created_time TIMESTAMP NOT NULL DEFAULT NOW() COMMENT '생성 날짜'
);
```

---

## 2. `auth_users` 테이블

Refresh Token 관리를 위해 사용자별 토큰을 저장합니다.

```sql
CREATE TABLE IF NOT EXISTS auth_users (
  id INT PRIMARY KEY AUTO_INCREMENT,
  user_id INT UNIQUE NOT NULL COMMENT '자기자신의 id',
  refresh_token VARCHAR(255) NOT NULL COMMENT '리프레시 토큰',
  is_deleted INT NOT NULL DEFAULT 0 COMMENT '삭제 여부',
  deleted_time TIMESTAMP NULL COMMENT '삭제 날짜',
  created_time TIMESTAMP NOT NULL DEFAULT NOW() COMMENT '생성 날짜'
);
```

---

## 3. `friends` 테이블

친구 관계(상호 관계)를 저장합니다.

```sql
CREATE TABLE IF NOT EXISTS friends (
  user_id INT NOT NULL COMMENT '자기자신의 id',
  friend_id INT NOT NULL COMMENT '친구유저 id',
  status INT NOT NULL DEFAULT 0 COMMENT '1: 친구, 2: 차단',
  is_deleted INT NOT NULL DEFAULT 0 COMMENT '삭제 여부',
  deleted_time TIMESTAMP NULL COMMENT '삭제 날짜',
  created_time TIMESTAMP NOT NULL DEFAULT NOW() COMMENT '생성 날짜',
  updated_time TIMESTAMP NOT NULL DEFAULT NOW() COMMENT '수정 날짜',
  PRIMARY KEY (user_id, friend_id)
);
```

---

## 4. `friendship_requests` 테이블

친구 신청 내역을 저장합니다.

```sql
CREATE TABLE IF NOT EXISTS friendship_requests (
  id INT PRIMARY KEY AUTO_INCREMENT,
  to_user_id INT NOT NULL COMMENT '친구신청 받은 유저 id',
  from_user_id INT NOT NULL COMMENT '친구신청 보낸 유저 id',
  status INT NOT NULL DEFAULT 0 COMMENT '0: 대기, 1: 수락',
  is_deleted INT NOT NULL DEFAULT 0 COMMENT '삭제 여부',
  deleted_time TIMESTAMP NULL COMMENT '삭제 날짜',
  created_time TIMESTAMP NOT NULL DEFAULT NOW() COMMENT '생성 날짜'
);
```

---

## 5. `user_notification_settings` 테이블

사용자별 알림 설정(채팅·친구요청·입장신청 등)을 저장합니다.

```sql
CREATE TABLE IF NOT EXISTS user_notification_settings (
  user_id INT PRIMARY KEY NOT NULL COMMENT '유저 id',
  chat INT NOT NULL DEFAULT 1 COMMENT '채팅 알림 설정 여부',
  friendship INT NOT NULL DEFAULT 1 COMMENT '친구신청 알림 설정 여부',
  chat_room_membership_request INT NOT NULL DEFAULT 1 COMMENT '채팅방 입장 신청 알림 설정 여부',
  is_deleted INT NOT NULL DEFAULT 0 COMMENT '삭제 여부',
  deleted_time TIMESTAMP NULL COMMENT '삭제 날짜'
);
```

---

## 6. `hobby_categories` 테이블

취미·동아리 카테고리 정보를 계층 구조로 저장합니다.

```sql
CREATE TABLE IF NOT EXISTS hobby_categories (
  id INT PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(255) NOT NULL COMMENT '카테고리 명' UNIQUE,
  parent_id INT COMMENT '부모 카테고리 id',
  is_deleted INT NOT NULL DEFAULT 0 COMMENT '삭제 여부',
  deleted_time TIMESTAMP NULL COMMENT '삭제 날짜',
  created_time TIMESTAMP NOT NULL DEFAULT NOW() COMMENT '생성 날짜'
);
```

---

## 7. `open_chat_rooms` 테이블

오픈채팅방 메타데이터(제목·공지·관리자·용량 등)를 저장합니다.

```sql
CREATE TABLE IF NOT EXISTS open_chat_rooms (
  id INT PRIMARY KEY AUTO_INCREMENT,
  title VARCHAR(255) NOT NULL COMMENT '오픈채팅방 제목',
  notice VARCHAR(255) COMMENT '오픈채팅방 공지',
  manager_id INT NOT NULL COMMENT '방장 id',
  category_id INT NOT NULL COMMENT '카테고리 id',
  maximum_capacity INT NOT NULL COMMENT '최대 참여 가능 인원',
  current_attendance INT NOT NULL DEFAULT 1 COMMENT '현재 참여 인원',
  password VARCHAR(255) NULL COMMENT '비밀번호',
  is_deleted INT NOT NULL DEFAULT 0 COMMENT '삭제 여부',
  deleted_time TIMESTAMP NULL COMMENT '삭제 날짜',
  created_time TIMESTAMP NOT NULL DEFAULT NOW() COMMENT '생성 날짜',
  UNIQUE (manager_id, title)
);
```

---

## 8. `open_chat_room_users` 테이블

채팅방 참가자 정보를 저장합니다.

```sql
CREATE TABLE IF NOT EXISTS open_chat_room_users (
  user_id INT NOT NULL COMMENT '유저 id',
  open_chat_room_id INT NOT NULL COMMENT '채팅방 id',
  last_exit_time TIMESTAMP NOT NULL DEFAULT NOW() COMMENT '최종 퇴장 시간',
  is_deleted INT NOT NULL DEFAULT 0 COMMENT '삭제 여부',
  deleted_time TIMESTAMP NULL COMMENT '삭제 날짜',
  created_time TIMESTAMP NOT NULL DEFAULT NOW() COMMENT '생성 날짜',
  PRIMARY KEY (user_id, open_chat_room_id)
);
```

---

## 9. `open_chats` 테이블

채팅 메시지를 영속적으로 저장합니다.

```sql
CREATE TABLE IF NOT EXISTS open_chats (
  id INT PRIMARY KEY AUTO_INCREMENT,
  sender_id INT NOT NULL COMMENT '전송자 id',
  open_chat_room_id INT NOT NULL COMMENT '채팅방 id',
  snowflake_id VARCHAR(255) NOT NULL COMMENT '스노우플레이크 ID',
  message VARCHAR(255) NOT NULL COMMENT '메시지 본문',
  type INT NOT NULL COMMENT '채팅 타입',
  is_deleted INT NOT NULL DEFAULT 0 COMMENT '삭제 여부',
  deleted_time TIMESTAMP NULL COMMENT '삭제 날짜',
  created_time TIMESTAMP NOT NULL DEFAULT NOW() COMMENT '생성 날짜',
  UNIQUE KEY uq_snowflake_id (snowflake_id)
);
```

---

## 10. `open_chat_room_membership_requests` 테이블

채팅방 입장 신청 내역을 저장합니다.

```sql
CREATE TABLE IF NOT EXISTS open_chat_room_membership_requests (
  id INT PRIMARY KEY AUTO_INCREMENT,
  requester_id INT NOT NULL COMMENT '신청자 id',
  open_chat_room_id INT NOT NULL COMMENT '채팅방 id',
  message VARCHAR(255) NOT NULL COMMENT '신청 메시지',
  status INT NOT NULL DEFAULT 1 COMMENT '1: 신청, 2: 승인, 3: 거부',
  is_deleted INT NOT NULL DEFAULT 0 COMMENT '삭제 여부',
  deleted_time TIMESTAMP NULL COMMENT '삭제 날짜',
  created_time TIMESTAMP NOT NULL DEFAULT NOW() COMMENT '생성 날짜'
);
```