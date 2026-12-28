# ADR-2 - 낙관적 락

### 상태

- **Status**: Accepted (2026-05-07)

<br>

## 배경

거래 예약(`reserve`)기능에서 같은 상품을 동시에 예약하면 거래가 중복 생성이 될 수 있습니다.<br>
상태를 조회한 시점과 변경하는 시점 사이에 다른 트랜잭션이 같은 상태를 보고 둘 다 통과해 버리기 때문입니다.<br>
중고거래 특성상 동시 요청 빈도는 낮지만, 한 번이라도 발생하면 데이터 무결성이 깨집니다

- 동일 상품 동시 요청 시 정확히 한 건만 통과
- 충돌 빈도가 낮은 평상시엔 성능 오버헤드가 작을 것
- 단일 DB 환경에서 동작 - 추가 인프라 의존 최소화

## 결론

거래 예약(`reserve`)의 동시성 제어로 낙관적 락 + Spring Retry.

- `Product`에 `@Version` 으로 동일 row 동시 갱신 검출
- `TradeService.reserve` 에 `@Retryable` 로 충돌 재시도, `saveAndFlush` 로 충돌을 커밋 전에 메서드 안에서 검출

## 비교

|  | 낙관적 락 + Retry | 비관적 락 | Redis 분산락 |
|---|---|---|---|
|저빈도 충돌 환경|유리 (락 비용 0)|손해 (항상 락 점유)	|무관|
|고빈도 충돌 환경|retry 비용 누적|직렬화로 안정|직렬화로 안정|
|인프라 부담|DB만|DB만|Redis 추가 + 장애 시 정합성 리스크|
<br>

비관적 락 선택 X
- 중고거래는 동일 상품 동시 충돌이 드물어 항상 락을 잡는 비용이 평균적으로 손해

Redis 분산락 선택 X
- Redis 장애가 거래 정합성 리스크로 직결 (락 임차 만료·split-brain)
- DB 단독으로 충분한 보호 가능한데 추가 인프라 의존이 부담

<br>

## 구현 방법

### 1. Product 엔티티에 @Version
```java
@Entity
public class Product {
    @Version
    private Long version;
}
```
- UPDATE 시 `WHERE version=?` 조건이 자동 추가

### 2. @Retryable + saveAndFlush
```java
@Retryable(
    retryFor = {OptimisticLockingFailureException.class, CannotAcquireLockException.class},
    maxAttempts = 3,
    backoff = @Backoff(delay = 50, multiplier = 2)
)

@Transactional
public TradeResponse reserve(Long buyerId, Long productId) {
    // ... 도메인 로직
    Trade saved = tradeRepository.saveAndFlush(trade);  // 즉시 flush
    return TradeResponse.from(saved);
}
```

- saveAndFlush - 충돌을 커밋 전에 메서드 안에서 드러냄. 재시도의 필수 조건은 아님 (에러 상황 3)
- 저장 순서 - `ProductService.reserve` 가 상품 UPDATE 를 거래 INSERT 보다 먼저 flush (에러 상황 4)
- 재시도 정책 - 최대 3회, 50ms × 2

### 측정 결과

| 시나리오 | 결과 |
|---|---|
| N=50 동시 reserve | Trade row 1건 / 거부 49건 |
| p95 latency | 193ms |

<br>

## 에러 상황

### 1. CannotAcquireLockException 재시도 에러 추가

상황 : 처음엔 `OptimisticLockingFailureException`만 재시도 에러로 적용

문제 : 하지만 데드락 검출(DB 엔진 레벨)로 `CannotAcquiteLockException`가 발생하여 `500`에러 발생

결론 : 그래서 `retryFor`에 `CannotAcquiteLockException` 추가

### 2. @Recover 별도 필요

상황 : 존재하지 않는 상품을 reserve요청으로 `404`에러가 나올 것을 예상

문제 : 하지만 실제로는 `500 Internal_Server_Error`가 발생

결론 : Spring Retry가 그대로 통과 시키도록 `@Recover`를 사용

### 3. saveAndFlush 설명이 틀렸음

상황 : "`save()` 는 커밋 때 flush 되어 충돌이 메서드 밖에서 터지므로 `@Retryable` 이 못 잡는다" 고 코드 주석과 이 문서에 적어 둠

문제 : `@EnableRetry` 의 기본 order 가 `LOWEST_PRECEDENCE - 1` 이라 Retry 가 트랜잭션보다 바깥. 커밋 시점 예외도 Retry 안쪽에서 발생

검증 : `save()` 로 바꿔 N=20, N=50 테스트를 3회씩 실행하고 `RetryListener` 로 예외 발생 위치 기록 (2026-11-04)

| | `saveAndFlush` | `save` |
|---|---|---|
| 테스트 | 모두 통과 | 모두 통과 |
| 충돌 발생 위치 | 전부 flush | 전부 커밋 |
| 재시도된 충돌 | 23건 (데드락 17, 버전 충돌 6) | 24건 (데드락 20, 버전 충돌 4) |
| 재시도 소진 | 0건 | 0건 |

