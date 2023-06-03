# Wiki

학과 : 컴퓨터소프트웨어학부

학번 : 20*****40

작성자 : 김휘수

# 1. Design

## 1-1. Process - Thread : 옷 입히기

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/df84ab08-3aaf-4cfd-815c-bd55d2b36aaf/Untitled.png)

- `struct proc`을 기준으로 xv6가 구현되어 있기 때문에, 이 부분에 대해서는 건드리지 않고 각각의 thread에 대한 새로운 구조체인 `struct pthread_t`를 만들었다.
- process는 `ptable`에서, thread는 `pthread_table`에서 관리한다.
- 각각의 thread가 스케줄러 안에서 **선택이 되면 process를 입고,** **스케줄러를 나가서 작업을 하고,** **돌아와서는 process를 벗어놓는 형태**의 디자인이다.
- 비유적으로 집에서 옷을 입고, 밖에서 일을 하고, 집에 돌아와서 옷을 벗어 놓는 방식이다.
- 앞으로의 설명에서도 옷을 입다(process를 입다), 옷을 벗다(process를 벗다) 등의 표현이 자주 나오게 될 것이다.

### 1-1-1. 자료구조를 나눈 이유

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6adb0ef7-3020-4ffa-9ffb-ec2df894ce79/Untitled.png)

**[Thread의 구조]**

- Thread는 Process와 code, data, file 등의 메모리 영역을 공유하는 부분/register, stack 등 공유하지 않는 부분으로 나누어져 있다.
- 각각의 자료를 편하게 구분하기 위해서 공유하는 부분과 공유하지 않는 부분을 나누었다.
- 공유하는 자료는 모두 `proc`에서 관리한다.
- 공유하지 않는 자료는 모두 `pthread_t`에서 관리한다.
- xv6의 특성상 Thread와 Process의 구분이 힘들지만, 실질적으로 구분하는 것이 프로그래밍에 좋다고 판단했다.

### 1-1-2. Thread Scheduling

두 가지의 Scheduling 방식을 생각할 수 있었다.

두 가지 방법 중에서 **두 번째 방법**이 구현도 용이하고, overhead도 적게 발생하기 때문에 더 좋은 방법이라고 생각하여, 이 방법을 이용해서 구현했다.

1. Thread 단위의 scheduling만을 고려하여, **Thread가 생성된 순서를 기준으로 Scheduling**한다.
2. Processs 단위의 scheduling을 하고, **Process 내부에서 Thread를 Scheduling**한다.
    
    

### 1-1-3. Process - Thread의 data분리

위에서 말했듯이 Process와 Thread는 서로 공유하는 변수와, 분리되어있는 변수가 존재한다. 

Process와 Thread의 구조를 나누고, 서로를 인식하기 위해서 추가적인 변수들이 많지만, 제일 중요한 것들만 나타내면 아래와 같다. 

실질적인 구현에 대해서는 Implementation에서 살펴본다.

**공유하는 Data**

- Page Table
- Directories & Files
- Virtual Memory

**공유하지 않는 Data** 

- State
- Trap Frame
- Context

## 1-2. Memory Design

xv6는 일반적인 OS와 다르게 메모리 공간을 할당한다.

- 일반적인 OS는 메모리 공간을 code, data, heap, stack으로 나눈다.
- 일반적인 OS는 heap과 stack이 서로를 바라보게 자라나고, 가변적인 크기를 갖는다.
- xv6는 메모리 공간을 code, data, fixed stack, heap으로 나눈다.
- xv6는 stack위에 heap이 존재하기 때문에, stack이 더 이상 자라날 수 없고, 크기가 고정되어있다.
- xv6의 heap은 메모리 공간의 최상단을 바라보며 자라난다.

그림과 같은 특별하게 생긴 구조를 갖고, 각 Thread는 stack만을 따로 갖기 때문에 각각의 stack을 하나의 Thread라고 생각을 하고, heap은 그 위에 존재해서 서로가 공유할 수 있도록 만들면 우리가 원하는 Thread의 구현이 가능하다고 생각했다.

### 1-2-1. Memory Recycle

위의 그림과 같은 xv6의 메모리 할당에 대해서, 어떤 Thread가 도중에 종료되어 정리가 되면, 해당 메모리공간이 비는 상황이 발생한다. 

이렇게 비는 부분을 재사용하기 위해서는 해당 구역이 어디인지를 저장해 두었다가 새로운 메모리 할당 요청이 들어왔을 때, 비는 공간에 할당할 수 있는지를 확인하는 방법을 이용한다.

