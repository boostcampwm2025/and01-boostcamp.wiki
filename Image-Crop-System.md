# 🎨 Image Crop System 기술 명세서

Jetpack Compose를 활용하여 구현된 **이미지 크롭(Crop) 시스템**의 아키텍처, 핵심 알고리즘, 그리고 주요 트러블슈팅 사례를 기록합니다.

---

## 1. 시스템 개요 및 아키텍처

### **Canvas 좌표 변환을 이용한 편집 엔진**

본 시스템은 비트맵 데이터를 직접 조작하는 대신 **Canvas 트랜스폼(Transform)**을 활용한 실시간 편집 기능이 특징입니다.

- **작동 원리**: 편집 과정에서는 화면 좌표계만 가볍게 움직여 리소스를 절약하고, 최종 저장 시점에만 **역연산 로직**을 적용해 비트맵의 정확한 위치를 추출합니다.
- **주요 장점**: 고해상도 이미지에서도 실시간 조작이 가능하며, 메모리 점유율을 낮췄습니다.

### 1.1. 컴포넌트 구조

시스템의 유지보수성과 확장성을 위해 UI, 상태 관리, 유틸리티 로직을 엄격히 분리했습니다.

- **`ImageCropScreen` (UI Layer)**:
    - 전체 레이아웃 구성을 담당합니다.
    - `Column`과 `Box`를 활용해 상단 이미지 편집 영역과 하단 이미지 썸네일 리스트(`ImageCropBottomBar`)를 유연하게 배치합니다.
- **`CropImageState` (State Layer)**:
    - 이미지 편집의 핵심 상태인 `scale`, `offset`, `cropRect`를 `MutableState`로 관리합니다.
    - `remember`를 통해 리컴포지션 발생 시에도 편집 상태를 유지합니다.
    - **상태 보존(Persistence)**: 여러 장의 이미지를 동시에 편집할 수 있도록 각 이미지별 트랜스폼 데이터를 `Map<Uri, CropTransformData>` 형태로 관리하여 이미지 전환 시에도 이전 작업 상태를 완벽히 복원합니다.
- **`BitmapCropUtil` (Utility Layer)**:
    - 복잡한 수학적 계산(좌표 변환, 가시 영역 역연산)을 담당하는 **Stateless 유틸리티**입니다.
    - 비트맵 샘플링 디코딩, EXIF 회전 처리, 파일 저장(I/O) 등 무거운 작업들을 전담하여 UI 스레드의 부하를 방지합니다.

---

## 2. 주요 기능 및 핵심 로직

### 2.1. 좌표계 변환 및 역연산 로직

이미지는 화면 중앙(`viewSize/2`)을 기준으로 렌더링되지만, 실제 크롭 결과물은 비트맵의 픽셀 단위를 정확히 추출해야 합니다. 이를 위해 화면 좌표를 비트맵 좌표로 치환하는 **역연산 로직**이 핵심입니다.

- **변환 원리**: 사용자가 화면에서 보는 크롭 영역(`cropRect`)에서 현재 적용된 스케일(`scale`)과 오프셋(`offset`)을 역으로 계산하여, 비트맵 상의 실제 픽셀 시작점을 도출합니다.
- **변환 공식**:
    
    ```kotlin
    // BitmapCropUtil.kt - 실제 크롭 시 비트맵 좌표 산출 로직
    val imageCenterX = viewSize.width / 2 + offset.x
    val imageCenterY = viewSize.height / 2 + offset.y
    
    // 화면 좌표(cropRect)를 비트맵의 픽셀 좌표(startX)로 매핑
    val startX = bitmap.width / 2 + (cropRect.left - imageCenterX) / scale
    val startY = bitmap.height / 2 + (cropRect.top - imageCenterY) / scale
    
    // 실제 잘라낼 비트맵 규격 계산
    val realCropWidth = (cropRect.width / scale).roundToInt()
    val realCropHeight = (cropRect.height / scale).roundToInt()
    ```
    

### 2.2. 제스처 시스템 및 인터랙션 (detectEditorGestures)

