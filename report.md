**과목:** 운영체제  01분반
**학번:** 202401265
**이름:** 김현희  
**제출일:** 2024년 11월 2일

---
## 1. 구현 내용

### 1.1 선점형 우선순위 스케줄링
#### 1.1.1 수정한 파일 및 함수

**thread.h**
- `thread_priority_cmp()` 함수 선언 추가

**thread.c**
- `thread_priority_cmp()`: 우선순위 비교 함수 구현
- `thread_unblock()`: `list_insert_ordered()` 사용하여 우선순위 순 삽입
- `thread_yield()`: `list_insert_ordered()` 사용하여 우선순위 순 삽입
- `thread_set_priority()`: 우선순위 낮아지면 양보
- `thread_create()`: 높은 우선순위 스레드 생성 시 양보

**synch.c**
- `sema_down()`: 대기열에 FIFO 방식으로 추가
- `sema_up()`: `list_sort()`로 정렬 후 최고 우선순위 스레드 깨움
- `cond_priority_cmp()`: 조건변수 우선순위 비교 함수 구현
- `cond_wait()`: 대기열에 추가
- `cond_signal()`: `list_sort()` 후 최고 우선순위 스레드 깨움

#### 1.1.2 핵심 코드

```c
// 우선순위 비교 함수
bool thread_priority_cmp (const struct list_elem *a,
                         const struct list_elem *b,
                         void *aux UNUSED)
{
    struct thread *ta = list_entry (a, struct thread, elem);
    struct thread *tb = list_entry (b, struct thread, elem);
    return ta->priority > tb->priority;  // 높은 우선순위가 앞
}
```

높은 우선순위 스레드가 리스트 앞에 오도록 비교하여 `list_insert_ordered()` 호출 시 사용한다.

```c
// thread_unblock() - 우선순위 순 삽입
void thread_unblock (struct thread *t)
{
    enum intr_level old_level;
    ASSERT (is_thread (t));

    old_level = intr_disable ();
    ASSERT (t->status == THREAD_BLOCKED);
    t->age = 0;
    
    if (thread_mlfqs) {
        // MLFQS 로직
    } else {
        list_insert_ordered (&ready_list, &t->elem, 
                           thread_priority_cmp, NULL);
        t->status = THREAD_READY;
    }
    
    intr_set_level (old_level);
}
```

#### 1.1.3 동작 원리

1. 스레드가 생성되거나 unblock될 때 ready_list에 우선순위 순으로 삽입
2. 스케줄러는 ready_list 앞에서 스레드를 선택 (항상 최고 우선순위)
3. 우선순위가 변경되면 즉시 양보하여 재스케줄링 발생
4. 세마포어/조건변수도 동일하게 우선순위 순으로 관리

---

### 1.2 에이징
1.2.1 수정한 파일 및 함수

**thread.h - 구조체 필드 추가**
```c
struct thread {
    int priority;     // 현재 우선순위
    int age;          // 에이징용 나이
};
```

**thread.c**
- `init_thread()`: `age = 0` 초기화
- `thread_unblock()`: ready 큐 진입 시 `age = 0`으로 리셋
- `thread_yield()`: ready 큐 진입 시 `age = 0`으로 리셋
- `thread_tick()`: 매 틱마다 대기 중인 스레드의 age 증가 및 우선순위 상승

#### 1.2.2 핵심 코드

```c
// thread_tick() 내부 - 에이징 처리
if (!thread_mlfqs) {
    struct list_elem *e;
    for (e = list_begin (&ready_list); 
         e != list_end (&ready_list); 
         e = list_next (e))
    {
        struct thread *ready_t = list_entry (e, struct thread, elem);
        ready_t->age++;
        
        // age 20 도달하고 우선순위가 PRI_DEFAULT 미만이면 상승
        if (ready_t->age >= 20 && ready_t->priority < PRI_DEFAULT) {
            ready_t->priority++;
            ready_t->age = 0;
            list_sort (&ready_list, thread_priority_cmp, NULL);
        }
    }
}
```

- 매 타이머 틱마다 ready_list의 모든 스레드 age를 1씩 증가
- age가 20에 도달하면 우선순위를 1 증가시키고 age를 0으로 리셋
- PRI_DEFAULT(31)를 초과하지 않도록 제한
- 우선순위 변경 후 리스트를 재정렬하여 순서 유지
---

### 1.3 Simplified MLFQS
#### 1.3.1 큐 구조 및 특성

