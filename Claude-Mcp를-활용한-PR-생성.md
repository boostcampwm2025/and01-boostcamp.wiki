### 목표
작업 내용 확인, 요약, PR 작성 과정을 1차적으로 AI에게 맡김으로써 팀 전체 개발 생산성을 높일 수 있다.  

## 적용 과정

### Claude desktop 설치

<img width="1699" alt="image" src="https://github.com/user-attachments/assets/e6a65636-fb41-4d53-a4ad-6de78cd6bc17" />

자신의 운영체제에 맞는 프로그램을 설치한다.


### Claude_desktop_config 파일 확인

<img width="1024" alt="image" src="https://github.com/user-attachments/assets/da8ad9b8-bf75-4f70-9220-968a8761e5b8" />

좌측 상단 메뉴 아이콘 > 파일 > 설정 > 데스크톱 앱 > 개발자 > 구성 편집을 누른다.

### Claude_desktop_config 설정

<img width="1095" alt="image" src="https://github.com/user-attachments/assets/b64a8676-2f4b-42fe-82fc-9297c0d1d4db" />

claude_desktop_config 파일이 없다면 만들고 내용을 추가한다.

<img width="725" alt="image" src="https://github.com/user-attachments/assets/371b07b4-d7c1-425c-abf4-fcb7e7aa2976" />

"GITHUB_PERSONAL_ACCESS_TOKEN": "" 부분에 본인 깃허브 엑세스 토큰을 넣어준다.

### Npx 확인

<img width="1024" alt="image" src="https://github.com/user-attachments/assets/da8ad9b8-bf75-4f70-9220-968a8761e5b8" />

Claude 앱을 완전히 종료 후 다시 실행하여 해당 화면으로 돌아온다. <br>
만약 사진과 같이 running 상태가 아니라 에러가 날 경우 node.js를 설치 후 다시 확인한다.

### PR 생성 후 활용

<img width="1022" alt="image" src="https://github.com/user-attachments/assets/1766b8de-7240-4987-b771-3e02c0bbf520" />
작업을 마친 후 PR을 하나 생성하고 Claude에게 다음과 같은 형식으로 말한다.


### 작성된 PR 검토


<img width="1249" alt="image" src="https://github.com/user-attachments/assets/2f1bc791-09e2-41e0-93ce-331eb7b52e4f" />

AI가 작성한 PR 내용을 확인하고 빠진 내용이나 틀린 내용이 있다면 수정한다.