단순한 이동을 넘어, 터치 포인트의 개수와 위치에 따라 이미지 조작과 크롭 핸들 조작을 정교하게 분리하여 처리합니다.

- **제스처 분기 처리:** `awaitPointerEvent`를 통해 터치 포인트(`changes.size`)를 감지하고, 단일 터치는 드래그/리사이즈로, 멀티 터치는 줌 인/아웃으로 분기합니다.
    
    ```jsx
    // BitmapCropUtil.kt - 터치 포인트 수에 따른 제스처 처리
    val event = awaitPointerEvent()
    val calculatedPan = event.calculatePan()
    val calculatedZoom = event.calculateZoom()
    
    if (event.changes.size == 1) {
        onDrag(calculatedPan)        // 단일 터치: 이미지 이동 또는 크롭 박스 리사이즈
    } else {
        onZoom(calculatedPan, calculatedZoom) // 멀티 터치: 이미지 줌/팬 제어
    }
    ```
    
- **핸들 판별 및 활성화:** 사용자가 누른 지점이 8개 핸들의 `touchTarget` 범위 내에 있는지 계산하여 조작 대상을 결정합니다.
    - **핸들 정확도**: 정확도를 위해 모서리를 먼저 체크한 후 변 영역을 체크합니다.
    - **동적 클리핑**: 핸들 조작 시 `ClipOp.Difference`를 사용하여 크롭 영역 내부만 투명하게 유지하고 외부는 어두운 마스킹 처리를 실시간으로 수행합니다.
    
    ```kotlin
    // CropImageState.kt - 터치 지점에 따른 핸들 판별 로직
    private fun getHandleAt(offset: Offset, touchTarget: Float): DragHandle {
        // 1. 모서리(Corner) 우선 체크: 거리가 touchTarget 이내인 경우
        if ((offset - cropRect.topLeft).getDistance() <= touchTarget) return DragHandle.TopLeft
        if ((offset - cropRect.topRight).getDistance() <= touchTarget) return DragHandle.TopRight
    
        // 2. 변(Edge) 체크: 좌표가 일정 범위(touchTarget) 내에 걸쳐있는 경우
        if (abs(offset.x - cropRect.left) <= touchTarget && offset.y in cropRect.top..cropRect.bottom) return DragHandle.Left
    
        return DragHandle.None
    }
    ```
    

---

## 3. 트러블슈팅

### 3.1. 고해상도 이미지의 메모리 관리 (OOM 방지)

- **문제 상황:** 20MP(2,000만 화소) 이상의 고해상도 이미지를 `decodeStream`으로 직접 로드 시 메모리 부족으로 인한 `OutOfMemoryError`가 발생했습니다.
- **해결 전략:** **2단계 샘플링 디코딩**을 통해 메모리 할당을 최소화했습니다.
    - **1단계 크기 확인:** `inJustDecodeBounds = true`를 설정하여 픽셀을 로드하지 않고 이미지의 실제 규격만 빠르게 파악합니다.
    - **2단계 최적 사이즈로 로드:** 화면 해상도(`viewSize`) 대비 이미지 크기를 계산(`calculateSize`)하고, `inSampleSize`를 2의 거듭제곱 단위로 설정하여 효율적인 다운샘플링 로딩을 수행합니다.

```kotlin
// BitmapCropUtil.kt - 단계적 디코딩 로직
val options = BitmapFactory.Options().apply { inJustDecodeBounds = true }

// 1. 헤더 정보만 읽기
context.contentResolver.openInputStream(uri).use { stream ->
    BitmapFactory.decodeStream(stream, null, options)
}

// 2. 가용 메모리에 맞춘 최적 사이즈로 로드
return context.contentResolver.openInputStream(uri)?.use { stream ->
    options.inSampleSize = calculateSize(options, viewSize)
    options.inJustDecodeBounds = false
    BitmapFactory.decodeStream(stream, null, options)
}
```

---

### 3.2. EXIF 기반 자동 회전 보정