```
Q0 (최고 우선순위)
  - 타임 슬라이스: 2틱
  - 우선순위: 50
  - 새로 생성된 모든 스레드의 시작점
        ↓ 타임 슬라이스 소모 시 강등

Q1 (중간 우선순위)
  - 타임 슬라이스: 4틱
  - 우선순위: 30
        ↓ 타임 슬라이스 소모 시 강등

Q2 (최저 우선순위)
  - 타임 슬라이스: 8틱
  - 우선순위: 10
  - 더 이상 강등되지 않음
        ↑ age 20 도달 시 승급
```

**스케줄링 규칙:**
- 상위 큐가 비어있을 때만 하위 큐의 스레드 실행
- Q1 실행 중 Q0에 새 스레드 추가되면 즉시 선점
- Q2 실행 중 Q0 또는 Q1에 스레드 추가되면 즉시 선점

#### 1.3.2 수정한 파일 및 함수

**thread.h - 구조체 필드 추가**
```c
struct thread {
    int queue_level;        // MLFQS 큐 레벨 (0, 1, 2)
    int time_slice_used;    // 현재 타임 슬라이스에서 사용한 틱 수
};
```

**thread.c - 전역 변수 추가**
```c
// MLFQS: 3단계 피드백 큐
static struct list ready_list_q0;  // 최고 우선순위 큐
static struct list ready_list_q1;  // 중간 우선순위 큐
static struct list ready_list_q2;  // 최저 우선순위 큐
```

**thread.c - 헬퍼 함수 구현**
- `mlfqs_get_time_slice()`: 큐 레벨에 따른 타임 슬라이스 반환
- `mlfqs_queue_to_priority()`: 큐 레벨에 따른 우선순위 계산
- `mlfqs_add_to_queue()`: 적절한 큐에 스레드 추가

**thread.c - 수정된 기존 함수**
- `thread_init()`: 3개 큐 초기화
- `init_thread()`: `queue_level = 0`, `time_slice_used = 0` 초기화
- `thread_unblock()`: MLFQS 모드에서 큐에 추가 + Q0 선점 체크
- `thread_yield()`: MLFQS 모드에서 해당 큐에 추가
- `next_thread_to_run()`: Q0 → Q1 → Q2 순으로 스레드 선택
- `thread_tick()`: 타임 슬라이스 관리 및 에이징 처리

#### 1.3.3 핵심 코드 - 타임 슬라이스 관리

```c
// thread_tick() 내부 - MLFQS 타임 슬라이스 처리
if (thread_mlfqs && t != idle_thread) {
    t->time_slice_used++;
    int time_slice = mlfqs_get_time_slice (t->queue_level);
    
    // 타임 슬라이스 소모 시 큐 강등
    if (t->time_slice_used >= time_slice) {
        t->time_slice_used = 0;
        if (t->queue_level < 2) {
            t->queue_level++;
            t->priority = mlfqs_queue_to_priority (t->queue_level);
        }
        intr_yield_on_return ();
    }
    
    // 대기 중인 스레드 에이징 처리
    struct list *queues[] = {&ready_list_q0, &ready_list_q1, &ready_list_q2};
    for (int q = 0; q < 3; q++) {
        struct list_elem *e;
        for (e = list_begin (queues[q]); 
             e != list_end (queues[q]); 
             e = list_next (e))
        {
            struct thread *ready_t = list_entry (e, struct thread, elem);
            ready_t->age++;
            
            // age 20 도달 시 상위 큐로 승급
            if (ready_t->age >= 20 && ready_t->queue_level > 0) {
                ready_t->age = 0;
                ready_t->queue_level--;
                ready_t->priority = mlfqs_queue_to_priority (ready_t->queue_level);
                
                // 큐 이동
                list_remove (e);
                mlfqs_add_to_queue (ready_t);
                e = list_prev (e);
            }
        }
    }
}
```


- 실행 중인 스레드의 time_slice_used를 매 틱마다 증가
- 타임 슬라이스를 모두 소모하면 하위 큐로 강등
- Q2는 더 이상 강등되지 않음
- 대기 중인 스레드는 에이징을 통해 상위 큐로 승급

#### 1.3.4 핵심 코드 - Q0 선점 로직

