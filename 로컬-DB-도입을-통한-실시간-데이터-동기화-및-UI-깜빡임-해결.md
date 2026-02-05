# 📌 Room + RemoteMediator 도입을 통한 실시간 데이터 동기화 및 UI 깜빡임 해결

## 1. 개요

- 기존의 네트워크 전용 `PagingSource` 기반 페이징 구조에서 **Room DB를 활용한 Offline-first 아키텍처**로 전환하며 발생한 기술적 이슈와 해결 과정을 정리한 트러블슈팅 문서입니다.
- 서버 페이징과 로컬 캐시 간의 데이터 일관성을 유지하고, 사용자 액션(CRUD)에 즉각 반응하는 UI를 구현하기 위해 Paging3의 `RemoteMediator` 구조를 채택했습니다.

## 2. Room 도입 배경: 사용자 액션의 즉각적인 반영

- Room 도입의 핵심은 단순한 오프라인 가용성 확보를 넘어, 추가·수정·삭제 시 서버 응답을 기다리지 않는 경험을 제공하는데 있습니다.
    - **Single Source of Truth (SSOT):** 모든 데이터 흐름을 로컬 DB로 단일화하고, UI는 오직 DB의 변경 사항만을 관찰합니다.
    - **즉각적인 UI 반응:** 네트워크 응답 전 DB를 먼저 업데이트함으로써, 지연 상황에서도 끊김 없는 사용자 경험을 확보합니다.

## 3. 문제 현상: 초기 로딩 시 UI 깜빡임

- Room + RemoteMediator 결합 이후, 초기 진입 또는 새로고침 시 레이아웃이 튀는 현상이 발생했습니다.
    
    > **로딩 스피너(Loading) → 빈 화면(Empty) → 실제 데이터(List)**
    > 
    - 위 전환이 매우 짧은 시간 동안 발생하며 사용자에게 시각적 노이즈(깜빡임)로 인식되었습니다.

## 4. 원인 분석: 로딩 상태 판정의 한계

### 4.1 기존 로직의 맹점 (깜빡임 유발 코드)

- 가장 일반적인 `LoadState` 처리 방식에서 문제가 발생했습니다.

```kotlin
// ❌ 깜빡임을 유발하는 위험한 로직
val refreshState = pagingItems.loadState.refresh

if (pagingItems.itemCount > 0) {
	 { ... }
}

when (refreshState) {
    is LoadState.Loading -> {
        LoadingIndicatorScreen(modifier = Modifier.fillMaxSize())
    }

    is LoadState.Error -> {
        ErrorScreen(
            onRetry = { pagingItems.retry() },
            modifier = Modifier.fillMaxSize(),
            message = refreshState.error.localizedMessage
        )
    }

    is LoadState.NotLoading -> {
        // ⚠️ 문제의 구간:
        // RemoteMediator가 데이터를 DB에 넣는 순간 refreshState는 NotLoading이 되지만,
        // UI 계층의 itemCount는 아직 0인 '찰나의 비동기 지연' 발생 -> 가짜 Empty 노출
        emptyContent()
    }
}
```

### 4.2 근본 원인: 상태와 데이터의 비동기 불일치

- Paging3의 데이터 파이프라인은 **Server → RemoteMediator → Room → PagingSource → UI**라는 다단계 구조를 가집니다.
    1. **상태의 선행:** `RemoteMediator`가 서버 데이터를 Room에 저장 완료하는 즉시, 로컬 `PagingSource`는 데이터 변경을 감지하고 `NotLoading` 상태로 전환됩니다.
    2. **데이터의 후행:** 하지만 DB에서 데이터를 실제로 읽어와 `itemCount`를 갱신하고 UI를 다시 그리기(Recomposition)까지 미세한 CPU 스케줄링 지연이 존재합니다.
    3. **결과:** 시스템은 아주 짧은 순간 **"로딩은 끝났는데(NotLoading), 데이터는 없는(itemCount == 0)"** 모순된 상태에 빠지며 가짜 Empty 화면을 렌더링하게 됩니다.

## 5. 해결 방법: 로딩 상태 판정의 정교화

- 해결의 핵심은 **"전체 데이터 파이프라인 중 하나라도 진행 중이면 로딩으로 간주"** 하고, **"서버로부터 데이터가 없다는 확답(endOfPaginationReached)을 받은 경우에만 Empty를 노출"** 하는 것 입니다.

### 5.1 수정된 상태 판정 코드

```kotlin
// 1. 통합 로딩 판정 (Server/Local 중 하나라도 로딩 중이면 true)
val isRefreshing = loadState.mediator?.refresh is LoadState.Loading || 
                   loadState.refresh is LoadState.Loading

// 2. 에러 우선순위 결정 (네트워크 에러를 로컬 에러보다 우선시)
val errorState = (loadState.mediator?.refresh as? LoadState.Error) 
                 ?: (loadState.refresh as? LoadState.Error)

// 3. UI 렌더링 조건 (우선순위 기반 정교화)
// [우선순위 1] 데이터가 존재하면 상태와 무관하게 리스트 우선 노출
if (pagingItems.itemCount > 0) {
	 { ... }
}

when {
		// [우선순위 2] 데이터 파이프라인 중 하나라도 로딩 중인 경우
    isRefreshing -> {
        LoadingIndicatorScreen(modifier = Modifier.fillMaxSize())
    }
		// [우선순위 3] 에러 발생 시 에러 화면 노출
    errorState != null -> {
        ErrorScreen(
            onRetry = { pagingItems.retry() },
            modifier = Modifier.fillMaxSize(),
            message = errorState.error.localizedMessage
        )
    }
		// [우선순위 4] 서버에서 "더 이상 데이터 없음"을 확정했고, 데이터가 실제로 0개일 때만 Empty
    loadState.append.endOfPaginationReached && pagingItems.itemCount == 0 -> {
        emptyContent()
    }
}
```

### 5.2 변경 사항 상세 분석

- **통합 로딩 판정 (`isRefreshing`):** `mediator` 상태를 함께 체크하여 서버 통신은 끝났지만 UI 반영이 안 된 '전이 구간'에서도 로딩 화면을 유지합니다.
- **Empty 조건 엄격화:** 단순히 아이템이 0개인 것뿐만 아니라, `endOfPaginationReached`를 통해 서버가 "더 가져올 데이터가 없다"고 확답한 경우에만 빈 화면을 보여줌으로써 가짜 Empty를 원천 차단합니다.

## 6. 최종 결과

- **시각적 안정성:** 초기 로딩 및 새로고침 시 레이아웃 튐(깜빡임) 현상을 해결했습니다.
- **UX 향상:** Offline-first 설계에 따라 캐시된 데이터를 즉시 보여주면서도, 배경에서 일어나는 동기화 과정이 사용자 흐름을 방해하지 않도록 개선했습니다.