결론 : `saveAndFlush` 는 유지하되 이유를 바로잡음. 재시도의 필수 조건이 아니라 충돌을 일찍 드러내는 선택. 재시도의 약 80% 는 버전 충돌이 아닌 데드락이었음 (원인과 해결은 에러 상황 4)

원인 검증 : 트랜잭션 advisor 를 `order=0` 으로 올려 순서를 뒤집고, N=20 을 3회씩 실행해 비교 (2026-11-05)

| 순서 | 방식 | 충돌 발생 위치 | Retry 가 잡은 충돌 | 잡을 때 트랜잭션 | 호출자까지 나간 충돌 예외 |
|---|---|---|---|---|---|
| Retry 바깥 (현재) | `saveAndFlush` | flush | 12건 | 종료됨 | 0건 |
| Retry 바깥 (현재) | `save` | 커밋 | 21건 | 종료됨 | 0건 |
| Retry 안쪽 (뒤집음) | `saveAndFlush` | flush | 14건 | 진행 중 | 0건 |
| Retry 안쪽 (뒤집음) | `save` | 커밋 | 0건 | - | 27건 |

- 처음 예측은 Retry 가 트랜잭션 안쪽일 때만 맞음. 전제를 코드에서 확인하지 않은 것이 원인
- Retry 가 바깥이어야 시도마다 새 트랜잭션이 시작됨. 안쪽이면 실패한 트랜잭션 안에서 다시 시도함
- 어노테이션을 적는 순서는 무관. advice 순서는 advisor 의 order 로 정해짐 (`@Transactional` 을 위로 옮기고 `save()` 로 바꿔도 `TradeReserveConcurrencyTest` 3회 통과)
- 이 순서는 `@EnableRetry` 기본값에 기대고, 뒤집혀도 `TradeReserveConcurrencyTest` 는 통과함. 그래서 `TradeServiceAdviceOrderTest` 로 고정

### 4. 동시 예약 데드락 — 거래 INSERT 가 상품 UPDATE 보다 먼저 나감

상황 : 같은 상품을 동시에 예약하면 재시도되는 충돌 대부분이 버전 충돌이 아닌 데드락

문제 : 코드는 상품 상태를 먼저 바꾸지만 실제 SQL 은 거래 INSERT → 상품 UPDATE 순서

1. 거래 INSERT 의 외래 키 검사가 상품 행에 공유 락 (S) 을 걺. 여러 요청이 함께 쥘 수 있음
2. 상품 UPDATE 는 배타 락 (X) 이 필요해 서로의 공유 락이 풀리기를 기다림 → 데드락

`trades.id` 가 IDENTITY 라 INSERT 는 저장 호출 즉시 나가고, 상품 UPDATE 는 flush 때 나감. InnoDB 데드락 기록에서도 두 트랜잭션이 같은 상품 행의 `lock mode S` 를 쥔 채 `lock_mode X` 를 기다림

결론 : `ProductService.reserve` 에서 `saveAndFlush` 로 상품 UPDATE 를 먼저 보냄. 먼저 UPDATE 한 요청만 배타 락을 쥐고, 뒤 요청은 공유 락 없이 기다렸다가 버전 충돌로 끝남

검증 : 같은 상품 동시 예약을 N 마다 10회씩 3번 (30회) 실행한 합계 (2026-12-28, 로컬 MySQL 8.0.40)

| | N=20 수정 전 | N=20 수정 후 | N=50 수정 전 | N=50 수정 후 |
|---|---|---|---|---|
| 데드락 | 312건 | 0건 | 346건 | 0건 |
| 버전 충돌 | 33건 | 266건 | 32건 | 270건 |
| 회차마다 저장된 거래 | 1건 | 1건 | 1건 | 1건 |

- 데드락 수는 `information_schema.innodb_metrics` 의 `lock_deadlocks`, 버전 충돌은 `RetryListener` 로 셈
- 충돌이 사라진 것이 아니라 의도한 버전 충돌로 바뀐 것. 재시도는 계속 필요
- 외래 키만 제거해도 데드락이 0건이 되어 원인은 확인됨. 하지만 외래 키는 거래가 있는 상품의 삭제를 막고 있어 유지
- 데드락 예외는 다른 경로에 대비해 재시도 대상에 남겨 둠

<br>

## 참조

- [Product](../../src/main/java/com/portfolio/used_trade/product/domain/Product.java) — `@Version` 필드 위치
- [TradeService](../../src/main/java/com/portfolio/used_trade/trade/service/TradeService.java) — `@Retryable` + `saveAndFlush` 구현
- [TradeReserveConcurrencyTest](../../src/test/java/com/portfolio/used_trade/trade/service/TradeReserveConcurrencyTest.java) — N=20 정확성 회귀 가드
- [TradeServiceAdviceOrderTest](../../src/test/java/com/portfolio/used_trade/trade/service/TradeServiceAdviceOrderTest.java) — Retry 가 트랜잭션 바깥인지 고정
- [TradeReserveLoadTest](../../src/test/java/com/portfolio/used_trade/trade/service/TradeReserveLoadTest.java) — N=50 정량 측정 (p95)