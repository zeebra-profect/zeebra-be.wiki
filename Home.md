# Zeebra Wiki

***
## 도메인별 성능 개선

### 👕상품

#### 성능 테스트 기준
 벤치마킹한 플랫폼인 `크림`의 MAU 가 400만명이기 때문에 30일로 나눈 DAU를 14만명으로 잡고 이의 10%안 1만4천명을 목표 DAU로 잡았습니다.

 피크 타임의 동시 접속자를  `(하루 평균 100명의 사용자) X (6배)` 하여 `600명`을 목표로 잡았습니다.

<img width="868" height="90" alt="image" src="https://github.com/user-attachments/assets/ff62eae1-c569-4077-93ac-e52440e8315c" />

  출처 : https://fashionbiz.co.kr/article/221474

***
#### 상품 성능 개선

- [[PostgreSQL 의 Full-Text-Search 를 이용한 상품 검색 | PostgreSQL-의-Full-Text-Search-를-이용한-상품-검색]]
- [[ElasticSearch 를 이용한 상품 검색 | ElasticSearch-를-이용한-상품-검색]]


*** 
#### 채팅 서비스 구현 및 고도화
<html><head></head><body><h1>실시간 채팅 서비스 구현 및 성능 개선</h1>
<blockquote>
<p>Spring Boot + WebSocket(SockJS + STOMP) 기반 실시간 채팅 서비스를 구현하고,
JUnit 테스트 → 부하 테스트 → 병목 분석 → 코드/인프라 개선까지 수행한 전 과정 기록</p>
</blockquote>
<hr>
<h2>📌 목차</h2>
<ol>
<li><a href="https://claude.ai/chat/5f69f8da-20f3-487b-b307-79a4b2683b6b#1-%EC%B1%84%ED%8C%85-%EB%8F%84%EB%A9%94%EC%9D%B8-%EC%84%A4%EA%B3%84-erd">채팅 도메인 설계 (ERD)</a></li>
<li><a href="https://claude.ai/chat/5f69f8da-20f3-487b-b307-79a4b2683b6b#2-junit-%EB%8B%A8%EC%9C%84%ED%86%B5%ED%95%A9-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%9E%91%EC%84%B1">JUnit 단위/통합 테스트 작성</a></li>
<li><a href="https://claude.ai/chat/5f69f8da-20f3-487b-b307-79a4b2683b6b#3-websocket-%EB%8C%80%EA%B7%9C%EB%AA%A8-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4-%ED%85%8C%EC%8A%A4%ED%8A%B8">WebSocket 대규모 시나리오 테스트</a></li>
<li><a href="https://claude.ai/chat/5f69f8da-20f3-487b-b307-79a4b2683b6b#4-%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B8%B0%EB%B0%98-%EB%B3%91%EB%AA%A9-%EC%A7%80%EC%A0%90-%EB%B6%84%EC%84%9D">부하 테스트 기반 병목 지점 분석</a></li>
<li><a href="https://claude.ai/chat/5f69f8da-20f3-487b-b307-79a4b2683b6b#5-%EC%BD%94%EB%93%9C-%EA%B0%9C%EC%84%A0---n1-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0--%EC%9D%B8%EB%8D%B1%EC%8A%A4-%EC%84%A4%EA%B3%84">코드 개선 - N+1 문제 해결 &amp; 인덱스 설계</a></li>
<li><a href="https://claude.ai/chat/5f69f8da-20f3-487b-b307-79a4b2683b6b#6-%EC%9D%B8%ED%94%84%EB%9D%BC-%EA%B0%9C%EC%84%A0---hikaricp--jvm-heap-%ED%8A%9C%EB%8B%9D">인프라 개선 - HikariCP &amp; JVM Heap 튜닝</a></li>
<li><a href="https://claude.ai/chat/5f69f8da-20f3-487b-b307-79a4b2683b6b#7-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EA%B0%9C%EC%84%A0---rabbitmq--redis-%EB%8F%84%EC%9E%85">아키텍처 개선 - RabbitMQ &amp; Redis 도입</a></li>
<li><a href="https://claude.ai/chat/5f69f8da-20f3-487b-b307-79a4b2683b6b#8-%EC%B5%9C%EC%A2%85-%EC%84%B1%EB%8A%A5-%EB%B9%84%EA%B5%90">최종 성능 비교</a></li>
</ol>
<hr>
<h2>1. 채팅 도메인 설계 (ERD)</h2>
<p>채팅 서비스의 핵심 엔티티를 다음 4개로 설계했습니다.</p>