이를 이용해서 쓸데없이 낭비되는 공간을 최소화 할 수 있다. ⇒ Circular Q 구조를 이용해서 비는 공간을 저장해둔다.

**Troubles**

해결하지 못한 문제점으로 뒤의 Trouble Shooting에서 자세히 설명하겠지만, Heap에 대한 할당은 해결하지 못했다.

위와 같은 방법으로 해결할 수 있었던 것은 오로지 stack에 대한 부분 뿐이었다.

## 1-3. Pmanager

다양한 명령어를 통해 프로세스를 제어할 수 있는 프로세스이다.

구조적으로 Shell과 다른 것이 없고, 입력으로 들어오는 문자열 파싱만 잘해주어 인자로 전달하면 된다.

### 1-3-1. 부가적인 system call

- **`int exec2(char* path, char** argv, int stacksize);`**
    - 스택용 페이지를 여러 개 할당받도록 하는 system call
    - xv6에서는 기본적으로 2개의 stackpage를 할당받아서, 하나는 data를 저장하기 위한 용도로, 다른 하나는 guard page로 사용하는데 이러한 stackpage를 여러 개 만든다는 의미이다.
    - `exec` system call과 다른 부분이 거의 없다.
- **`int setmemorylimit(int pid, int limit);`**
    - 특정 프로세스의 memory limit정하여, 그 이상의 메모리를 할당받지 못하도록 만드는 system call이다.
    - 메모리를 할당할 때마다 정해진 한도 이상이 필요한지 확인하여, 한도가 넘게되면 메모리를 할당받아서는 안된다.
    - Process안에 추가적인 변수를 두어서, 메모리 할당할 때 마다 확인하면 된다.

## 1-4. System calls

기본적으로 Process를 위해서 구현되어 있는 system call이나 함수들을 Thread를 위해서 추가하거나 약간의 수정이 필요하다.

### 1-4-1. thread_create

Thread를 생성하기 위해서 필요한 API

**Thread를 생성**하고, **Thread 함수를 실행**하도록 하는 역할을 한다.

구현이 `fork`와 `exec`을 합친 것과 비슷하다. ⇒ `fork`를 통해서 Thread를 새로 생성 & `exec`을 통해서 새로운 start point 설정

**생성된 Thread는 생성한 Thread에 의해서 정리되어야 한다.**

### 1-4-2. thread_exit

Thread를 종료하고 반환값을 돌려주기 위해서 필요한 API

Thread를 종료하는 명령이기 때문에 `exit`과 비슷하다.

만약 thread_exit을 호출한 thread가 Main Thread라면 kill을 통해서 process를 죽이도록 한다. (일반적이지 않은 경우)

### 1-4-3. thread_join

종료된 Thread의 메모리를 정리하고, 저장한 반환값을 받기 위해서 필요한 API

Thread를 정리하는 명령이기 때문에 `wait`과 비슷하다.

- **`thread_join() & thread_create()`의 주체**

초기에는 `thread_join`은 오직 Main Thread만 실행가능한 구현을 생각했었다. 

왜냐하면, `thread_join()`을 악의적인 사용으로, 누군가가 deadlock을 발생시킬 수 있다고 생각했기 때문이다. 

그러나 이는 올바르지 않은 구현이었다.

임의의 thread가 `thread_create()`를 호출할 수 있는 상황이라면, 사용자가 그 thread를 생성하고, return값을 받기 위해서는 `thread_join()`을 사용해야 한다.

그러나 초기에 생각했던 구현은, Main Thread가 아닌 Sub Thread가 thread를 생성했을 때 Main Thread에 종속되는 방식으로 구현했었는데, 이렇게 하면 Main Thread에서 의도치 않은 thread를 정리하는 경우가 발생하기 때문이다.

그래서 새롭게 이 thread를 join해주기 위한 `joiner_thread`를 따로 관리해주었다.

### 1-4-4. fork

Process를 복사하기 위해서 필요한 system call

현재 실행 중인 Process의 정보를 그대로 복사한 Virtual Memory를 생성한다.

이 때, fork를 실행한 주체가 누군가에 따라서 나올 수 있는 경우의 수가 두 가지 존재한다.

