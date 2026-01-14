## 참고한 문서
### [Android에서 Firebase 인증 시작하기](https://firebase.google.com/docs/auth/android/start?hl=ko&_gl=1*1l5bs3j*_up*MQ..*_ga*MTAxMDY4OTI4NC4xNzY4Mzc4MDgz*_ga_CW55HF8NVT*czE3NjgzNzgwODIkbzEkZzAkdDE3NjgzNzgwODIkajYwJGwwJGgw) 
### [Google on Android로 인증](https://firebase.google.com/docs/auth/android/google-signin?hl=ko&_gl=1*14r2wc6*_up*MQ..*_ga*MTAxMDY4OTI4NC4xNzY4Mzc4MDgz*_ga_CW55HF8NVT*czE3NjgzNzgwODIkbzEkZzAkdDE3NjgzNzgwODIkajYwJGwwJGgw)
### [구글 로그인 예시](https://github.com/firebase/snippets-android/blob/0973297560988a09dd6ae793077499b2c7302cef/auth/app/src/main/java/com/google/firebase/quickstart/auth/kotlin/GoogleSignInActivity.kt#L66-L77)

## 적용 과정

### 1. 의존성 추가

<img width="959" height="223" alt="image" src="https://github.com/user-attachments/assets/7ddd9e8f-ea54-4f8d-a27f-77404fa0403e" />

### 2. FirebaseAuth 객체

**FirebaseAuth는 앱의 로그인 상태랑 사용자 인증을 관리하는 Firebase 인증 관리자 객체**

<img width="983" height="748" alt="image" src="https://github.com/user-attachments/assets/0dacc62e-8662-4a86-912f-778d8721de60" />

### 3. auth 객체를 이용해 회원 가입 처리(이메일 + 비밀번호)

**별도의 이메일 인증은 없이 형식만 맞으면 회원가입이 되는 구조** 
<br><br>

<img width="991" height="612" alt="image" src="https://github.com/user-attachments/assets/5bd6c6f0-79e4-44b0-90fb-3440b45b386b" />

### 4. 로그인과 정보 엑세스

<img width="1005" height="617" alt="image" src="https://github.com/user-attachments/assets/f59412f6-e28b-4314-9f41-d08543f8c1c1" />
<img width="1000" height="541" alt="image" src="https://github.com/user-attachments/assets/10751456-0f7b-4235-8959-aedd6e210cce" />

## 구글 로그인 추가 과정

### 1. 로그인 제공 업체 추가

**파이어베이스 콘솔에서 설정**

<img width="969" height="329" alt="image" src="https://github.com/user-attachments/assets/6c4bde51-0b02-4fa4-8473-4d0682cbc374" />

### 2. 구글 로그인 요청 인스턴트화

**구글 클라우드 콘솔에 접속해 web_client_id를 가져와야 합니다(없으면 생성)**

<img width="917" height="368" alt="image" src="https://github.com/user-attachments/assets/0dc3479f-38ae-4ad2-ab5e-d663383d2e14" />

### 3. 구글 로그인 호출

**CredentialManager는 안드로이드 OS가 제공하는 통합 자격증명 관리 및 조회 API**

```
로그인 호출 흐름
[App]
 ↓
CredentialManager (credentials)
 ↓
Play Services Adapter (credentials-play-services-auth)
 ↓
Google Identity SDK (googleid)
 ↓
Google Account on Device
```

<img width="430" height="94" alt="image" src="https://github.com/user-attachments/assets/080571a5-e9b7-4e58-b2c5-e2a61b52877f" />

### 4. 구글 계정 확인 후 로그인

**이후에는 앱 종료시에도 Firebase Authentication SDK가 로그인 상태를 자동으로 유지·복원·관리한다.**

<img width="925" height="369" alt="image" src="https://github.com/user-attachments/assets/aa7723b4-3edc-4312-9a0b-37978d9ca977" />









