## 개요

한 화면에서 수십, 수백 개의 데이터를 의미 있게 보여줄 수 있을까? 이 질문에서 시작된 지도 클러스터링 기능 구현의 배경과 고민을 정리합니다.

## 문제점

### 1. 마커 중첩 문제

지도 위에 많은 수의 마커를 표시할 때 발생하는 주요 문제점들:

- **개별 정보 식별 어려움**: 데이터 50개 기준으로도 마커들이 빽빽하게 중첩되어 개별 마커를 구분하기 어렵습니다.
- **마커 객체 렌더링 시간 증가**: 마커 수가 증가할수록 렌더링 시간이 선형적으로 증가합니다.

### 2. 성능 이슈

안드로이드 프로파일러를 통해 확인한 성능 문제:

- **메모리 압박**: 이미지 개수가 10개에서 100개로 늘어날수록 NativeMemory(파란 영역)가 Allocated(실선) 영역에 근접하여 메모리 압박이 발생합니다.
- **GC 호출 빈도 증가**: 메모리 압박이 심해지면 GC 호출 가능성이 높아지고, 버벅임이 발생할 수 있습니다.
- **OOM 위험**: buffer가 소진되어 실선에 닿으면, GC를 남발해 렉을 유발하고, 한계점을 넘으면 OOM 발생으로 앱이 강제 종료될 수 있습니다.

<br/> 

## 클러스터링 방법 고민

지도 클러스터링을 구현하기 위해 검토한 세 가지 접근 방식:

### 1. TedNaverMapClustering (오픈 소스)

- **링크**: https://github.com/ParkSangGwon/TedNaverMapClustering
- **알고리즘**: Distance-based 알고리즘 기반
- **특징**: 네이버 지도용 오픈 소스 클러스터링 라이브러리

### 2. Naver Map Compose Clustering (공식 NaverMap 라이브러리 기반)

- **링크**: https://github.com/fornewid/naver-map-compose/pull/150
- **알고리즘**: Hierarchical agglomerative clustering 기반
- **상태**: 아직 PR 단계 (개발 중)

### 3. Google Maps 기반 Custom Clustering

- **링크**: https://developers.google.com/maps/documentation/android-sdk/utility/marker-clustering
- **알고리즘**: Distance-based 알고리즘 기반 (Quad Tree)

<br/> 

## 알고리즘 비교

### Distance-based 클러스터링 (비계층적)

**참조**: https://developers.google.com/maps/documentation/android-sdk/utility/marker-clustering

**특징**:
- **비계층적(Non-hierarchical)**: 마커들 사이에 상하 관계를 두지 않고, 평면적으로 거리만 계산하여 그룹을 형성합니다.

**장점**:
- 화면 이동이나 데이터 추가 시 QuadTree를 이용해 현재 보이는 영역만 즉석에서 계산하므로 메모리 점유율이 낮습니다.

**단점**:
- 줌 레벨이 바뀔 때마다 전체 구성을 새로 계산해야 합니다.

### Hierarchical 클러스터링

**참조**: https://en.wikipedia.org/wiki/Hierarchical_clustering

**특징**:
- 클러스터의 최대 줌 레벨부터 인접 데이터를 클러스터링하여 최소 줌 레벨까지 bottom-up 방식으로 트리를 구성하면서 클러스터링합니다.
- 자식이 있는 노드는 'Cluster', 단말 노드는 'Leaf'입니다.

**장점**:
- 모든 마커 트리를 미리 계산해두기 때문에, 줌인/줌아웃 시 별도 재계산이 필요 없고, 시각 효과가 자연스럽습니다.
- UI 상에서 합쳐질 때 잘 합쳐지는 장점이 있습니다.

**단점**:
- 초기 로딩 시, 모든 마커 관계를 분석해 메모리에 쌓아야 하므로, 데이터가 많을수록 메모리 사용량이 급증할 수 있습니다.

## 우리의 선택: Distance-based 직접 구현

### 선택 이유

우리 서비스는 **하나의 그룹 단위로만 보여줄 예정**이기 때문에, 마커 개수가 **100개를 넘지 않을 것**으로 예상됩니다. 

이러한 제한된 데이터 규모에서는:
- Distance-based 클러스터링의 메모리 효율성 측면에서 이점이 있다고 생각했습니다.
- 직접 구현을 통해 서비스에 최적화된 클러스터링 로직을 구현해보고 싶다고 생각하였습니다.

### 구현 계획

1. **Distance-based 알고리즘 기반 클러스터링 직접 구현**
   - QuadTree를 활용한 효율적인 거리 계산
   - 현재 보이는 영역만 계산하여 메모리 효율성 확보

2. **향후 고려사항: Hierarchical 클러스터링의 장점 반영**
   - Hierarchical 클러스터링의 가장 큰 장점인 **UI 상에서 합쳐질 때 자연스러운 시각 효과**를 고려하여 개선할 예정입니다.
   - 데이터 규모가 작기 때문에, Hierarchical 방식의 메모리 부담도 감수 가능한 범위 내에서 하이브리드 접근 방식을 검토할 수 있다고 생각했습니다.
   - 이 부분은 현재 단계에서는 구체적인 구현 계획을 수립하지 않고, Distance-based 구현을 완료한 후 추가로 고민할 예정입니다.

## 참고 자료

- [Google Maps Marker Clustering](https://developers.google.com/maps/documentation/android-sdk/utility/marker-clustering)
- [TedNaverMapClustering](https://github.com/ParkSangGwon/TedNaverMapClustering)
- [Naver Map Compose Clustering PR](https://github.com/fornewid/naver-map-compose/pull/150)
- [Hierarchical Clustering (Wikipedia)](https://en.wikipedia.org/wiki/Hierarchical_clustering)