테이블 | 역할 | 주요 컬럼
-- | -- | --
ChatRoom | 채팅방 본체 (1:1 / 그룹) | chat_room_id, chat_room_type(enum: group, dm), dm_pair_key(UNIQUE), last_message_id
ChatRoomMember | 채팅방-사용자 매핑 (멤버십) | cr_member_id, chat_room_id(FK), member_id2(FK), last_read_message_id
ChatMessage | 실시간 채팅 메시지 | message_id, cr_member_id(FK), message_type(varchar/image), message_content, created_at
Trade | 채팅 내 거래 제안 | trade_id, chat_room_id(FK), price


<hr>
<p><strong>작성자: 4조 이정민</strong></p></body></html># 실시간 채팅 서비스 구현 및 성능 개선

> Spring Boot + WebSocket(SockJS + STOMP) 기반 실시간 채팅 서비스를 구현하고,
> JUnit 테스트 → 부하 테스트 → 병목 분석 → 코드/인프라 개선까지 수행한 전 과정 기록

---

## 📌 목차

1. [[채팅 도메인 설계 (ERD)](https://claude.ai/chat/5f69f8da-20f3-487b-b307-79a4b2683b6b#1-%EC%B1%84%ED%8C%85-%EB%8F%84%EB%A9%94%EC%9D%B8-%EC%84%A4%EA%B3%84-erd)](#1-채팅-도메인-설계-erd)
2. [[JUnit 단위/통합 테스트 작성](https://claude.ai/chat/5f69f8da-20f3-487b-b307-79a4b2683b6b#2-junit-%EB%8B%A8%EC%9C%84%ED%86%B5%ED%95%A9-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%9E%91%EC%84%B1)](#2-junit-단위통합-테스트-작성)
3. [[WebSocket 대규모 시나리오 테스트](https://claude.ai/chat/5f69f8da-20f3-487b-b307-79a4b2683b6b#3-websocket-%EB%8C%80%EA%B7%9C%EB%AA%A8-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4-%ED%85%8C%EC%8A%A4%ED%8A%B8)](#3-websocket-대규모-시나리오-테스트)
4. [[부하 테스트 기반 병목 지점 분석](https://claude.ai/chat/5f69f8da-20f3-487b-b307-79a4b2683b6b#4-%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B8%B0%EB%B0%98-%EB%B3%91%EB%AA%A9-%EC%A7%80%EC%A0%90-%EB%B6%84%EC%84%9D)](#4-부하-테스트-기반-병목-지점-분석)
5. [[코드 개선 - N+1 문제 해결 & 인덱스 설계](https://claude.ai/chat/5f69f8da-20f3-487b-b307-79a4b2683b6b#5-%EC%BD%94%EB%93%9C-%EA%B0%9C%EC%84%A0---n1-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0--%EC%9D%B8%EB%8D%B1%EC%8A%A4-%EC%84%A4%EA%B3%84)](#5-코드-개선---n1-문제-해결--인덱스-설계)
6. [[인프라 개선 - HikariCP & JVM Heap 튜닝](https://claude.ai/chat/5f69f8da-20f3-487b-b307-79a4b2683b6b#6-%EC%9D%B8%ED%94%84%EB%9D%BC-%EA%B0%9C%EC%84%A0---hikaricp--jvm-heap-%ED%8A%9C%EB%8B%9D)](#6-인프라-개선---hikaricp--jvm-heap-튜닝)
7. [[아키텍처 개선 - RabbitMQ & Redis 도입](https://claude.ai/chat/5f69f8da-20f3-487b-b307-79a4b2683b6b#7-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EA%B0%9C%EC%84%A0---rabbitmq--redis-%EB%8F%84%EC%9E%85)](#7-아키텍처-개선---rabbitmq--redis-도입)
8. [[최종 성능 비교](https://claude.ai/chat/5f69f8da-20f3-487b-b307-79a4b2683b6b#8-%EC%B5%9C%EC%A2%85-%EC%84%B1%EB%8A%A5-%EB%B9%84%EA%B5%90)](#8-최종-성능-비교)

---

## 1. 채팅 도메인 설계 (ERD)

채팅 서비스의 핵심 엔티티를 다음 4개로 설계했습니다.

| 테이블 | 역할 | 주요 컬럼 |
|---|---|---|
| **ChatRoom** | 채팅방 본체 (1:1 / 그룹) | `chat_room_id`, `chat_room_type(enum: group, dm)`, `dm_pair_key(UNIQUE)`, `last_message_id` |
| **ChatRoomMember** | 채팅방-사용자 매핑 (멤버십) | `cr_member_id`, `chat_room_id(FK)`, `member_id2(FK)`, `last_read_message_id` |
| **ChatMessage** | 실시간 채팅 메시지 | `message_id`, `cr_member_id(FK)`, `message_type(varchar/image)`, `message_content`, `created_at` |
| **Trade** | 채팅 내 거래 제안 | `trade_id`, `chat_room_id(FK)`, `price` |

**설계 포인트**
- 1:1 DM의 중복 방 생성을 막기 위해 `dm_pair_key`에 **UNIQUE 제약**을 걸었습니다.
- `chat_room_type` enum으로 **그룹 채팅/DM을 동일 테이블에서 분기 처리**했습니다.
- `last_read_message_id`를 `ChatRoomMember`에 두어 **사용자별 읽음 상태**를 관리했습니다.

---

## 2. JUnit 단위/통합 테스트 작성

### 2-1. 단위 테스트 시나리오 (서비스 로직)

핵심 비즈니스 로직 **13개 케이스**를 커버했습니다.

**정상 케이스 (1~9)**

1. (로그인X) 기존 그룹 채팅방 입장 시 → 방 생성 X, 멤버 추가 X
2. (로그인X) 새 그룹 채팅방 입장 시 → 방 생성 O, 멤버 추가 X
3. (로그인O) 기존 그룹 채팅방 입장 시 → 방 생성 X, 멤버 추가 O
4. (로그인O) 새 1:1 채팅방 생성
5. 메시지 저장
6. 채팅방 메시지 내역 조회
7. 1:1 채팅방 메시지 목록 조회
8. 1:1 채팅방 나가기
9. 채팅창 새 거래 제안

**실패(예외) 케이스 (10~13)**

10. [실패] 자신에게 1:1 채팅 걸기
11. [실패] 멤버가 아닌 사람이 메시지 전송
12. [실패] 그룹 채팅방 나가기 (DM과 다른 정책)
13. [실패] 존재하지 않는 채팅방에 거래 제안

### 2-2. 통합 테스트 시나리오 (유저 플로우대로)

실제 유저 동작 흐름을 기준으로 **5개 시나리오**를 작성했습니다.

1. 로그인 안 한 유저가 그룹 채팅방 입장
2. 로그인 한 유저가 그룹 채팅방 입장
3. (인증) 로그인 한 유저가 1:1 채팅방 입장
4. 로그인 안 한 유저가 그룹 채팅방 메시지 조회
5. 그룹 채팅방 메시지 전송 및 수신 (**SockJS + Cookie**)

> 💡 **의도**: 단위 테스트는 서비스 로직 내부 분기, 통합 테스트는 인증/WebSocket을 포함한 End-to-End 플로우를 검증하도록 역할을 분리했습니다.

---

## 3. WebSocket 대규모 시나리오 테스트

실제 서비스(카카오톡 같은 메신저)를 가정하고 **"WebSocket 1개 + 멀티룸 구조가 어느 규모까지 버티는가?"** 를 검증했습니다.

### 3-1. 실제 서비스 관점의 가정

- 한 계정이 수백 개의 단체방/오픈채팅에 들어가 있는 경우
  → **N개 채팅방 구독 테스트가 커버**
- 알림방/공지방/DM/그룹톡 등에서 동시 푸시가 오는 상황
  → **쓰레드풀로 수신되는 테스트가 커버**

검증 기준: **규모(몇 개까지 가능?)** 와 **타이밍(동시 전송에도 안전?)**

### 3-2. 테스트 케이스 1 — N명이 구독 중일 때 1개 메시지를 모두 수신

`SockJS + STOMP + Cookie`

| 구독자 수 | 결과 | 소요 시간 |
|---|---|---|
| 501명 | ✅ 성공 | 7.186s |
| 1,000명 | ✅ 성공 | 7.284s |
| 5,001명 | ✅ 성공 | 16.460s |
| 10,001명 | ❌ 실패 | 9분 51초 (타임아웃) |

→ **약 5,000명 수준까지는 브로드캐스트가 정상 동작**, 10,000명부터는 한계 확인

### 3-3. 테스트 케이스 2 — 1개 WebSocket으로 N개 방 참여 후 메시지 전송 (순차)

| 방 개수 | 결과 | 소요 시간 |
|---|---|---|
| 1,000개 | ✅ 성공 | 3.726s |
| 2,000개 | ✅ 성공 | 4.649s |
| 3,000개 | ✅ 성공 | 6.219s |

추가로 800/900/1200개 구독 테스트에서 일부 실패(800개) → **순차 구독의 불안정성 확인**

### 3-4. 테스트 케이스 3 — N개 방으로부터 N개 메시지 동시 수신 (병렬)

| 방 개수 | 결과 |
|---|---|
| 1개 동시 브로드캐스트 | ✅ 성공 (540ms) |
| 2개 동시 | ✅ 성공 (48ms) |
| 3개 동시 | ❌ 실패 (40ms) |
| 5개 동시 | ❌ 실패 (55ms) |
| 10개 동시 | ❌ 실패 (65ms) |

→ **병렬 수신은 2개까지만 안정적**, 3개 이상부터 실패 → **STOMP 브로커 쓰레드풀 병목 가능성 포착**

### 3-5. 테스트로부터 얻은 개선 계획

**① STOMP 브로커 쓰레드풀 확장**
- inbound/outbound 채널 쓰레드 부족으로 병목 → 동시 방/유저 수가 확 줄어듦
- 쓰레드 풀을 키우면 브로커가 처리할 수 있는 동시 메시지가 늘어남

**② `@MessageMapping` 내부 작업 경량화**
- 현재 `ChatService.saveMessage()` 안에서 수행하는 작업:
  - JPA로 `ChatRoomMember` 조회
  - `ChatMessage` insert
  - `ChatRoom` update (`lastMessageId`)
  - sender `Member` 조회
- → **DB 작업을 개선해야 함**

---

## 4. 부하 테스트 기반 병목 지점 분석

### 4-1. 성능 목표 (t3.medium 기준)

**📤 메시지 전송 TPS 계산**
```
총 메시지 수     = 30,000명 × 50건 = 1,500,000건/일
피크 시간대 메시지 = 1,500,000 × 30% = 450,000건
목표 전송 TPS    = 450,000 / 7,200초 ≈ 62.5 TPS
```
→ 서버는 **초당 약 63건의 채팅 전송 요청**을 받아낼 수 있어야 함

**📥 메시지 수신 TPS 계산**
```
채팅방 평균 인원 = 5명 가정
발신자 제외 4명에게 브로드캐스트
목표 수신 TPS = 62.5 × 4 = 250 TPS
```

### 4-2. 초기 인프라(t3.medium, vCPU 2 / RAM 4GiB) 그라파나 결과

- ❌ **CPU 사용률 100% 근접**
- ❌ **JVM 힙 사용률 50% 이상**
- ❌ **중간에 WebSocket 세션 끊김**

→ **결론: 스케일 UP 또는 코드 개선이 급하다**

---

## 5. 코드 개선 - N+1 문제 해결 & 인덱스 설계

### 5-1. 문제점 ① 과도한 DB 접근 & N+1

`getMyChatRooms(currentMemberId)` 하나의 API가 **DB를 4번 이상 접근**하고 있었습니다.

```java
// 개선 전: DB 접근 N+1
List<ChatRoomMember> myMemberships = chatRoomMemberRepository
    .findByMemberIdAndDeletedAtIsNull(currentMemberId);              // ① DB 1회

// 반복문 안에서:
List<ChatRoomMember> membersInRoom = chatRoomMemberRepository
    .findByChatRoomIdAndDeletedAtIsNull(room.getId());              // ② DB N회

Optional<Member> opponentMember = memberRepository
    .findByIdAndDeletedAtIsNull(opponent.get().getMemberId());       // ③ DB N회

// 각 방의 안 읽은 메시지 카운트도 방마다 개별 조회
```

### 5-2. 문제점 ② 비동기 사용 X

```java
@Transactional
public ChatMessageResponseDto saveMessage(...) {
    ChatRoom chatRoom = chatRoomRepository.findById(roomId)...        // DB 호출 1
    sender = chatRoomMemberRepository.findByChatRoomIdAndMemberId()   // DB 호출 2
    ChatMessage savedMessage = chatMessageRepository.save(chatMessage);
    chatRoom.updateLastMessageId(savedMessage.getId());
    ...
}
```

→ `@Async` 미사용으로 **WebSocket - 메시지 전송 - 수신 - 저장**이 한 쓰레드에서 실행
→ 부하 걸릴 시 **동시성 문제 가능성 높음**

### 5-3. 문제점 ③ 인프라 리소스 부족 (그라파나)

- **부족한 HikariCP Pool** (Connections Size: 10)
- **쓰레드 풀 Peak 도달**
- **GC Count 최대 0.933**

### 5-4. 해결 방향 ✅ — 쿼리 최적화

**① 복합 인덱스 추가** (메시지 목록 조회용)

```sql
CREATE INDEX idx_chat_message_room_date
  ON chat_message (chat_room_id, created_at DESC);
```

> 💡 특정 채팅방의 메시지를 날짜순으로 정렬하여 페이징해야 하므로 **복합 인덱스** 사용

**② `@EntityGraph`로 Fetch Join 적용**

```java
@EntityGraph(attributePaths = {"chatRoom"})
List<ChatRoomMember> findByMemberIdAndDeletedAtIsNull(Long memberId);
```

**③ IN 절 + Bulk 조회 메서드 신설**

```java
// 여러 채팅방의 상대방 정보를 한 번에 조회
@Query("SELECT crm FROM ChatRoomMember crm JOIN FETCH crm.member " +
       "WHERE crm.chatRoom.id IN :roomIds AND crm.memberId <> :myMemberId " +
       "AND crm.deletedAt IS NULL")
List<ChatRoomMember> findAllOpponents(@Param("roomIds") List<Long> roomIds, ...);

// 여러 채팅방 안 읽은 메시지 개수를 한 번에 그룹화 조회
@Query("SELECT crm.chatRoom.id, COUNT(cm) " +
       "FROM ChatMessage cm " +
       "JOIN ChatRoomMember crm ON cm.chatRoomMember.chatRoom.id = crm.chatRoom.id " +
       "WHERE crm.memberId = :myMemberId " +
       "AND crm.chatRoom.id IN :roomIds " +
       "AND cm.id > crm.lastReadMessageId " +
       "GROUP BY crm.chatRoom.id")
```

### 5-5. 개선 결과

- ✅ **N+1 해결**
- ✅ **1+3N → DB 고정 4회 조회로 최적화**

---

## 6. 인프라 개선 - HikariCP & JVM Heap 튜닝

### 6-1. HikariCP 커넥션 풀 증설

```yaml
spring:
  datasource:
    url: ${SPRING_DATASOURCE_URL}
    username: ${SPRING_DATASOURCE_USERNAME}
    password: ${SPRING_DATASOURCE_PASSWORD}
    driver-class-name: org.postgresql.Driver
    hikari:
      maximum-pool-size: 50     # 기존 10 → 50 (DB 서버 사양에 따라 조절)
      minimum-idle: 20          # 최소 유휴 연결 수
      connection-timeout: 30000 # 연결을 못 얻으면 30초 후 에러
```

| 항목 | 개선 전 | 개선 후 |
|---|---|---|
| maximum-pool-size | 10 | **50** |
| minimum-idle | - | **20** |

### 6-2. JVM Heap Memory 증설 (CI/CD 단계에서 반영)

`CI-CD.yml`의 docker run 명령어에 `JAVA_TOOL_OPTIONS`로 힙 크기를 명시:

```bash
docker run -d --name '"$CONTAINER_NAME"' --restart unless-stopped \
  --env-file /opt/env/dev.env \
  -e JAVA_TOOL_OPTIONS="-Xms4g -Xmx4g" \                 # 👈 추가
  -p 127.0.0.1:'"$HOST_PORT"':'"$CONTAINER_PORT"' \
  '"$IMAGE_URI"'
```

---

## 7. 아키텍처 개선 - RabbitMQ & Redis 도입

WebSocket 단일 서버 구조에서 탈피하여 **메시지 브로커 + 캐시 계층**을 도입했습니다.

### 7-1. 왜 RabbitMQ인가?
- STOMP 브로커 쓰레드풀 병목 → **외부 MQ로 전송과 저장을 분리**
- 실시간 전송 큐와 DB 저장 큐를 **Topic Exchange로 분기** → 실시간성과 영속성을 독립적으로 운영

### 7-2. 왜 Redis인가?
- 반복적인 `ChatRoomMember` / `Member` 조회를 **캐시로 대체**하여 DB 부하 경감
- 메시지 저장 전 **멤버 여부 체크**를 캐시 히트로 처리

### 7-3. 흐름도

```
[Client]
   │ (1) WebSocket SEND 프레임
   ▼
[Spring Boot Server]
   │ (2) 브라우저/클라이언트에게 브로드캐스트  ← 실시간 경로
   │ (2) RabbitMQ Publisher로 토스 (@Async)   ← 저장 경로
   ▼
[RabbitMQ Broker / Topic Exchange]
   ├─ (4-A) 구독자 큐 (임시, 실시간 전송용)
   └─ (4-B) Chat DB Queue (저장용)
              │
              ▼ (5) @RabbitListener가 큐에서 메시지 꺼냄
        [Consumer Service]
              │
              ├─ (6) Redis Cache 확인 (Member 여부 체크)
              └─ (7) PostgreSQL에 저장
```

### 7-4. 처리 순서

1. WebSocket으로 SEND 프레임을 서버로 보냄
2. 브라우저/클라이언트에게 즉시 브로드캐스트 (실시간성 확보)
3. RabbitMQ가 메시지를 받아 queue에 저장
4. `@RabbitListener`가 큐에서 메시지를 꺼냄
5. Service에서 저장 메서드를 호출해 DB에 insert
6. Redis 캐시로 Member 여부 체크 후 DB에 저장

> 💡 **핵심 이득**: WebSocket 송수신 스레드와 DB 저장 로직을 **완전히 분리**하여, 메시지 브로드캐스트 응답 속도가 DB I/O에 영향받지 않도록 했습니다.

---

## 8. 최종 성능 비교

### 8-1. 인스턴스 스케일업

| 항목 | Before | After |
|---|---|---|
| 인스턴스 | t3.medium (vCPU 2 / RAM 4GiB) | **m5a.xlarge (vCPU 4 / RAM 16GiB)** |
| Heap Used | 76.2% | **31.8%** |
| Non-Heap Used | 12.7% | 19.7% |
| CPU 사용률 | 1.0 근접 (최대 0.999) | **0.0397 수준** |
| Load Average [1m] | 7.24 ~ 12.8 | **0.671 ~ 0.812** |

### 8-2. 그라파나 개선 결과 요약

- ✅ CPU 사용률이 평상시 1% 이하로 안정
- ✅ Heap 사용률 절반 이하로 감소
- ✅ HTTP Latency p99/p95 모니터링 도입
- ✅ 초당 처리된 메시지 수(TPS) / 응답 시간(Latency) 메트릭 확보
- ✅ 메시지 처리 평균 응답 시간: **0.00507초 수준** 유지
- ✅ 받는 속도 TPS **400 req/s 유지**, 누적 메시지 처리 **20,000+건**

---

## 📝 정리 - 단계별 개선 요약

| 단계 | 문제 인식 | 취한 조치 |
|---|---|---|
| **1. 설계** | 1:1/그룹 채팅 모델 분리 필요 | ChatRoom에 `chat_room_type` enum + `dm_pair_key` UNIQUE |
| **2. 테스트** | 비즈니스 규칙/예외 케이스 검증 필요 | JUnit 단위 13개 + 통합 5개 시나리오 작성 |
| **3. 확장성 검증** | WebSocket 한계 파악 필요 | 500~10,000명 브로드캐스트 / N개 방 구독 스트레스 테스트 |
| **4. 병목 발견** | 10,000명 브로드캐스트 실패 / 3개 동시 방 수신 실패 | 그라파나로 CPU 100%, Heap 50%+, 세션 끊김 확인 |
| **5. 쿼리 개선** | N+1 + 한 API에서 DB 4회 접근 | `@EntityGraph` Fetch Join + IN 절 Bulk 조회 + 복합 인덱스 |
| **6. 리소스 개선** | HikariCP Pool 부족, GC Count 0.933 | HikariCP 10→50, JVM Heap `-Xms4g -Xmx4g` (CI/CD 반영) |
| **7. 아키텍처 개선** | 전송-저장이 한 트랜잭션 | RabbitMQ로 전송/저장 분리 + Redis로 조회 캐싱 |
| **8. 스케일업** | t3.medium 한계 | m5a.xlarge로 수직 확장 → CPU/Heap 여유 확보 |

---

**작성자: 4조 이정민**