1. **Main Thread가 fork를 실행한 경우**
    
    Main Thread는 곧 Process와 같기 때문에, Thread를 포함한 Process의 모든 정보를 그대로 복사해준다. 
    
    그 결과 $P_1$, $T_1 = \{ t_1, t_2, t_3, \cdots  \}$가 복사된 $P'_1$, $T'_1 = \{ t'_1, t'_2, t'_3, \cdots  \}$가 생긴다.
    
2. **그 외의 Thread가 fork를 실행한 경우**
    
    이 경우에는 실행 중인 Thread와 Thread가 입고 있는 Process의 정보만을 복사해준다.
    
    그 결과 현재 실행 중인 Thread $T_1$과 Process $P_1$을 복사한 새로운 Process $P'_1$과 Thread $T'_1$이 생성되고 $T'_1$이 $P'_1$의 새로운 Main Thread가 된다.
    

⇒ 두 경우 process를 정리하는 주체는 fork를 실행한 thread가 된다.

### 1-4-5. exec

Process를 새롭게 만드는 데에 필요한 system call

현재 실행 중인 Process의 정보를 모두 지우고, 새로운 Process 정보를 올려 완전히 새로운 Virtual Memory를 생성한다.

이 때, 어떤 Thread가 `exec`을 호출했느냐에 상관없이, 성공적인 실행에 대해서 다른 모든 Thread를 지우고 호출한 Thread가 새로운 Process의 Main Thread가 된다.

만약에 다른 Thread에 Child Process가 존재하는 경우, 그 Process들을 모두 남아있는 Main Thread의 Child로 만들어 준다.

### 1-4-6. sbrk

Process의 Heap을 할당하는 system call

여러 Thread의 호출에 대해서 알맞게 공간을 할당해주기 위해서 내부에 Lock 구현을 추가해야하며, 할당된 공간은 모든 Thread가 공유해야 한다.

기본적으로 `sbrk`는 `growproc` 함수와 관련이 있기 때문에, `growproc`부분만 수정하면 된다.

### 1-4-7. kill

Process를 강제종료하는 system call

어떤 Thread가 `kill`을 호출했느냐에 상관없이, 모든 Thread를 종료하고 메모리를 정리해야 한다.

### 1-4-8. sleep

Process를 일시적으로 중지하는 system call

`sleep`을 호출한 Thread만 중지되어야 하며, 같은 Process 내의 다른 Thread는 정상적으로 동작해야 한다.

---

# 2. Implement

## 2-1. `Process & Thread`

### 2-1-1. Process Structure

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/21688cc9-4571-4c04-8dcd-3f5514750631/Untitled.png)

- xv6에서의 Process를 나타내는 proc 자료구조이다.
- 다양한 부분이 추가되고 분류에 따라서 위치를 변경하였기 때문에, 메모리 측면에서 비효율적일 수 있다.
- `parent_proc, parent_pthread`
- `memlimit`
- `thread_assign`
- `stacksz`
- `freed_sz[], front, back, freed`
- `main_thread_idx`

### 2-1-2. Thread Structure

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/970c1db8-c708-4f6c-b5c3-059472a618eb/Untitled.png)

- xv6에서의 Thread를 나타내는 `pthread_t` 자료구조이다.
- `th_sz`
- `pid`
- `ptable_idx`
- `thread_id`
- `joiner_pthread`
- `retval`

### 2-1-3. Tables

## 2-2. `Scheduler()`

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b4392555-380e-4496-8b81-486f334f28ad/Untitled.png)

위의 Scheduler 디자인과 실제 작성 코드를 보면서 진행한다. (**코드의 line number가 실제 line number가 아님에 유의)**

### 2-2-1. Pick Process

### 2-2-2. Pick Thread

### 2-2-3. Putting on Process

**`mvThreadToProc()` 구현**

### 2-2-4. Context Switch

### 2-2-5. Taking off Process

**`mvProcToThread()` 구현**

### 2-2-6. Dusting Process

## 2-2. `userinit()`

## 2-3. `fork()`

## 2-4. `exit()`

## 2-5. `wait()`

## 2-6. `wakeup1()`

## 2-7. `kill()`

## 2-8. `setmemorylimit()`

## 2-9. `thread_create() & pthread_fork() & pthread_exec()`

## 2-10. `thread_exit()`

### 2-11. exec.c

**2-11-1. `exec()`**

**2-11-2. `exec2()`**

**2-11-3. `deleteThread() & deleteThreads()`**

**2-11-4. `lock() & unlock()`**

## 2-12. `procInfo()`

## 2-13. System calls

- `setmemorylimit()`, `exec2()`, `thread_create()`, `thread_exit()`, `thread_join()`, `procInfo()` 를 system call로 제공하기 위해서 추가한 내용이다.
- **user.h**에 정의된 system call 함수가 호출되면, **usys.S**에서 해당 함수를 system call로 바꾸어 전달한다.
- 각각의 system call의 번호는 **syscall.h**에 정의되어 있고, 이에 따라서 **syscall.c**에 선언되어 있는 wrapper function을 실행하게 된다.
- **sysproc.c**에 세부적인 wrapper function의 정의가 되어있다.
- 다른 system call과 같이 인자를 받아서 실제 함수를 호출하는 형식으로 되어 있다.

