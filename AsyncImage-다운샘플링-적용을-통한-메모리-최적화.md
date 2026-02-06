## 문제

- 빠른 스크롤 시, 메모리 사용량이 튀는 현상 발생
- Graphics  부분이 특히 많이 사용됨.   

<img width="678" height="210" alt="image (7)" src="https://github.com/user-attachments/assets/c78ba7c3-81d5-458b-9ffe-69b57d1d45e6" />


## 문제 원인 확인

- PlaceListScreen에서 사용하고 있는 컴포넌트는 StaggeredGridLayout을 활용하고 있습니다.

#### 내부 아이템 (StaggeredGridItem)
```kotlin
MemoripImage(
    modifier = Modifier
        .fillMaxWidth()      // ← 동적 크기
        .aspectRatio(ratio)  // ← 런타임 계산
)
```

- 내부에 AsyncImage를 사용하는데 AsyncImage가 size 지정을 해주지 않아서 크기를 알 수가 없습니다.
- 그래서 원본크기 사진 그대로 로드가 되게 되었습니다.

<img width="80%" alt="image" src="https://github.com/user-attachments/assets/17a85475-01b4-424b-b842-00e9e857ec9c" />

## 해결

```kotlin

@Composable
fun MemoripImage(
    imageUrl: String,
    contentDescription: String?,
    modifier: Modifier = Modifier,
    contentScale: ContentScale = ContentScale.Crop,
    targetWidth: Dp? = null,
    targetHeight: Dp? = null
) {
    val context = LocalContext.current
    val density = LocalDensity.current

    val widthPx = targetWidth?.toPx(density)?.toInt()
    val heightPx = targetHeight?.toPx(density)?.toInt()

    AsyncImage(
        model = ImageRequest.Builder(context)
            .data(imageUrl)
            .apply {
                if (widthPx != null && heightPx != null) {
                    size(widthPx, heightPx)
                }
            }
            .precision(Precision.INEXACT)
            .crossfade(true)
            .bitmapConfig(Bitmap.Config.RGB_565)
            .build(),
            ...
    )
}
```

- 크기 최적화
  - size(widthPx, heightPx) 추가 : targetHeight, Width가 지정되면 해당 크기로 다운샘플링
- 메모리 최적화
  - bitmapConfig(RGB_888 -> RGB_565)로 변경

## 결과
- 전체 메모리는 약 20% 감소
- Graphics 메모리 약 50%감소
- bitmapConfig 변경으로 최소 2배 이상의 메모리 최적화
<img width="346" height="452" alt="image" src="https://github.com/user-attachments/assets/c2154452-8db1-4c60-8023-21a7e4fad136" />


<img width="80%" alt="image" src="https://github.com/user-attachments/assets/1723ae1b-7947-4da7-a9ad-3a3577e03895" />

