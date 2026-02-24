## 이미지 위 텍스트 가독성 개선

### 문제 상황

장소 리스트 화면에서 각 장소의 사진 위에 제목과 주소 텍스트를 표시해야 했습니다. 사진이 메인이면서도 정보를 명확하게 전달해야 하는 상황이었습니다.

**요구사항:**
- 장소 사진을 크게 보여주기
- 사진 위에 장소 제목 + 주소 표시
- 다양한 사진에서 텍스트 가독성 보장
- 리스트 성능 유지

## 시도한 방법들

### 방법 1: 사진 위에 텍스트 직접 오버레이

가장 먼저 시도한 방법은 단순하게 사진 위에 텍스트를 바로 띄우는 것이었습니다.

```kotlin
Box {
    Image(
        painter = painterResource(id = placeImage),
        contentDescription = null,
        modifier = Modifier.fillMaxWidth()
    )
    
    Column(
        modifier = Modifier
            .align(Alignment.BottomStart)
            .padding(16.dp)
    ) {
        Text(
            text = placeName,
            color = Color.White
        )
        Text(
            text = placeAddress,
            color = Color.White
        )
    }
}
```

**문제점:**
- ❌ 밝은 배경 이미지에서 흰색 텍스트가 보이지 않음
- ❌ 복잡한 이미지에서 텍스트 가독성 저하
- ❌ 일관되지 않은 UX

### 방법 2: 이미지 색상에 따라 텍스트 색 동적 변경

이미지의 주요 색상을 분석해서 텍스트를 흰색 또는 검은색으로 자동 변경하는 방법을 시도했습니다.

```kotlin
fun determineTextColor(bitmap: Bitmap): Color {
    // 이미지 하단의 평균 밝기 계산
    val bottomPixels = // 하단 영역 픽셀 추출
    val brightness = // 밝기 계산 로직
    
    return if (brightness > 128) Color.Black else Color.White
}
```

**문제점:**
- ❌ 각 이미지마다 텍스트 색이 달라져 디자인 일관성 부족
- ❌ 이미지 분석으로 인한 추가 연산 (리스트 성능 우려)
- ❌ 그라데이션이나 복잡한 배경에서는 여전히 가독성 문제
- ❌ 스크롤 성능에 영향 가능성

### 방법 3: 텍스트 영역에만 반투명 오버레이

텍스트가 있는 부분에만 반투명 배경을 추가했습니다.

```kotlin
Box {
    Image(...)
    
    Column(
        modifier = Modifier
            .align(Alignment.BottomStart)
            .background(Color.Black.copy(alpha = 0.5f))
            .padding(16.dp)
    ) {
        Text(text = placeName, color = Color.White)
        Text(text = placeAddress, color = Color.White)
    }
}
```

**문제점:**
- ❌ 이미지와 텍스트 영역이 부자연스럽게 끊김
- ❌ 직사각형 오버레이가 딱딱하고 어색함
- ⚠️ 가독성은 개선되었으나 UI적으로 좋은 평가를 받지 못함

### 방법 4: 이미지와 텍스트 완전 분리

이미지 아래에 별도의 텍스트 섹션을 만들었습니다.

```kotlin
Column {
    Image(
        painter = painterResource(id = placeImage),
        contentDescription = null,
        modifier = Modifier.fillMaxWidth()
    )
    
    Column(
        modifier = Modifier
            .background(Color.White)
            .padding(16.dp)
    ) {
        Text(text = placeName, color = Color.Black)
        Text(text = placeAddress, color = Color.Gray)
    }
}
```

**장단점:**
- ✅ 가독성 100% 보장
- ✅ 구현이 단순함
- ❌ 각 아이템의 높이가 증가
- ❌ 한 화면에 표시할 수 있는 아이템 수 감소
- ❌ 이미지와 정보의 시각적 연결성 약화

## 다른 앱 분석을 통한 인사이트

이 시점에서 인스타그램, 유튜브 뮤직 등 다양한 앱들을 분석해보았습니다.

**발견한 공통 패턴:**
- 대부분의 앱이 **그라데이션 오버레이**를 사용
- 단순한 단색 오버레이가 아닌 **점진적 그라데이션**
- 이미지 전체가 아닌 **텍스트 영역만 어둡게**
- 자연스러운 전환으로 이미지와 텍스트가 조화롭게 공존

## 최종 해결 방법: 계층적 그라데이션 오버레이

### 핵심 아이디어

1. 이미지 위에 투명→반투명의 그라데이션 레이어 추가
2. 그라데이션이 텍스트 영역에만 집중되도록 배치
3. 이미지의 상단은 그대로 보이고 하단만 자연스럽게 어두워짐

### 구현 코드

```kotlin
        Box(
            modifier = Modifier
                .align(Alignment.BottomStart)
                .fillMaxWidth()
                .height(OVERLAY_HEIGHT)
                .background(
                    brush = Brush.verticalGradient(
                        colorStops = arrayOf(
                            TOP_RATIO to MemoripTheme.colors.background.copy(alpha = TOP_ALPHA),
                            MIDDLE_RATIO to MemoripTheme.colors.background.copy(alpha = MIDDLE_ALPHA),
                            BOTTOM_RATIO to MemoripTheme.colors.background.copy(alpha = BOTTOM_ALPHA)
                        )
                    )
                )
        )
```


## 핵심 포인트

### 1. Brush.verticalGradient

- `colors`: 그라데이션 색상 배열 (2개 이상)
- 색상 순서대로 위에서 아래로 그라데이션 생성
- `Color.Transparent`를 사용하면 자연스러운 페이드 효과

### 2. 투명도 조절

```kotlin
Color.Black.copy(alpha = 0.7f)  // 0.0 (완전 투명) ~ 1.0 (불투명)
```

- 너무 낮으면: 가독성 부족
- 너무 높으면: 이미지가 너무 어두워짐
- **권장값: 0.6 ~ 0.8**

---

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


![Adobe Express - KakaoTalk_20260202_194641086](https://github.com/user-attachments/assets/983cc5e5-5b4f-4c5d-a47a-7a8aafe0608e)