- **문제 상황:** 제조사마다 사진 방향 기록 방식이 달라, 갤러리 밖에서는 이미지가 90도 단위로 회전되어 출력되는 현상이 발생했습니다.
- **해결 전략:** **물리적 비트맵 회전 적용**을 통해 모든 기기에서 동일한 방향의 이미지를 보장합니다.
    - `ExifInterface`를 사용해 메타데이터에서 회전 각도(90, 180, 270도)를 추출합니다.
    - `android.graphics.Matrix`의 `postRotate`를 사용하여 비트맵을 물리적으로 회전시킨 후 새로운 비트맵 객체를 생성합니다. 이 과정에서 메모리 누수를 막기 위해 사용이 끝난 원본 비트맵은 즉시 `recycle()` 합니다.

```kotlin
// BitmapCropUtil.kt - 회전 보정 및 메모리 해제
val matrix = Matrix().apply { postRotate(rotation) }
val rotatedBitmap = Bitmap.createBitmap(bitmap, 0, 0, bitmap.width, bitmap.height, matrix, true)

// 메모리 효율을 위해 원본 비트맵 해제
if (bitmap != rotatedBitmap) bitmap.recycle()
```

---

### 3.3. 이미지 이동 및 경계 제한

- **문제 상황:** 이미지 드래그 또는 확대/축소 시, 비트맵이 크롭 박스보다 작아지거나 한쪽으로 치우쳐 빈 배경(여백)이 노출되는 문제가 발생했습니다.
- **해결 전략:** **동적 오프셋 계산 로직**을 통해 이미지가 크롭 박스를 항상 완전히 덮도록 물리적인 가동 범위를 제한했습니다.
    - **최대 가동 범위 계산:** 비트맵 크기에서 크롭 영역을 뺀 나머지 값을 기준으로 이동 가능한 `maxOffset`을 계산합니다.
    - **이동 제한 로직:** `coerceIn` 함수를 활용하여 사용자가 이미지를 아무리 밀어도 계산된 범위 밖으로 나가지 못하도록 잠금 장치를 구현했습니다.

```kotlin
// BitmapCropUtil.kt - 이동 제한 핵심 로직
fun calculateOffset(bitmap: Bitmap, scale: Float, currentOffset: Offset, pan: Offset, cropRect: Rect): Offset {
    // 이미지가 크롭 영역을 덮기 위해 유지해야 할 최대 오프셋 계산
    val maxOffsetX = max(0f, (bitmap.width * scale - cropRect.width) / 2f)
    val maxOffsetY = max(0f, (bitmap.height * scale - cropRect.height) / 2f)

    val newOffset = currentOffset + pan
    return Offset(
        x = newOffset.x.coerceIn(-maxOffsetX, maxOffsetX),
        y = newOffset.y.coerceIn(-maxOffsetY, maxOffsetY)
    )
}
```

---

### 3.4. 크롭 영역의 비율 및 최소 크기 제한

- **문제 상황:** 크롭 핸들 조작 시 영역이 너무 작아져 화질이 손상되거나, 가로/세로 비율이 극단적으로 벌어져 결과물이 비정상적인 형태가 되는 문제가 발생했습니다.
- **해결 전략:** **실시간 가동 범위 검증 로직**을 도입하여 핸들 조작 시 영역의 형태를 강제 보정합니다.
    - **최소 해상도 보장:** `MIN_SIZE` 상수를 설정하여 일정 픽셀 이하로 영역이 축소되는 것을 방지합니다.
    - **최대 비율 유지:** 가로/세로 중 한쪽 변이 `MAX_RATIO`(예: 4배)를 초과하면 반대쪽 좌표를 함께 확장시켜 과도한 형태 왜곡을 막습니다.

```kotlin
// CropImageState.kt - 비율 및 크기 유효 범위 계산
private fun getValidRange(size: Float): ClosedFloatingPointRange<Float> {
    // 최소 크기와 최대 비율을 동시에 고려한 가동 범위 도출
    val minSize = max(MIN_SIZE, size / MAX_RATIO)
    val maxSize = size * MAX_RATIO
    return minSize..maxSize
}
```