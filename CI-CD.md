# CI/CD 파이프라인 구축 가이드
## GitHub Actions + Docker + Docker Hub + AWS EC2

## 목차
1. [개요](#개요)
2. [CI/CD란?](#cicd란)
3. [사용 기술 스택](#사용-기술-스택)
4. [전체 아키텍처](#전체-아키텍처)
5. [사전 준비사항](#사전-준비사항)
6. [단계별 구축 가이드](#단계별-구축-가이드)
7. [GitHub Actions 워크플로우](#github-actions-워크플로우)
8. [트러블슈팅](#트러블슈팅)
9. [보안 고려사항](#보안-고려사항)
10. [최적화 팁](#최적화-팁)
11. [참고 자료](#참고-자료)

---

## 개요

본 문서는 **GitHub Actions**, **Docker**, **Docker Hub**, **AWS EC2**를 활용하여 자동화된 CI/CD 파이프라인을 구축하는 방법을 설명합니다.

### 왜 이 스택을 선택했나?

- **GitHub Actions**: 코드 저장소와 통합된 무료 CI/CD 플랫폼
- **Docker**: 일관된 환경 보장 및 배포 간소화
- **Docker Hub**: 컨테이너 이미지 중앙 저장소
- **AWS EC2**: 유연하고 확장 가능한 서버 환경

---

## CI/CD란?

### Continuous Integration (CI)
지속적 통합으로, 코드 변경사항을 자동으로 빌드하고 테스트하는 과정입니다.

**주요 단계:**
1. **코드 푸시** → GitHub 저장소
2. **자동 빌드** → 애플리케이션 컴파일
3. **테스트 실행** → 단위 테스트, 통합 테스트
4. **이미지 빌드** → Docker 이미지 생성

### Continuous Deployment (CD)
지속적 배포로, 테스트를 통과한 코드를 자동으로 프로덕션 환경에 배포하는 과정입니다.

**주요 단계:**
1. **이미지 푸시** → Docker Hub에 업로드
2. **서버 접속** → AWS EC2 인스턴스
3. **컨테이너 배포** → 새 버전 실행
4. **무중단 배포** → 서비스 중단 최소화

### CI/CD의 이점

```
수동 배포 (전통적 방식):
개발 → 수동 빌드 → 수동 테스트 → 수동 서버 접속 → 수동 배포
⏰ 시간: 30분 ~ 2시간
❌ 오류 가능성: 높음
😰 스트레스: 높음

CI/CD 자동화:
개발 → git push → ✨ 자동으로 모든 과정 실행 ✨
⏰ 시간: 3~5분
✅ 오류 가능성: 낮음
😊 스트레스: 낮음
```

---

## 사용 기술 스택

### 1. GitHub Actions
**역할**: CI/CD 오케스트레이션

**특징:**
- GitHub과 완벽한 통합
- YAML 기반 워크플로우 정의
- 무료 public 저장소 (월 2,000분)
- 다양한 사전 구축 액션 (GitHub Marketplace)

**공식 문서**: https://docs.github.com/actions

### 2. Docker
**역할**: 컨테이너화

**특징:**
- 환경 일관성 보장
- 경량 가상화
- 빠른 시작 시간
- 이미지 레이어 캐싱

**공식 문서**: https://docs.docker.com

### 3. Docker Hub
**역할**: 컨테이너 이미지 레지스트리

**특징:**
- 무료 public 저장소
- 자동화된 빌드 지원
- 이미지 버전 관리
- 글로벌 CDN

**공식 사이트**: https://hub.docker.com

### 4. AWS EC2
**역할**: 프로덕션 서버

**특징:**
- 유연한 인스턴스 타입
- 자동 스케일링
- 높은 가용성
- 다양한 리전

**공식 문서**: https://docs.aws.amazon.com/ec2

---

## 전체 아키텍처

### 파이프라인 흐름도

```
┌─────────────────────────────────────────────────────────────┐
│                    개발자 워크플로우                          │
└─────────────────────────────────────────────────────────────┘
                              │
                              │ git push
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      GitHub Repository                       │
│                    (소스 코드 저장소)                         │
└─────────────────────────────────────────────────────────────┘
                              │
                              │ Trigger (on: push)
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      GitHub Actions                          │
│                     (CI/CD Runner)                           │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Job 1: Build & Test                               │    │
│  │  1. Checkout 코드                                  │    │
│  │  2. 의존성 설치                                    │    │
│  │  3. 테스트 실행                                    │    │
│  │  4. Docker 이미지 빌드                             │    │
│  └────────────────────────────────────────────────────┘    │
│                              │                               │
│                              ▼                               │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Job 2: Push to Docker Hub                         │    │
│  │  1. Docker Hub 로그인                              │    │
│  │  2. 이미지 태그 지정                               │    │
│  │  3. 이미지 푸시                                    │    │
│  └────────────────────────────────────────────────────┘    │
│                              │                               │
│                              ▼                               │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Job 3: Deploy to EC2                              │    │
│  │  1. EC2 인스턴스 SSH 접속                          │    │
│  │  2. 이전 컨테이너 중지                             │    │
│  │  3. 새 이미지 Pull                                 │    │
│  │  4. 새 컨테이너 실행                               │    │
│  └────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                        Docker Hub                            │
│                  (이미지 레지스트리)                         │
│                                                              │
│  your-username/your-app:latest                              │
│  your-username/your-app:v1.0.0                              │
│  your-username/your-app:commit-sha                          │
└─────────────────────────────────────────────────────────────┘
                              │
                              │ docker pull
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                       AWS EC2 Instance                       │
│                     (프로덕션 서버)                          │
│                                                              │
│  ┌────────────────────────────────────────────────┐        │
│  │  Docker Engine                                 │        │
│  │                                                │        │
│  │  ┌──────────────────────────────────────┐    │        │
│  │  │  Container: your-app:latest          │    │        │
│  │  │  Port: 3000:3000                     │    │        │
│  │  │  Status: Running                     │    │        │
│  │  └──────────────────────────────────────┘    │        │
│  └────────────────────────────────────────────────┘        │
└─────────────────────────────────────────────────────────────┘
                              │
                              │ HTTP Request
                              ▼
                          👤 사용자
```

### 컴포넌트 간 상호작용

```
1. 코드 푸시
   개발자 → GitHub

2. 워크플로우 트리거
   GitHub → GitHub Actions Runner

3. 이미지 빌드 & 푸시
   GitHub Actions → Docker Hub

4. 배포
   GitHub Actions → EC2 (SSH)
   EC2 → Docker Hub (Pull)
   EC2 → Docker Container (Run)

5. 서비스 제공
   사용자 → EC2 (HTTP)
```

---

## 사전 준비사항

### 1. GitHub 저장소 설정

#### 필수 파일

**Dockerfile**
```dockerfile
# Node.js 예시
FROM node:18-alpine

WORKDIR /app

# 의존성 복사 및 설치
COPY package*.json ./
RUN npm ci --only=production

# 소스 코드 복사
COPY . .

# 포트 노출
EXPOSE 3000

# 애플리케이션 실행
CMD ["node", "server.js"]
```

**.dockerignore**
```
node_modules
npm-debug.log
.git
.gitignore
README.md
.env
.DS_Store
```

**GitHub Actions 워크플로우 파일**
```
.github/workflows/deploy.yml
```

### 2. Docker Hub 계정 설정

#### 2.1 Docker Hub 가입
1. https://hub.docker.com 접속
2. 계정 생성
3. 이메일 인증

#### 2.2 Access Token 생성

```bash
Docker Hub → Account Settings → Security → New Access Token
```

**권한 설정:**
- ✅ Read
- ✅ Write
- ✅ Delete (선택사항)

**⚠️ 중요:** 생성된 토큰은 한 번만 표시되므로 안전하게 저장!

#### 2.3 Repository 생성

```bash
Docker Hub → Repositories → Create Repository
```

**설정:**
- Repository Name: `your-app`
- Visibility: Public (무료) 또는 Private
- Description: 애플리케이션 설명

### 3. AWS EC2 인스턴스 설정

#### 3.1 EC2 인스턴스 생성

**Step 1: AMI 선택**
```
추천: Amazon Linux 2023 (Free Tier Eligible)
또는: Ubuntu Server 22.04 LTS
```

**Step 2: Instance Type**
```
Free Tier: t2.micro (1 vCPU, 1GB RAM)
권장 (운영): t3.small 이상
```

**Step 3: Key Pair 생성**
```
Name: my-ec2-key
Type: RSA
Format: .pem (Linux/Mac) 또는 .ppk (Windows)
```

**⚠️ 중요:** Private key 파일을 안전하게 저장!

**Step 4: Security Group 설정**

| Type | Protocol | Port Range | Source |
|------|----------|------------|--------|
| SSH | TCP | 22 | My IP (개발 시) |
| HTTP | TCP | 80 | 0.0.0.0/0 |
| Custom TCP | TCP | 3000 | 0.0.0.0/0 |
| HTTPS | TCP | 443 | 0.0.0.0/0 |

#### 3.2 EC2 인스턴스에 Docker 설치

**Amazon Linux 2023:**
```bash
# EC2 인스턴스 SSH 접속
ssh -i "my-ec2-key.pem" ec2-user@your-ec2-public-ip

# Docker 설치
sudo yum install -y docker

# Docker 서비스 시작
sudo systemctl start docker
sudo systemctl enable docker

# 현재 사용자를 docker 그룹에 추가
sudo usermod -a -G docker ec2-user

# 재로그인 (권한 적용)
exit
ssh -i "my-ec2-key.pem" ec2-user@your-ec2-public-ip

# Docker 설치 확인
docker --version
docker ps
```

**Ubuntu:**
```bash
# EC2 인스턴스 SSH 접속
ssh -i "my-ec2-key.pem" ubuntu@your-ec2-public-ip

# 시스템 업데이트
sudo apt-get update
sudo apt-get upgrade -y

# Docker 설치
sudo apt-get install -y docker.io

# Docker 서비스 시작
sudo systemctl start docker
sudo systemctl enable docker

# 현재 사용자를 docker 그룹에 추가
sudo usermod -a -G docker ubuntu

# 재로그인
exit
ssh -i "my-ec2-key.pem" ubuntu@your-ec2-public-ip

# Docker 설치 확인
docker --version
```

#### 3.3 Elastic IP 할당 (권장)

```
EC2 Console → Elastic IPs → Allocate Elastic IP address
→ Associate Elastic IP address → 인스턴스 선택
```

**이점:**
- 고정 IP 주소
- 인스턴스 재시작 시에도 IP 유지

### 4. GitHub Secrets 설정

```
GitHub Repository → Settings → Secrets and variables → Actions
→ New repository secret
```

**필수 Secrets:**

| Name | Value | 설명 |
|------|-------|------|
| `DOCKER_USERNAME` | your-dockerhub-username | Docker Hub 사용자명 |
| `DOCKERHUB_TOKEN` | your-access-token | Docker Hub Access Token |
| `EC2_HOST` | your-ec2-public-ip | EC2 인스턴스 IP |
| `EC2_USER` | ec2-user (또는 ubuntu) | EC2 SSH 사용자명 |
| `EC2_SSH_KEY` | -----BEGIN RSA...---- | EC2 Private Key 전체 내용 |

**EC2_SSH_KEY 설정 방법:**
```bash
# .pem 파일 내용 복사
cat my-ec2-key.pem

# 출력된 전체 내용을 복사해서 GitHub Secret에 저장
# -----BEGIN RSA PRIVATE KEY-----로 시작
# -----END RSA PRIVATE KEY-----로 끝나는 전체 내용
```

---

## 단계별 구축 가이드

### Step 1: 프로젝트 Dockerize

#### 1.1 Dockerfile 작성

**Node.js/Express 예시:**
```dockerfile
FROM node:18-alpine

# 작업 디렉토리 설정
WORKDIR /app

# package.json과 package-lock.json 복사
COPY package*.json ./

# 의존성 설치 (프로덕션만)
RUN npm ci --only=production

# 소스 코드 복사
COPY . .

# 애플리케이션이 사용할 포트
EXPOSE 3000

# 헬스체크 (선택사항)
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD node healthcheck.js

# 애플리케이션 실행
CMD ["node", "server.js"]
```

**Python/Flask 예시:**
```dockerfile
FROM python:3.11-slim

WORKDIR /app

# 의존성 파일 복사
COPY requirements.txt .

# 의존성 설치
RUN pip install --no-cache-dir -r requirements.txt

# 소스 코드 복사
COPY . .

EXPOSE 5000

CMD ["python", "app.py"]
```

**Java/Spring Boot 예시:**
```dockerfile
# 빌드 스테이지
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean package -DskipTests

# 실행 스테이지
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
CMD ["java", "-jar", "app.jar"]
```

#### 1.2 로컬에서 테스트

```bash
# 이미지 빌드
docker build -t your-app:latest .

# 컨테이너 실행
docker run -p 3000:3000 your-app:latest

# 브라우저에서 확인
# http://localhost:3000
```

### Step 2: GitHub Actions 워크플로우 생성

#### 2.1 워크플로우 파일 생성

```bash
mkdir -p .github/workflows
touch .github/workflows/deploy.yml
```

#### 2.2 기본 워크플로우 작성

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

env:
  DOCKER_IMAGE: ${{ secrets.DOCKER_USERNAME }}/your-app
  CONTAINER_NAME: your-app-container

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run tests
        run: npm test
      
      - name: Run linter
        run: npm run lint

  build-and-push:
    needs: build-and-test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
      
      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}
      
      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.DOCKER_IMAGE }}
          tags: |
            type=ref,event=branch
            type=sha,prefix={{branch}}-
            type=raw,value=latest,enable={{is_default_branch}}
      
      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=registry,ref=${{ env.DOCKER_IMAGE }}:buildcache
          cache-to: type=registry,ref=${{ env.DOCKER_IMAGE }}:buildcache,mode=max

  deploy:
    needs: build-and-push
    runs-on: ubuntu-latest
    
    steps:
      - name: Deploy to EC2
        uses: appleboy/ssh-action@v1.0.0
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USER }}
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            # 기존 컨테이너 중지 및 제거
            docker stop ${{ env.CONTAINER_NAME }} || true
            docker rm ${{ env.CONTAINER_NAME }} || true
            
            # 새 이미지 Pull
            docker pull ${{ env.DOCKER_IMAGE }}:latest
            
            # 새 컨테이너 실행
            docker run -d \
              --name ${{ env.CONTAINER_NAME }} \
              --restart unless-stopped \
              -p 80:3000 \
              ${{ env.DOCKER_IMAGE }}:latest
            
            # 오래된 이미지 정리
            docker image prune -af
```

### Step 3: 워크플로우 푸시 및 확인

```bash
# 변경사항 추가
git add .github/workflows/deploy.yml

# 커밋
git commit -m "Add CI/CD pipeline"

# 푸시
git push origin main
```

**GitHub Actions 확인:**
```
GitHub Repository → Actions 탭
→ 워크플로우 실행 상태 확인
```

### Step 4: 배포 확인

```bash
# EC2 인스턴스에서 컨테이너 상태 확인
ssh -i "my-ec2-key.pem" ec2-user@your-ec2-public-ip

# 실행 중인 컨테이너 확인
docker ps

# 컨테이너 로그 확인
docker logs your-app-container

# 브라우저에서 접속
# http://your-ec2-public-ip
```

---

## GitHub Actions 워크플로우

### 워크플로우 구성 요소

#### 1. Trigger (트리거)

```yaml
on:
  push:
    branches: [ main, develop ]
    paths-ignore:
      - 'README.md'
      - 'docs/**'
  pull_request:
    branches: [ main ]
  schedule:
    - cron: '0 0 * * 0'  # 매주 일요일 자정
  workflow_dispatch:  # 수동 실행 가능
```

#### 2. Jobs (작업)

**Job 1: Build & Test**
```yaml
jobs:
  build-and-test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [16, 18, 20]  # 여러 버전 테스트
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js ${{ matrix.node-version }}
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
      
      - name: Cache dependencies
        uses: actions/cache@v3
        with:
          path: ~/.npm
          key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
          restore-keys: |
            ${{ runner.os }}-node-
      
      - run: npm ci
      - run: npm test
      - run: npm run build
      
      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          files: ./coverage/lcov.info
```

**Job 2: Docker Build & Push**
```yaml
  docker:
    needs: build-and-test
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up QEMU
        uses: docker/setup-qemu-action@v3
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
      
      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}
      
      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          platforms: linux/amd64,linux/arm64
          push: true
          tags: |
            ${{ secrets.DOCKER_USERNAME }}/your-app:latest
            ${{ secrets.DOCKER_USERNAME }}/your-app:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

**Job 3: Deploy to EC2**
```yaml
  deploy:
    needs: docker
    runs-on: ubuntu-latest
    environment: production
    
    steps:
      - name: Deploy to EC2
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USER }}
          key: ${{ secrets.EC2_SSH_KEY }}
          port: 22
          script: |
            # 환경 변수 로드
            export CONTAINER_NAME=your-app
            export IMAGE_NAME=${{ secrets.DOCKER_USERNAME }}/your-app:latest
            
            # 기존 컨테이너 정리
            if [ "$(docker ps -aq -f name=$CONTAINER_NAME)" ]; then
                echo "Stopping existing container..."
                docker stop $CONTAINER_NAME
                docker rm $CONTAINER_NAME
            fi
            
            # 이미지 Pull
            echo "Pulling new image..."
            docker pull $IMAGE_NAME
            
            # 새 컨테이너 실행
            echo "Starting new container..."
            docker run -d \
              --name $CONTAINER_NAME \
              --restart unless-stopped \
              -p 80:3000 \
              -e NODE_ENV=production \
              $IMAGE_NAME
            
            # 헬스체크
            echo "Waiting for container to be healthy..."
            sleep 5
            
            if docker ps | grep -q $CONTAINER_NAME; then
                echo "✅ Deployment successful!"
            else
                echo "❌ Deployment failed!"
                docker logs $CONTAINER_NAME
                exit 1
            fi
            
            # 정리
            echo "Cleaning up old images..."
            docker image prune -af
```

### 고급 패턴

#### 1. 환경별 배포

```yaml
deploy:
  strategy:
    matrix:
      environment: [staging, production]
  environment:
    name: ${{ matrix.environment }}
    url: https://${{ matrix.environment }}.example.com
  
  steps:
    - name: Deploy to ${{ matrix.environment }}
      run: |
        echo "Deploying to ${{ matrix.environment }}"
```

#### 2. 승인 단계 추가

```yaml
deploy-production:
  needs: deploy-staging
  environment:
    name: production
    url: https://example.com
  
  steps:
    # 자동으로 승인 요청 생성됨
    - name: Deploy to Production
      run: ./deploy.sh
```

#### 3. Slack 알림

```yaml
notify:
  needs: [build-and-test, docker, deploy]
  runs-on: ubuntu-latest
  if: always()
  
  steps:
    - name: Slack Notification
      uses: 8398a7/action-slack@v3
      with:
        status: ${{ job.status }}
        text: 'Deployment ${{ job.status }}'
        webhook_url: ${{ secrets.SLACK_WEBHOOK }}
      if: always()
```

---

## 트러블슈팅

### 문제 1: Docker Hub 푸시 실패

**증상:**
```
Error response from daemon: denied: requested access to the resource is denied
```

**원인:**
- Docker Hub 로그인 실패
- 잘못된 credentials
- Access Token 권한 부족

**해결책:**
```yaml
# 1. Secrets 확인
GitHub Repository → Settings → Secrets
→ DOCKER_USERNAME, DOCKERHUB_TOKEN 확인

# 2. Access Token 재생성
Docker Hub → Account Settings → Security
→ New Access Token (Read & Write 권한)

# 3. 워크플로우에서 로그인 확인
- name: Login to Docker Hub
  uses: docker/login-action@v3
  with:
    username: ${{ secrets.DOCKER_USERNAME }}
    password: ${{ secrets.DOCKERHUB_TOKEN }}
```

### 문제 2: EC2 SSH 연결 실패

**증상:**
```
ssh: connect to host x.x.x.x port 22: Connection timed out
```

**원인:**
- Security Group에서 SSH(22) 포트 미개방
- 잘못된 IP 주소
- EC2 인스턴스 중지 상태

**해결책:**
```bash
# 1. Security Group 확인
EC2 Console → Security Groups → Inbound Rules
→ SSH (22) 포트가 열려 있는지 확인

# 2. EC2 인스턴스 상태 확인
EC2 Console → Instances → 상태: running 확인

# 3. 로컬에서 SSH 테스트
ssh -i "my-ec2-key.pem" ec2-user@your-ec2-ip
```

### 문제 3: 컨테이너 실행 실패

**증상:**
```
docker: Error response from daemon: driver failed programming external connectivity
```

**원인:**
- 포트가 이미 사용 중
- 기존 컨테이너가 완전히 종료되지 않음

**해결책:**
```bash
# 1. 실행 중인 컨테이너 확인
docker ps -a

# 2. 모든 컨테이너 강제 중지 및 제거
docker stop $(docker ps -aq)
docker rm $(docker ps -aq)

# 3. 포트 사용 확인
sudo netstat -tulpn | grep :80
sudo netstat -tulpn | grep :3000

# 4. 프로세스 종료 (필요시)
sudo kill -9 <PID>
```

### 문제 4: 이미지 빌드 시간 초과

**증상:**
```
The job running on runner has exceeded the maximum execution time of 360 minutes
```

**원인:**
- 의존성 캐싱 미사용
- 비효율적인 Dockerfile

**해결책:**
```yaml
# 1. BuildKit 캐싱 활용
- name: Build and push
  uses: docker/build-push-action@v5
  with:
    cache-from: type=gha
    cache-to: type=gha,mode=max

# 2. 레이어 캐싱 최적화
# Dockerfile에서 자주 변경되는 부분을 뒤로
```

```dockerfile
# ❌ 나쁜 예
COPY . .
RUN npm install

# ✅ 좋은 예
COPY package*.json ./
RUN npm ci
COPY . .
```

### 문제 5: 환경 변수 미전달

**증상:**
```
Application running but cannot connect to database
```

**해결책:**
```yaml
# GitHub Secrets에 환경 변수 추가
# Settings → Secrets → New secret

# 배포 스크립트 수정
script: |
  docker run -d \
    --name your-app \
    -p 80:3000 \
    -e NODE_ENV=production \
    -e DB_HOST=${{ secrets.DB_HOST }} \
    -e DB_PASSWORD=${{ secrets.DB_PASSWORD }} \
    your-image:latest
```

---

## 보안 고려사항

### 1. Secrets 관리

**✅ DO (해야 할 것):**
```yaml
# GitHub Secrets 사용
username: ${{ secrets.DOCKER_USERNAME }}
password: ${{ secrets.DOCKERHUB_TOKEN }}

# 환경 변수로 전달
-e API_KEY=${{ secrets.API_KEY }}
```

**❌ DON'T (하지 말아야 할 것):**
```yaml
# 하드코딩 (절대 금지!)
username: myusername
password: mypassword123

# 코드에 직접 포함
API_KEY=abc123def456
```

### 2. Docker 이미지 보안

**최소 권한 원칙:**
```dockerfile
# ✅ 비-root 사용자로 실행
FROM node:18-alpine

RUN addgroup -g 1001 -S nodejs
RUN adduser -S nodejs -u 1001

USER nodejs

WORKDIR /app
COPY --chown=nodejs:nodejs . .
CMD ["node", "server.js"]
```

**취약점 스캔:**
```yaml
- name: Run Trivy vulnerability scanner
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: ${{ secrets.DOCKER_USERNAME }}/your-app:latest
    format: 'sarif'
    output: 'trivy-results.sarif'

- name: Upload Trivy results to GitHub Security
  uses: github/codeql-action/upload-sarif@v2
  with:
    sarif_file: 'trivy-results.sarif'
```

### 3. EC2 보안

**Security Group 최소화:**
```
필수 포트만 개방:
- SSH (22): My IP only (개발자 IP만)
- HTTP (80): 0.0.0.0/0
- HTTPS (443): 0.0.0.0/0
- App Port (3000): 0.0.0.0/0 (또는 Load Balancer만)
```

**SSH 키 관리:**
```bash
# Private Key 권한 설정
chmod 400 my-ec2-key.pem

# SSH 설정 파일에 추가
~/.ssh/config
---
Host my-ec2
    HostName your-ec2-ip
    User ec2-user
    IdentityFile ~/.ssh/my-ec2-key.pem
```

### 4. 네트워크 보안

**HTTPS 설정 (권장):**
```bash
# Let's Encrypt SSL 인증서 설치
sudo yum install -y certbot

# Nginx 설치 및 설정
sudo yum install -y nginx

# SSL 인증서 발급
sudo certbot --nginx -d your-domain.com
```

**Nginx 리버스 프록시:**
```nginx
server {
    listen 80;
    server_name your-domain.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    server_name your-domain.com;

    ssl_certificate /etc/letsencrypt/live/your-domain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/your-domain.com/privkey.pem;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

---

## 최적화 팁

### 1. 빌드 시간 단축

#### Docker 레이어 캐싱
```dockerfile
# ✅ 효율적인 레이어 구성
FROM node:18-alpine

WORKDIR /app

# 1. 의존성 파일만 먼저 복사 (캐시 활용)
COPY package*.json ./
RUN npm ci

# 2. 소스 코드는 나중에 복사
COPY . .

# 3. 빌드 (캐시 활용 가능)
RUN npm run build
```

#### GitHub Actions 캐싱
```yaml
- name: Cache Docker layers
  uses: actions/cache@v3
  with:
    path: /tmp/.buildx-cache
    key: ${{ runner.os }}-buildx-${{ github.sha }}
    restore-keys: |
      ${{ runner.os }}-buildx-

- name: Cache npm dependencies
  uses: actions/cache@v3
  with:
    path: ~/.npm
    key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
```

### 2. 이미지 크기 최적화

#### Multi-stage Build
```dockerfile
# Stage 1: 빌드
FROM node:18 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: 프로덕션
FROM node:18-alpine
WORKDIR /app

# 필요한 파일만 복사
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY package*.json ./

USER node
CMD ["node", "dist/server.js"]
```

**결과:**
```
Before: 1.2GB
After: 150MB
```

#### .dockerignore 활용
```
# .dockerignore
node_modules
npm-debug.log
.git
.env
*.md
tests
coverage
.github
```

### 3. 배포 속도 향상

#### 무중단 배포 (Blue-Green)
```bash
# 스크립트: zero-downtime-deploy.sh
#!/bin/bash

OLD_CONTAINER="your-app"
NEW_CONTAINER="your-app-new"
IMAGE="your-username/your-app:latest"

# 새 컨테이너 시작 (다른 포트)
docker run -d \
  --name $NEW_CONTAINER \
  -p 3001:3000 \
  $IMAGE

# 헬스체크 대기
sleep 10

# 헬스체크 성공 시
if curl -f http://localhost:3001/health; then
  echo "✅ New container is healthy"
  
  # Nginx 설정 변경 (포트 전환)
  # 3000 → 3001
  
  # 기존 컨테이너 정리
  docker stop $OLD_CONTAINER
  docker rm $OLD_CONTAINER
  
  # 새 컨테이너 이름 변경
  docker rename $NEW_CONTAINER $OLD_CONTAINER
else
  echo "❌ New container failed health check"
  docker stop $NEW_CONTAINER
  docker rm $NEW_CONTAINER
  exit 1
fi
```

### 4. 모니터링 및 로깅

#### 컨테이너 로깅
```yaml
deploy:
  steps:
    - name: Configure logging
      run: |
        docker run -d \
          --name your-app \
          --log-driver=json-file \
          --log-opt max-size=10m \
          --log-opt max-file=3 \
          your-image:latest
```

#### CloudWatch 연동 (AWS)
```bash
# CloudWatch Logs 에이전트 설치
sudo yum install -y amazon-cloudwatch-agent

# 설정 파일
cat > /opt/aws/amazon-cloudwatch-agent/etc/config.json <<EOF
{
  "logs": {
    "logs_collected": {
      "files": {
        "collect_list": [
          {
            "file_path": "/var/lib/docker/containers/**/*-json.log",
            "log_group_name": "/aws/ec2/docker-logs",
            "log_stream_name": "{instance_id}"
          }
        ]
      }
    }
  }
}
EOF

# 에이전트 시작
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a fetch-config \
  -m ec2 \
  -s \
  -c file:/opt/aws/amazon-cloudwatch-agent/etc/config.json
```

### 5. 비용 최적화

#### Docker Hub Rate Limit 회피
```yaml
# Docker Hub 대신 GitHub Container Registry 사용
- name: Login to GitHub Container Registry
  uses: docker/login-action@v3
  with:
    registry: ghcr.io
    username: ${{ github.actor }}
    password: ${{ secrets.GITHUB_TOKEN }}

- name: Build and push
  uses: docker/build-push-action@v5
  with:
    push: true
    tags: ghcr.io/${{ github.repository }}:latest
```

#### EC2 비용 절감
```
1. Reserved Instances (1년/3년 약정)
2. Spot Instances (개발/테스트 환경)
3. Auto Scaling (트래픽 기반)
4. 적절한 인스턴스 타입 선택
```

---

## 참고 자료

### 공식 문서

**GitHub Actions:**
- [공식 문서](https://docs.github.com/actions)
- [Marketplace](https://github.com/marketplace?type=actions)
- [Workflow 문법](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)

**Docker:**
- [공식 문서](https://docs.docker.com)
- [Dockerfile 레퍼런스](https://docs.docker.com/engine/reference/builder/)
- [Best Practices](https://docs.docker.com/develop/dev-best-practices/)

**Docker Hub:**
- [공식 사이트](https://hub.docker.com)
- [Repositories](https://docs.docker.com/docker-hub/repos/)
- [Automated Builds](https://docs.docker.com/docker-hub/builds/)

**AWS EC2:**
- [공식 문서](https://docs.aws.amazon.com/ec2)
- [시작 가이드](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html)
- [Best Practices](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-best-practices.html)

### 유용한 GitHub Actions

```yaml
# 코드 체크아웃
- uses: actions/checkout@v4

# Node.js 설정
- uses: actions/setup-node@v4

# Python 설정
- uses: actions/setup-python@v4

# Docker 빌드
- uses: docker/build-push-action@v5

# SSH 실행
- uses: appleboy/ssh-action@master

# Slack 알림
- uses: 8398a7/action-slack@v3

# 보안 스캔
- uses: aquasecurity/trivy-action@master
```

### 학습 자료

**블로그:**
- [GitHub Blog - CI/CD](https://github.blog/tag/ci-cd/)
- [Docker Blog](https://www.docker.com/blog/)
- [AWS Blog - DevOps](https://aws.amazon.com/blogs/devops/)

**유튜브:**
- [GitHub Actions Tutorial](https://www.youtube.com/c/GitHub)
- [Docker Tutorial](https://www.youtube.com/c/DockerIo)

---

## 유용한 명령어 모음

**Docker:**
```bash
# 이미지 빌드
docker build -t your-app:latest .

# 컨테이너 실행
docker run -d -p 80:3000 --name your-app your-app:latest

# 로그 확인
docker logs -f your-app

# 컨테이너 접속
docker exec -it your-app sh

# 정리
docker system prune -a
```

**GitHub CLI:**
```bash
# 워크플로우 실행 확인
gh run list

# 워크플로우 로그 확인
gh run view

# Secrets 추가
gh secret set DOCKER_USERNAME
```

**AWS CLI:**
```bash
# EC2 인스턴스 목록
aws ec2 describe-instances

# Security Group 규칙 추가
aws ec2 authorize-security-group-ingress \
  --group-id sg-xxxxx \
  --protocol tcp \
  --port 80 \
  --cidr 0.0.0.0/0
```

---