```c
// thread_unblock() 내부 - Q0 선점
if (thread_mlfqs) {
    t->priority = mlfqs_queue_to_priority (t->queue_level);
    mlfqs_add_to_queue (t);
    t->status = THREAD_READY;
    
    // Q0에 새 스레드 추가 시, 현재 스레드가 하위 큐면 선점
    struct thread *cur = thread_current();
    if (t->queue_level == 0 && cur != idle_thread && cur->queue_level > 0) {
        intr_set_level (old_level);
        if (!intr_context()) {
            thread_yield();
            return;
        } else {
            intr_yield_on_return();
        }
    }
}
```

- Q0(최고 우선순위 큐)에 새 스레드가 추가되면
- 현재 실행 중인 스레드가 Q1 또는 Q2에 있을 때
- 즉시 CPU를 양보하여 Q0 스레드가 실행되도록 함
- 인터럽트 컨텍스트 여부에 따라 적절한 방법으로 선점 수행
- 
---

## 2. 테스트 결과

### 2.1 전체 테스트 수행 결과

```
pass tests/threads/mlfqs-simplified
pass tests/threads/priority-change
pass tests/threads/priority-fifo
pass tests/threads/priority-preempt
pass tests/threads/priority-preempt-timer
pass tests/threads/priority-aging
pass tests/threads/priority-sema
pass tests/threads/priority-condvar
pass tests/threads/mlfqs-simplified
All 8 tests passed.
```

### 2.2 테스트별 상세 설명

| 테스트명                   | 검증 내용                  | 결과    |
| ---------------------- | ---------------------- | ----- |
| priority-change        | 우선순위 변경 시 즉시 선점 동작     | PASS  |
| priority-fifo          | 동일 우선순위 스레드 FIFO 순서 유지 | PASS  |
| priority-preempt       | 높은 우선순위 스레드의 즉시 선점     | PASS  |
| priority-preempt-timer | 타이머와 선점의 올바른 동작        | PASS  |
| priority-aging         | 에이징을 통한 우선순위 상승        | PASS  |
| priority-sema          | 세마포어 대기열의 우선순위 정렬      | PASS  |
| priority-condvar       | 조건변수 대기열의 우선순위 정렬      | PASS  |
| mlfqs-simplified       | MLFQS의 올바른 큐 관리 및 선점   |  PASS |

---

## 3. 수정 파일 목록

### 3.1 수정한 파일

#### 1. threads/thread.h
**추가 내용:**
- `struct thread`에 `age` 필드 추가
- `struct thread`에 `queue_level` 필드 추가
- `struct thread`에 `time_slice_used` 필드 추가
- `thread_priority_cmp()` 함수 선언
- MLFQS 헬퍼 함수 선언 (3개)

#### 2. threads/thread.c
**추가 내용:**
- 전역 변수 3개 추가: `ready_list_q0`, `ready_list_q1`, `ready_list_q2`
- 헬퍼 함수 3개 구현: `mlfqs_get_time_slice()`, `mlfqs_queue_to_priority()`, `mlfqs_add_to_queue()`

**수정된 함수:**
- `thread_init()`: MLFQS 큐 초기화 추가
- `init_thread()`: age, queue_level, time_slice_used 초기화
- `thread_tick()`: 에이징 및 MLFQS 로직 추가
- `thread_unblock()`: MLFQS 모드 지원 및 Q0 선점 로직
- `thread_yield()`: MLFQS 모드 지원
- `thread_set_priority()`: 우선순위 낮아질 때 양보
- `thread_create()`: MLFQS 모드 고려
- `next_thread_to_run()`: MLFQS 큐 순서 지원

#### 3. threads/synch.c
**추가 내용:**
- `cond_priority_cmp()` 함수 구현

**수정된 함수:**
- `sema_down()`: list_push_back 사용
- `sema_up()`: list_sort 후 최고 우선순위 스레드 선택
- `cond_wait()`: list_push_back 사용
- `cond_signal()`: list_sort 후 최고 우선순위 스레드 선택

---

## 4. 구현 과정 및 어려웠던 점

### 4.1 구현 과정

#### 1단계: 선점형 우선순위 스케줄링 (1일차)
1. `thread_priority_cmp()` 비교 함수 구현
2. `thread_unblock()`에서 `list_insert_ordered()` 사용
3. `thread_yield()`에서 `list_insert_ordered()` 사용
4. `thread_set_priority()`에서 선점 체크 추가
5. 테스트 실행 → TIMEOUT 발생

**문제 해결:**
- `thread_unblock()`에서 인터럽트 상태 관리 오류 발견
- 선점 체크 로직 수정