## 2-14. Definitions

---

# 3. Result

## 3-1. Test 1 - Default

## 3-2. Test 2 - Exit

## 3-3. Test 3 - Exec

## 3-4. Test 4 - Kill

## 3-5. Test 5 - 종합 TEST (Test code from 정형수 교수님 OS)

## 3-5. Test 6 - Pmanager

---

# 4. Trouble shooting

## 4-1. Design for Thread

Thread의 Design을 어떻게 할 것인가는 이 과제의 대주제이자, 세부적인 구현을 하기 위해서는 필수적으로 고민해야 하는 것이었다.

두 가지의 Design을 놓고 고민을 했는데, 하나는 process를 thread처럼 이용하는 것과 다른 하나는 thread와 process를 구분하는 것이었다.

### 4-1-3. 결론

Thread와 process를 분리한 디자인을 선택했고 새로운 자료구조인 `pthread_t`를 만들어서 진행했다.

다 구현한 뒤인 지금 생각해보면, 확실히 pointer연산만 해주면 되는 `proc` 자료구조를 thread 처럼 이용하는 방법이 코딩측면에서 더 나아보인다.

그렇지만, linked list 구현을 어려워하기도 하고, `proc`을 thread의 자료구조로 사용한다는 디자인이 좋아보이지 않았다.

또한 각 부분을 모듈화해서 구현하거나, logic을 직관적으로 이해하기 힘들다고 생각했다.

그래서, thread를 위한 자료구조를 만들고, 그 thread가 process라는 옷을 입고 작업을 하는 디자인을 선택했다.

## 4-2. Process & Thread Group

구현을 제일 어렵게 했던, 부분으로 가장 애를 먹고, 이해하기 힘들었던 부분이다.

Thread에 대해서, Process에 대해서 제대로 이해하지 못했기 때문에 생긴 일이었다.

아래와 같은 질문들에 대해서 정확히 파악하고, 구현을 했어야 하는데, 그렇지 못했기 때문에 구현 방향이 지속적으로 바뀌면서 결국에는 깔끔하지 못한 구현이 되어버렸다.

1. Sub Thread가 fork한 것은 Thread인가 Process인가?
2. Main Thread가 fork한 것은 Thread인가 Process인가?
3. Sub Thread가 fork한 것은 누구의 것인가?
4. Main Thread가 fork한 것은 누구의 것인가?
5. Sub Thread가 thread_create한 것은 누구의 thread인가?
6. Main Thread가 thread_create한 것은 누구의 thread인가?
7. Sub Thread는 누가 메모리 정리를 해주는가?
8. Main Thread는 누가 메모리 정리를 해주는가?

### 4-2-1. `fork()`

`fork`란, 새로운 process를 만들어주어, xv6 기준으로 완전히 새로운 virtual memory를 만드는 행위이다. 

즉, **`fork`를 하게 되면**, 비록 `fork`된 process가 부모 프로세스의 복사라고 하여도, **완전히 구분된 process**라는 것이다.

그렇기 때문에, 1번 2번 질문에 대한 대답은 모두 Process이다.

단, 복사하는 내용에서 차이가 존재하는데, Sub Thread가 `fork`하는 경우에는, Sub Thread의 내용만 복사된다. 반면에 Main Thread가 `fork`하는 경우에는, Process 전체가 복사된다.

또한 이 상황에서 3,4번 질문으로 이어지게 되는데, `**fork` 된 Process는 분명히 현재 Process의 Child이다.** 그렇지만, 나의 디자인에서는 **Process와 Thread가 구분**되기 때문에, 어떤 Thread의 Child인지, 다르게 말하면, 이 **Process의 parent가 어떤 Thread인지 구분해야한다**라는 문제가 발생한다.

따라서, 3,4번 질문의 답 역시 해당 Process를 `fork`한 Thread의 것이고, 이를 구분해주기 위해서 Process에 `parent_thread`라는 변수를 추가했다.

### 4-2-2. thread_create()

`thread_create()`란, 새로운 thread를 만들어주는 것이다.

