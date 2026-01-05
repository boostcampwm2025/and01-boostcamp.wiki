# 실행 방법 (로컬)

`docker compose up -d`
> 백그라운드에서 실행

docker compose down
> 실행 중인 컨테이너들을 정지시킨 후 삭제
데이터는 삭제 안됨!!

`docker compose down -v`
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

우리 서비스 구축한 내용 작성 중.