#### 2단계: 동기화 우선순위 (1일차)
1. `sema_up()`에서 `list_sort()` 사용
2. `cond_priority_cmp()` 비교 함수 구현
3. `cond_signal()`에서 `list_sort()` 사용
4. 테스트 실행 → list_front() 에러 발생

**문제 해결:**
- 빈 세마포어 대기열 체크 로직 추가
- `list_empty()` 조건 추가

#### 3단계: 에이징 (2일차)
1. `thread.h`에 `age` 필드 추가
2. `init_thread()`에서 초기화
3. `thread_unblock()`, `thread_yield()`에서 age 리셋
4. `thread_tick()`에서 에이징 로직 구현
5. 테스트 실행 → 통과!

#### 4단계: MLFQS (2-3일차)
1. 3개 큐 전역 변수 추가
2. 헬퍼 함수 3개 구현
3. `thread_tick()`에서 타임 슬라이스 관리
4. 컴파일 에러 발생

**문제 해결:**
- 함수 선언 누락 → 파일 상단에 선언 추가
- 함수 정의 위치 조정

5. Q0 선점 로직 추가
6. 최종 테스트 → 모두 통과!

### 4.2 어려웠던 점과 해결 방법

#### 문제 1: TIMEOUT 무한 루프
**증상:**
- `priority-preempt` 테스트에서 61초 후 TIMEOUT
- 시스템이 응답하지 않음

**원인 분석:**
- `thread_unblock()`에서 선점 체크 시
- 인터럽트가 비활성화된 상태로 `thread_yield()` 호출
- 무한 루프 발생

**해결 방법:**
```c
// 잘못된 코드
void thread_unblock (struct thread *t) {
    old_level = intr_disable ();
    // ... 코드 ...
    intr_set_level (old_level);
    
    if (t->priority > thread_current()->priority) {
        thread_yield ();  // 인터럽트 상태 불명확
    }
}

// 수정된 코드
void thread_unblock (struct thread *t) {
    old_level = intr_disable ();
    // ... 코드 ...
    t->status = THREAD_READY;
    intr_set_level (old_level);  // 먼저 복원
    // 일반 스케줄링에서는 여기서 선점 안 함
}
```

#### 문제 2: list_front() 에러
**증상:**
```
PANIC: assertion `!list_empty (list)' failed
```

**원인 분석:**
- `cond_priority_cmp()`에서 세마포어 대기열이 비어있는데 `list_front()` 호출
- 조건변수에 대기 중인 스레드가 없을 때 발생

**해결 방법:**
```c
static bool
cond_priority_cmp (const struct list_elem *a, 
                   const struct list_elem *b, 
                   void *aux UNUSED)
{
    struct semaphore_elem *sa = list_entry (a, struct semaphore_elem, elem);
    struct semaphore_elem *sb = list_entry (b, struct semaphore_elem, elem);
    
    // 빈 리스트 체크 추가
    if (list_empty (&sa->semaphore.waiters) || 
        list_empty (&sb->semaphore.waiters)) {
        return false;
    }
    
    struct list_elem *ta_elem = list_front (&sa->semaphore.waiters);
    struct list_elem *tb_elem = list_front (&sb->semaphore.waiters);
    
    struct thread *ta = list_entry (ta_elem, struct thread, elem);
    struct thread *tb = list_entry (tb_elem, struct thread, elem);
    
    return ta->priority > tb->priority;
}
```

#### 문제 3: MLFQS Q0 선점 미동작
**증상:**
- `mlfqs-simplified` 테스트 실패
- Interactive 스레드가 CPU hog보다 우선순위가 낮음

**원인 분석:**
- Q1 실행 중 Q0에 새 스레드가 추가되어도 선점되지 않음
- 요구사항: "Q1 실행 중 Q0에 새 스레드가 추가되면 즉시 실행"

**해결 방법:**
```c
// thread_unblock()에 Q0 선점 로직 추가
if (thread_mlfqs) {
    t->priority = mlfqs_queue_to_priority (t->queue_level);
    mlfqs_add_to_queue (t);
    t->status = THREAD_READY;
    
    // Q0에 새 스레드 추가 시 선점 체크
    struct thread *cur = thread_current();
    if (t->queue_level == 0 && cur != idle_thread && 
        cur->queue_level > 0) {
        intr_set_level (old_level);
        if (!intr_context()) {
            thread_yield();
            return;
        } else {
            intr_yield_on_return();
        }
    }
}
```

