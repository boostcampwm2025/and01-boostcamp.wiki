## 탑바와 장소 필터 섹션

### 장소 필터 기능 UX에 대한 고민
- 장소 리스트 화면에 장소를 필터링 할 수 있는 검색 창, 태그 칩, 지역 칩 컴포넌트들이 필요했습니다.
- 필터링 UI가 화면에서 적지 않은 공간을 차지하기에 필요에 따라 나타나고 사라지는 처리가 있어야 한다고 판단했습니다.
- 안드로이드에서 제공하는 TopAppBar의 scrollBehavior 속성을 이용해 구현을 하려고 했습니다.
- 하지만 필터와 관련된 컴포넌트들을 모두 탑바에 넣는 것은 material 디자인 지침상 권장되지 않았습니다.

<img width="427" alt="image" src="https://github.com/user-attachments/assets/0839c97d-d488-4cbf-97a3-9710734a93e0" />

- 따라서 검색창만 탑바에 두고 스크롤 상태에 반응하는 필터 섹션을 만들기로 결정했습니다.
 
### 1. Height 조절 방식 (실패)

처음에는 컴포넌트의 `height`를 직접 조절하여 애니메이션을 구현하려고 시도했으나 실패했습니다. 이 방식은 다음과 같은 문제가 있었습니다:

- Compose에서 height를 애니메이션하는 것이 복잡함
- 레이아웃 재계산으로 인한 성능 이슈
- 자연스러운 애니메이션 구현의 어려움


### 2. AnimatedVisibility + NestedScrollConnection

최종적으로 `AnimatedVisibility`와 `NestedScrollConnection`을 조합하여 문제를 해결했습니다.

#### 핵심 아이디어

1. **AnimatedVisibility**: 컴포넌트의 가시성을 부드럽게 애니메이션
2. **NestedScrollConnection**: 스크롤 이벤트를 감지하고 처리
3. **스크롤 델타**: 스크롤 방향과 거리를 기반으로 가시성 제어

### 구현 코드

```kotlin
var isFilterVisible by remember { mutableStateOf(value = true) }

val clearFocusOnScroll = remember {
    object : NestedScrollConnection {
        override fun onPreScroll(
            available: Offset,
            source: NestedScrollSource
        ): Offset {
            focusManager.clearFocus()

            val delta = available.y
            if (delta < -ScrollThreshold) {
                // 아래로 스크롤: 숨기기
                isFilterVisible = false
            } else if (delta > ScrollThreshold) {
                // 위로 스크롤: 보이기
                isFilterVisible = true
            }

            return Offset.Zero
        }
    }
}

// 사용 예시
Column(
    modifier = Modifier
        .nestedScroll(clearFocusOnScroll)
) {
    AnimatedVisibility(visible = isFilterVisible) {
        // 숨기고 싶은 컴포넌트
        FilterComponent()
    }
    
    // 스크롤 가능한 콘텐츠
    LazyColumn {
        // ...
    }
}
```

### ScrollThreshold 정의

```kotlin
private const val ScrollThreshold = 10f // 스크롤 민감도 조절
```

## 핵심 포인트

### 1. NestedScrollConnection

- `onPreScroll`: 스크롤이 실제로 처리되기 전에 호출
- `available.y`: 스크롤 오프셋의 Y축 변화량
  - 음수: 아래로 스크롤
  - 양수: 위로 스크롤
- `return Offset.Zero`: 스크롤 이벤트를 소비하지 않고 전달

### 2. AnimatedVisibility

- `visible` 상태에 따라 자동으로 enter/exit 애니메이션 적용
- 기본 애니메이션이 자연스러워 별도 설정 불필요
- 완전히 사라지면 컴포지션에서 제거되어 성능에 유리

### 3. ScrollThreshold

- 너무 작으면: 작은 스크롤에도 민감하게 반응
- 너무 크면: 많이 스크롤해야 반응
- 앱의 UX에 맞게 조절 필요

## 추가 개선 사항

### 커스텀 애니메이션

필요하다면 `AnimatedVisibility`의 애니메이션을 커스터마이징할 수 있습니다:

```kotlin
AnimatedVisibility(
    visible = isFilterVisible,
    enter = slideInVertically() + fadeIn(),
    exit = slideOutVertically() + fadeOut()
) {
    FilterComponent()
}
```

### 스크롤 방향만 고려

더 간단하게 스크롤 방향만 고려할 수도 있습니다:

```kotlin
override fun onPreScroll(
    available: Offset,
    source: NestedScrollSource
): Offset {
    focusManager.clearFocus()
    
    // 스크롤 방향만 체크 (threshold 없이)
    isFilterVisible = available.y > 0
    
    return Offset.Zero
}
```



## 사진과 사진 정보 텍스트
