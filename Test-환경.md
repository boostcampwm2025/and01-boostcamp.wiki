# 프로젝트에서 사용된 테스트
안드로이드 Test에는 다양한 방법이 있습니다. 그 중에서도 UnitTest (Mockk, Fake 활용), AndroidTest, Robo테스트, Monkey 테스트를 활용하여 테스트 하고자 합니다.

## UnitTest
안드로이드에서 제공하는 단위 테스트 입니다. Unit Test는 소프트웨어에서 실행할 수 있는 가장 작은 단위인 함수, 메소드 같은 부분을 테스트하는 것입니다.

<img width="294" height="151" alt="image" src="https://github.com/user-attachments/assets/0482f1fa-6496-4996-acf2-5802eb3e760f" />

> 안드로이드 패키지 내에 존재하는 src/test [unitTest] 경로에 코드 추가

테스트 작성 방식에는 여러 방법들이 있지만, 가장 무난하게 사용되는 Given-When-Then으로 테스트 코드를 작성합니다.
Given은 테스트 시 필요한 조건이나 상황들을 미리 준비하는 단계입니다. `val repository = FakeRepository()`와 같이 객체를 미리 준비하는 것들을 생각해 볼 수 있습니다.    
When은 테스트에서 검증하고자 하는 핵심 기능이나 설명입니다. `repository.onAction(PlaceDetailAction.BackBtnClick)` 뒤로 가기 버튼을 눌렀을 경우에 대한 함수 처리를 테스트해 볼 수 있습니다.    
Then은 검증 결과를 확인하는 단계입니다. `assertEquals("기대값", "실제값")` 처럼 When 단계에서 확인하고자 했던 대상이 실제 예상한 값이 나왔는 지 비교하는 단계입니다.

>[!CAUTION]
> 단위 테스트 단계에서 coroutine 내 테스트를 위해 `kotlinx-coroutines-test`를 추가해서 사용해야 합니다. 
> ViewModel 테스트 단계에서는 기본적으로 coroutine을 사용하는 경우가 많기 때문에 해당 설정은 반드시 필요합니다.

### Mockk
네트워크 응답을 정해두고 해당 응답에 대한 처리가 제대로 되는 지를 테스트하기 위해서는 `mockk`을 추가하여 테스트 할 수 있습니다. `mockk`의 기본적인 테스트 방법은 테스트 대상을 제외한 나머지를 `Stub()` 처리하고, 사용자가 응답을 정해준 대로 해당 값을 반환합니다. 
> `mockk`객체 생성 시 `relaxed = true`를 사용하여 `Stub()`처리 된 값들이 Default 값을 반환하도록 설정할 수는 있습니다. 다만 Logging처럼 반환 값이 크게 상관 없을 경우에만 설정하는 것이 좋습니다.

<img width="1080" height="38" alt="image" src="https://github.com/user-attachments/assets/9923a548-bb16-4016-b3a7-300f0a4fbe91" />    
사진과 같이 특정 값에 대해서 return 값을 미리 지정합니다. 해당 함수 호출 시 return 값을 지정하고, 해당 함수가 호출 되었을 때의 흐름을 테스트할 수 있습니다.

> [!CAUTION]
> `io.mockk:mockk` 라이브러리 추가가 필요합니다.

### Fake
기존 사용하던 클래스를 임의로 생성한 클래스로 대체하여 테스트할 때 사용합니다. 함수를 호출한 것보다 호출한 결과 어떻게 변경되는 지가 중요할 때 사용합니다. 

<img width="479" height="45" alt="image" src="https://github.com/user-attachments/assets/b6c1315f-ef3b-46c0-8423-0d95627cc479" />    
인터페이스로 구성된 PlaceRepository를 상속하는 FakeRepository를 생성하고 이를 ViewModel의 Repository 부분에 넣어서 순수하게 ViewModel의 로직만 테스트할 때 용이하게 사용됩니다.

## AndroidTest
안드로이드에서 제공하는 테스트입니다. 이는 단위 테스트와 다르게 안드로이드 프레임워크에 의존성이 있는 것에 대한 테스트를 진행할 때 사용합니다.
특히 UI와 관련된 것을 테스트할 때 자주 사용합니다.

<img width="544" height="236" alt="image" src="https://github.com/user-attachments/assets/974bbd43-fbc5-4a9a-b50a-dc316c6b5fd4" />
> 안드로이드 패키지 내에 존재하는 src/androidTest 경로에 코드 추가

JVM 환경에서 실행되는 Local Unit Test와 달리, AndroidTest는 실제 Android 환경에서 실행되기 때문에 Context가 필요한 작업이나 프레임워크 의존 로직을 테스트할 수 있습니다.

## MonkeyTest
안드로이드 실기기 혹은 에뮬레이터에서 사용할 수 있는 명령줄 도구입니다.
원숭이처럼 아무렇게나 테스트한다고 해서 MonkeyTest로 이름이 지어졌습니다.
이름의 유래대로 굳이 스크립트 혹은 테스트 시나리오를 정하지 않아도 랜덤으로 이벤트를 발생시키기에 전반적인 테스트를 진행할 때 좋습니다.
랜덤으로 여러 이벤트를 마구잡이로 발생시키기에 스트레스 테스트에도 좋습니다.

```script
adb shell monkey [options] <event-count>
```

실기기 혹은 에뮬레이터에 기기를 연결한 후에 해당 명령어를 입력하게 되면 랜덤한 이벤트가 동작되는 것을 확인할 수 있습니다.
options에는 다양한 조건이 있어 확인하고 사용하면 될 것 같습니다.

## Firebase Robo 테스트
Firebase의 TestLab에 통합된 테스트 도구입니다. 해당 테스트는 UI 구조를 분석하고, 사용자 활동을 시뮬레이션하여 체계적인 탐색을 진행합니다.
Firebase에서 TestLab에 들어가서 테스트하고자 하는 apk 버전을 올려주시면 됩니다. 그리고 스크립트는 반드시 테스트하고자 하는 시나리오를 json 구조로 작성하여 추가하면 됩니다.
> 굳이 따로 없다면 추가하지 않아도 됩니다.

테스트 설정은 DefaultTestSetting을 사용하면 됩니다.
DefaultTestSetting의 경우, [SDK26 / SDK30 / SDK36] 버전의 세로형 일반 안드로이드 기기를 대상으로 설정되어 있습니다.
26은 minSdk / 30은 중간 sdk 버전의 임의값 / 36은 targetSdk 입니다.
> 스크립트 혹은 sdk 버전 추가 필요 시 넣어주시면 됩니다.

이렇게 설정하고 테스트를 진행하고 나면, 어떤 경로로 테스트 했는지와 결과를 분석하여 보여줍니다.
이를 활용하여 처리하면 좋습니다.

<details>
<summary> 예시 </summary>
<img width="1875" height="2110" alt="image" src="https://github.com/user-attachments/assets/78e9e8dd-1bf8-4cfc-bd5f-fb996e77a584" />
</details>

## Firebase Crashlytics
Firebase에서 제공하는 서비스입니다. 해당 서비스는 Crash가 발생했을 때 발생한 Error TraceStack과 발생한 화면, 버전, 기기 등 다양한 정보를 보여줍니다.
단독으로 사용한다면 다른 테스트 유저들에게서 발생하는 Crash를 반영하여 처리할 수 있습니다.

위에서 소개했던 Test들 중 Monkey 혹은 Robo와 같이 활용하면 랜덤으로 발생하는 여러 이벤트 중 Crash가 발생하는 것들을 빠르게 처리할 수 있습니다.