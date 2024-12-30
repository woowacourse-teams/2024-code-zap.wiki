[인기 태그 기능 추가](https://github.com/woowacourse-teams/2024-code-zap/pull/997)

해당 PR에서 데이터를 저장한 시점에 따라 조회가 되는지 아닌지에 대한 로직, 즉 시간에 의존한 테스트가 있어요.

시간은 개발자가 제어할 수 없는 영역이기 때문에 보통 [mocking](https://www.baeldung.com/java-override-system-time)을 하거나 더미데이터를 사용해서 진행해요.

저는 시간 자체를 mocking하는 것보다는 더미데이터를 활용해서, 기간이 지난 데이터를 미리 넣어두는 것이 간편하다고 판단해서 해당 방식을 선택했어요. 더미데이터는 @Sql 어노테이션을 활용하면 작성한 sql 파일을 실행하여 저장할 수 있어요.

# @Sql의 동작 원리

그렇다면 @Sql은 어떻게 동작할까요?

<img width="627" alt="image" src="https://github.com/user-attachments/assets/a7d4e3d9-4f08-4cb7-ba7e-a6a71b9a5ee4" />

내부적으로 SqlScriptsTestExecutionListener에 의해 실행되어요.

### SqlScriptsTestExecutionListener?

이름에서 유추해보면 "테스트에서 sql 스크립트 파일을 실행하기 위한 객체다" 라는 느낌이 나죠? 맞아요. 지정한 시점(모든 테스트 메서드 실행 전에 한 번, 또는 실행 후)에 sql script를 실행하는 객체에요.

SqlScriptsTestExecutionListener은 내부적으로 TestExecutionListener를 상속 받아요. 우리는 TestExecutionListener를 통해 테스트라는 이벤트가 발생할 경우 전후 동작을 지정할 수 있어요.

<img width="480" alt="image" src="https://github.com/user-attachments/assets/df37fab5-1894-45be-805f-1ed17ee6d259" />

해당 인터페이스의 메서드를 보면 이해가 조금 더 쉬울 거에요.

### 잠깐 !

그런데 TestExecutionListener...? 조금 익숙하지 않나요? 사실 우리 서비스에서는 TestExecutionListener를 이미 사용하고 있어요.

테스트 시에 사용하는 데이터베이스가 하나이기 때문에 테스트에서 격리를 위해 사용한 [DatabaseCleaner](https://github.com/woowacourse-teams/2024-code-zap/pull/529)가 AbstractTestExecutionListener를 상속받고 있어요.

DatabaseCleaner는 매 메서드 실행 직전 데이터베이스의 모든 table을 truncate 해요.

바로 여기서 문제가 발생했어요.

# 문제

## @Sql을 붙였는데 더미데이터가 생기지 않아요 ㅠㅠ

앞에서 더미데이터를 활용해서 테스트를 진행하려고 했다는 것, 기억하죠?

TagServiceTest에서 작성한 테스트는 예상대로라면 더미데이터를 넣었으니, 조회하는 로직에 대해 테스트가 통과해야 했어요.

<img width="947" alt="image" src="https://github.com/user-attachments/assets/c8220882-b5ee-4e94-a3b5-e220a19495ff" />

그런데 테스트는 실패했어요.

<img width="745" alt="image" src="https://github.com/user-attachments/assets/bc3aa375-c661-465d-9724-5c5cdc3e2053" />

테스트 결과를 봤을 땐, "예외 메시지는 더미데이터에서 저장한 데이터가 없다"였어요.

아니, 분명히 메서드 레벨에 @Sql을 넣었는데 없다뇨?

## 테스트 리스너의 순서!

모든 Service Layer의 테스트 클래스는 위의 클래스를 상속받아 격리를 하고 있어요. 따라서 데이터가 아예 없다는 것은 DatabaseCleaner는 작동을 했다는 것을 의미해요.

<img width="238" alt="image" src="https://github.com/user-attachments/assets/5b970185-b3e8-46e5-b5ea-396feb062e7a" />

그러면, SqlScriptsTestExecutionListener가 실행되지 않았던 것일까요?

<img width="1073" alt="image" src="https://github.com/user-attachments/assets/c78b04a1-02d0-4e1e-8db0-fae369b09cb0" />

디버깅을 해보면 실행이 되는 것을 파악할 수 있어요.

그러면 여기서 알 수 있는 사실이 있어요.

1. SqlScriptsTestExecutionListener가 실행되어 데이터가 추가되었다.
2. DatabaseCleaner가 실행되어 전체 데이터가 지워졌다.

<img width="1211" alt="image" src="https://github.com/user-attachments/assets/76d0ccad-e4f3-4f8d-aa78-34faeaca83b5" />

무엇인가 순서의 문제가 있는 것 같죠?

TestContextManager를 디버깅해보면 현재 테스트에 수행되는 TestContext의 정보를 알 수 있어요.

![image](https://github.com/user-attachments/assets/ad072940-afc1-49c6-9929-35756448b048)

역시나!

그런데 두 TestExecutionListener가 동시에 실행될 경우, 커스텀으로 등록한 DatabaseCleaner는 기본 Listener가 실행된 후에 실행되어요.
따라서 SqlScriptsTestExecutionListener가 실행된 후 DatabaseListener가 실행되기 때문에 더미데이터가 넣어졌다가 다시 격리를 위해 truncate 되어버려요.

따라서 DatabaseListener의 우선순위를 낮추기 위해 Listener의 순서를 반환하는 메서드를 재정의했어요.
SqlScriptsTestExecutionListener의 우선순위가 5000이기 때문에 SqlScriptsTestExecutionListener보다 하나 더 높은 4999로 지정했어요.
<img width="402" alt="image" src="https://github.com/user-attachments/assets/b493acaf-0d68-4356-9424-80a61fd1237f" />

---

이렇게 순서를 재정의하게 되면, 흐름은 다음과 같아요.

1. 두 TestExecutionListener가 충돌
2. 커스텀 리스너에 충돌 설정 (mergeMode = TestExecutionListeners.MergeMode.MERGE_WITH_DEFAULTS)에 의해 AnnotationAwareOrderComparator가 동작
<img width="882" alt="image" src="https://github.com/user-attachments/assets/c469d99b-e977-40b0-a8f4-6deafbe60261" />
<img width="669" alt="image" src="https://github.com/user-attachments/assets/44a34089-2329-4ecd-9668-8f7edda1b1ad" />

3. @Order 기준으로 우선순위가 높은 Listner부터 실행
4. 4999인 DatabaseListener 실행 후, 5000인 SqlScriptsTestExecutionListener 실행

혹시 이해가 안되거나 더 나은 처리 방식이 있다면 이 부분도 말해주세요~!