Thread과제이기 때문에 6번의 질문에 대한 답은 너무나도 당연하게, Main Thread의 것이다. 그러나 나는 처음에는 Thread를 Process에만 종속되는 존재라고 생각했다. 그렇기 때문에, Sub Thread가 `thread_create`해도 그것은 Process에 종속되는(Main Thread에 종속되는) 것으로 생각했다. 이 부분에서 잘못 생각했기 때문에, thread_join에서도 잘못된 구현을 했었다.

잘못 생각한 이유는, 내 구현은 Process와 Thread가 나누어져있고, Thread가 Process를 입기 때문에, 당연히 Main Thread 아래에 있다고 생각했기 때문이다.

그러나 Sub Thread가 thread를 만들어 그 return 값을 이용해서 다른 작업을 할 수도 있었기 때문에, 타당하지 않은 구현이었고 무엇보다 Main Thread가 만들지 않은 Thread를 Main이 정리해줘야한다는 이상한 구조가 만들어진다.

그렇기 때문에 5번 질문에 대한 올바른 답변은 Sub Thread이다.

이렇게 된다면, 7,8번의 질문도 자연스럽게 해결된다. 왜냐하면, Child는 Parent가 정리하는 구조이기 때문에, 각각 만들어준 Thread가 정리해주면 된다.

### 4-2-3. Group

결론적으로 나는 다음과 같은 방식으로 Process와 Thread가 묶인다는 것을 제대로 이해하지 못하고 구현했기 때문에 어려움을 겪었다.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8d808d25-87e7-4e6a-9110-a7ed1857413f/Untitled.png)

## 4-3. Free Page & Heap

종합 테스트의 Stress Test를 겪고 나니, Free Page를 관리해야 한다는 생각이 들었다.

처음에는 Page단위로 관리하기 위해서 총 4GB의 메모리를 4KB로 나누어 배열로 만들어서 index를 1개의 page를 나타내는 방식으로 구현을 하려고 했으나, 너무 큰 숫자여서 xv6에서 컴파일이 되지 않았다.

그래서 어떻게 구현을 해야 나의 옷입히기 디자인과 비슷한 색으로 구현할 수 있을까 고민했다.

포인터로 비어있는 공간을 가리키도록 하는 방법은 나의 디자인과 완전히 반대되는 방법이었기 때문에, 다른 방법이 필요했고, 결국에는 배열을 이용한 Circular Q를 통해서 free fage를 관리했다. Circular Q에 stack이 free 될 때마다 하나씩 push하고, 새로 할당할 때는 이것을 이용한 뒤에 하나씩 pop하는 방법을 사용했다.

이렇게 Free Page를 관리하고 나니, Heap 영역도 사실 비어있는 공간에 할당할 수 있기 때문에, 이를 이용해서 할 수 있지 않을까라는 생각이 들었다.

그런데 이 부분은 구현이 너무 어려웠다. 왜냐하면, Q에 있는 빈 공간은 무작위적으로 들어가있다. 다시 말하면, Q에 있는 순서는 virtual memory의 크기순서로 정렬되어 있지 않다.

이것은 사실 heap만을 할당할 때에는 문제가 되지 않는다. 왜냐하면, 떨어져있는 공간이라도, heap 영역이기 때문에 할당자체는 할 수 있기 때문이다. 문제는 이 위에 stack을 할당해야하기 때문에 발생한다. 예를 들어 다음과 같은 상황을 생각해보자.

# 5. Review

과제를 다하고 리팩토링을 하는 과정에서, 코드가 너무 누더기처럼, 흔히 말하는 spaghetti code처럼 구현했다는 생각이 든다.

처음에 완전히 틀을 잡고 한 MLFQ 과제와는 다르게, 실수한 부분들이나 잘못 생각한 부분들이 있다보니 계속 구현방향이 바뀔 수 밖에 없었고, 그 과정에서 끼워맞추는 코딩을 하는 바람에 코드의 질이 많이 낮아졌다.

굳이 정의하지 않아도 되는 함수를 정의하기도 하고, coupling은 쓸데없이 높고, cohesion은 낮은 코딩이 완성되었다. 또한 계속 반복해서 초기화를 하거나, 쓸데없이 초기화를 하는 등의 코딩을 했다.

주석이나 commit도 이전과는 다르게 세세하지 않게 쓰는 모습을 발견했다.

과제가 어렵기는 했지만, 코딩하는 방법을 제대로 지키지 못한 것이 아쉽다.

그래서 리팩토링을 하기 보다는 그대로 놔두기로 했다. 

나중에라도 다시 과제를 리뷰하면서 찾아볼 때, 이런식으로 구현을 했었구나, 지금은 어떻게 다른가를 복기해보기 위한 용도로 쓰기 위해서다.