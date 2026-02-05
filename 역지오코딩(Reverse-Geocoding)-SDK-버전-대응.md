# 📍 역지오코딩(Reverse Geocoding) SDK 버전 대응

## 1. 개요

- 본 프로젝트의 **'장소 추가'** 기능은 사용자가 지도 화면을 클릭(`OnMapClick`)하는 것만으로 장소를 지정할 수 있게 설계되었습니다.
- 지도 클릭 시 전달받는 **위경도(Latitude, Longitude)** 를 실제 주소 텍스트로 변환하기 위해 Android의 `Geocoder`를 활용하며, 이 과정에서 발생할 수 있는 성능 저하와 SDK 버전별 호환성 문제를 해결했습니다.

## 2. 주요 트러블슈팅 및 해결 전략

### 2.1. UI 프리징 및 ANR 방지 (스레드 분리)

- **문제**: API 32 이하의 `getFromLocation`은 동기(Synchronous) 방식으로 동작합니다. 네트워크 상태가 불안정할 경우 주소를 가져오는 동안 메인 스레드가 차단되어 화면이 멈추거나 ANR(Application Not Responding)이 발생할 위험이 있었습니다.
- **해결**: `withContext(Dispatchers.IO)`를 강제하여 지오코딩 작업이 UI 스레드와 완전히 독립된 스레드에서 수행되도록 했습니다.

## 3. SDK 버전별 통합 구현 (API 33 대응)

- Android 13부터 도입된 비동기 API와 레거시 방식을 `suspendCancellableCoroutine`으로 래핑하여 단일 `suspend` 함수로 통합했습니다.

```kotlin
private suspend fun getAddressFromLatLng(
    context: Context,
    latitude: Double,
    longitude: Double
): LocationUiModel = withContext(Dispatchers.IO) {
    val geocoder = Geocoder(context, Locale.KOREA)
    return@withContext suspendCancellableCoroutine { continuation ->
        try {
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
                geocoder.getFromLocation(latitude, longitude, 1) { addresses ->
                    val firstAddress = addresses.firstOrNull() ?: error("Address not found")
                    continuation.resume(firstAddress.toLocationUiModel())
                }
            } else {
                @Suppress("DEPRECATION")
                val addresses = geocoder.getFromLocation(latitude, longitude, 1)
                val firstAddress = addresses?.firstOrNull() ?: error("Address not found")
                continuation.resume(firstAddress.toLocationUiModel())
            }
        } catch (_: Exception) {
            continuation.resume(
                LocationUiModel(
                    latitude = latitude,
                    longitude = longitude
                )
            )
        }
    }
}

private fun Address.toLocationUiModel(): LocationUiModel {
    return LocationUiModel(
        id = UUID.randomUUID().toString(),
        address = getAddressLine(0),
        latitude = latitude,
        longitude = longitude
    )
}
```

## 4. 결론

- **하위 호환성 확보**: 최신 API(33 이상)의 비동기 처리 정책을 준수하면서도, 구형 디바이스 환경에서도 안정적으로 동작할 수 있도록 구현하였습니다.
- **사용자 경험 향상**: 지도 클릭만으로 주소를 설정할 수 있도록 기능을 개선하여, 사용자가 장소 추가 과정을 보다 원활하게 수행할 수 있도록 하였습니다.