# Docker 아키텍처 및 배포 과정

## 로컬(개발용)에서 docker 실행 방법

1. `docker compose up -d`
> 백그라운드에서 실행 (로컬에서 백엔드 실행할 때 이걸로 실행)

2. `docker compose down backend`
> 실행중인 'backend' 컨테이너만 정지 및 삭제

3. docker compose down
> 실행 중인 컨테이너들을 모두 정지시킨 후 삭제
데이터는 삭제 안됨!!

4. `docker compose down -v`
> 컨테이너 모두 정지하고 데이터까지 삭제 (조심해서 써야 함.) 로컬db라면 써도 됨.


### docker 서비스 별로 중지, 실행 시키고 log를 따로 볼 수 있음.

서비스 이름은 backend, db 두개를 사용하면 됨.

```yaml
services:
  backend: 
  db:
```

예시: 
- `docker compose down backend` : backend만 내리기
- `docker compose logs backend` : backend 로그 보기

---

## Docker 개념

- Docker : 애플리케이션을 가벼운 컨테이너로 패키징해, 어떤 환경에서든 동이랗게 실행할 수 있게 만드는 플랫폼.

[참고1:AWS](https://aws.amazon.com/ko/docker/)
[참고2:Oracle](https://www.oracle.com/kr/cloud/cloud-native/container-registry/what-is-docker/)

- Docker Compose
  - 여러 컨테이너를 하나의 파일로 정의하고 관리
  - 서비스 간 의존성, 네트워크, 볼륨을 같이 관리한다.
  - docker-compose.yml 파일로 관리


- Docker 의 장점
  - 일관된 환경 설정
  - 가벼움 (VM보다)
  - 추가 및 이동에 용이

---

## 현재 자동 배포 시나리오

1. dev에 merge or push 했을 때, server/** 나 docker-compose.yml 파일이 변경되면 workflow 실행
2. server/** 의 코드를 Dockerfile로 이미지 빌드
3. Docker Hub에 'hjunng/memorip-backend:latest'로 푸시
4. 서버에 ssh로 접속
5. 최신 이미지 Pull 및 백엔드만 재시작

---

## Memorip 프로젝트 docker-compose

### 전체 구조
```yaml
services:
  backend:    # Spring Boot 애플리케이션
  db:        # PostgreSQL 데이터베이스
  autoheal:  # 자동 복구 서비스

volumes:
  postgres_data:  # DB 데이터 영구 저장

networks:
  memorip-network:  # 서비스 간 통신 네트워크
```

## 서비스 별 주요 설정

### backend 서비스

- **이미지**: Docker Hub의 `hjunng/memorip-backend:latest` (GitHub Actions에서 빌드)
- **포트**: 8080 (외부 접근 가능)
- **의존성**: DB가 healthy 상태가 된 후 시작 (`depends_on: db`)
- **헬스체크**: 30초마다 `/actuator/health` 엔드포인트 확인
- **자동 재시작**: `unless-stopped` (수동 중지 제외하고 자동 재시작)
- **네트워크**: `memorip-network`를 통해 `db:5432`로 접근

### db 서비스

- **이미지**: `postgres:15-alpine`
- **포트**: 5432
- **볼륨**: `postgres_data`로 데이터 영구 보존 (컨테이너 삭제 후에도 유지)
- **타임존**: Asia/Seoul
- **헬스체크**: 10초마다 `pg_isready`로 연결 준비 상태 확인

### autoheal 서비스

- **기능**: `autoheal=true` 레이블이 있는 컨테이너를 모니터링하여 unhealthy 상태 시 자동 재시작
- **체크 주기**: 5분마다 확인
- **시작 보호**: 컨테이너 시작 후 10분 동안은 재시작하지 않음 (초기화 시간 고려)

### volumes 및 networks

- **postgres_data**: DB 데이터를 영구 저장하는 볼륨
- **memorip-network**: 서비스 간 통신을 위한 bridge 네트워크 (서비스 이름으로 접근 가능)
