## Firebase Authentication란?

**사용자 인증을 위한 백엔드 서비스로,  
자체 서버 없이도 인증 기능을 제공하며 필요 시 자체 서버와 혼합하여 사용할 수 있도록 SDK를 지원합니다**

<img width="1019" height="496" alt="image" src="https://github.com/user-attachments/assets/03e7a2ce-8db1-481e-a382-8b43f300a3bf" />
<br>


## 주요 기능
### FirebaseUI 인증

**Firebase Authentication과 연동된 기본 로그인 UI를 제공하여  
인증 기능을 빠르게 구현할 수 있도록 지원합니다**

<img width="1009" height="368" alt="image" src="https://github.com/user-attachments/assets/4a34b9f3-beb8-4738-a29e-1068a88c9ac3" />

<br><br><br><br>


### Firebase Authentication SDK

**클라이언트 애플리케이션에서 Firebase Authentication을 사용하기 위한 SDK로,  
이메일/비밀번호 및 소셜 로그인 등의 인증 로직을 직접 구현할 수 있도록 지원합니다 
인증 성공 시 사용자 정보와 ID Token을 제공하며,  
UI를 자유롭게 구성할 수 있어 커스터마이징이 필요한 서비스에 적합합니다**

<img width="996" height="549" alt="image" src="https://github.com/user-attachments/assets/8087ed4b-9012-44c0-acde-d49869ed003b" />
<br><br><br><br>


### 부가 기능

**Firebase Authentication은 다중 인증(MFA), 커스텀 인증 제어,  
SAML 및 OpenID Connect 연동, 사용자 활동 로깅,  
멀티테넌시 및 엔터프라이즈 지원 등 확장 기능을 제공합니다**

<img width="993" height="534" alt="image" src="https://github.com/user-attachments/assets/fda9d044-ddd3-42de-b35c-d7dc532092d3" />
<br><br><br><br>


## 프로젝트에서의 활용

**memorip에서는 Firebase Authentication을 사용자 인증 수단으로 사용하며,  
로그인 성공 시 발급되는 Firebase ID Token을 자체 서버로 전달합니다.  
이후 서버에서 Firebase sdk를 이용해 토큰을 검증하고 사용자 인증을 처리하는 구조를 선택했습니다.**

<img width="1010" height="448" alt="image" src="https://github.com/user-attachments/assets/62dc876d-e94a-46b9-833d-85c05f8d824d" />

