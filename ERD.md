https://www.erdcloud.com/d/kcrsmdrdbGZbNY9cZ

## v2.0 (2025.01.26)
<img width="100%" height="1302" alt="image" src="https://github.com/user-attachments/assets/8d67dd6c-97f8-41e9-a514-3c2ff4db33c0" />

### 변경 사항
- Firebase 인증 추가
- 그룹-사용자 관계 테이블 제거
- 카테고리→태그로 변경
- 주소 구조 세분화
- group_places 테이블 추가.
  - - `start_at`, `end_at` 필드를 포함하여 그룹에서 장소를 사용하는 기간을 추적하는 필드를 group_places 테이블로 분리.


## v1.0 (2025.12.14)

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/ed9aff9c-4add-41b2-959e-67d7ccaea45e" />

### 논의
- 사용자마다 카테고리를 다르게 보여줄 것인지.
  - YES. 사용자 마다 새로운 카테고리를 만들어서 사용할 수 있고, 그렇게 하게 되면 category 테이블에 user 관계 연결 필수.
- 장소와 카테고리의 관계 테이블이 필요할지
  - 최대 3개까지의 카테고리를 한다고 할 때, place_category 테이블을 따로 분리하는게 낫다고 봄.

    > 이유 :
    > 1. 카테고리별로 장소 검색이 가능하거나, 필터링 할 일 있을 수 있음.
    > 2. 나중에 카테고리 3개 이상으로 하거나 제약 조건 변경될 수 있을 경우.
    > 3. 카테고리 삭제 했을 때, 장소에 남아있는 찌꺼기 있을 수 있음
- 오프라인 상태일 때, 사용자가 새로운 데이터를 저장하는 경우를 지원하기 위한 필드를 따로 둬서 지원하는 게 좋을지. 그걸 프로토타입부터 신경써야 할지.
  - 기획의 주된 기능이 "장소를 기록하는 앱"으로 바뀌면서 오프라인 지원은 후순위(많이 후순위)가 됨.
  - 따라서 추후 고려할 상황이 되었을 때 추가로 client_id, synced_at 같은 필드 도입을 고려해볼 예정.

### TODO
아직 없음.