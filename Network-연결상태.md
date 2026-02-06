# 네트워크 연결 상태 실시간 감지

## 개요

Android ConnectivityManager를 사용해 실시간 네트워크 상태를 감지하고 상단 배너로 표시하는 기능



https://github.com/user-attachments/assets/b92b02f8-3873-4a0d-b0e4-54af93456b7d


---

## 연결 상태 (NetworkStatus)

```kotlin
sealed interface NetworkStatus {
    data object Available    // 정상 연결, 인터넷 사용 가능
    data object Unavailable  // 연결 못함 또는 인터넷 접근 불가
    data object Losing       // 연결이 약해지고 있음
    data object Lost         // 연결 끊김
}
```

---

## 구현 방식

### Android ConnectivityManager 사용

**`NetworkObserverImpl.kt`**

```kotlin
class NetworkObserverImpl(private val context: Context) : NetworkObserver {
    
    override fun observe(): Flow<NetworkStatus> = callbackFlow {
        val callback = object : ConnectivityManager.NetworkCallback() {
            override fun onAvailable(network: Network) {
                launch { send(NetworkStatus.Available) }
            }
            
            override fun onLosing(network: Network, maxMsToLive: Int) {
                trySend(NetworkStatus.Losing)
            }
            
            override fun onLost(network: Network) {
                trySend(NetworkStatus.Lost)
            }
            
            override fun onUnavailable() {
                trySend(NetworkStatus.Unavailable)
            }
            
            override fun onCapabilitiesChanged(
                network: Network,
                networkCapabilities: NetworkCapabilities
            ) {
                val hasInternet = networkCapabilities.hasCapability(
                    NetworkCapabilities.NET_CAPABILITY_VALIDATED
                )
                trySend(if (hasInternet) NetworkStatus.Available else NetworkStatus.Unavailable)
            }
        }
        
        connectivityManager.registerNetworkCallback(request, callback)
        
        awaitClose {
            connectivityManager.unregisterNetworkCallback(callback)
        }
    }.distinctUntilChanged()
}
```

**핵심:**
- `callbackFlow`로 NetworkCallback을 Flow로 변환
- `NET_CAPABILITY_VALIDATED`로 실제 인터넷 사용 가능 여부 확인
- `distinctUntilChanged()`로 중복 이벤트 제거

---

### callbackFlow로 Flow 변환

**`NetworkViewModel.kt`**

```kotlin
@HiltViewModel
class NetworkViewModel @Inject constructor(
    networkObserver: NetworkObserver
) : ViewModel() {
    
    val networkStatus: StateFlow<NetworkStatus> = networkObserver
        .observe()
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.WhileSubscribed(5000),
            initialValue = NetworkStatus.Available
        )
}
```

**핵심:**
- `WhileSubscribed(5000)`: 구독자 없으면 5초 후 중지
- `StateFlow`로 UI에서 쉽게 관찰 가능

---

### NetworkViewModel에서 네트워크 상태 관리

**`MemoripApp.kt`**

```kotlin
@Composable
fun MemoripApp(
    networkViewModel: NetworkViewModel = hiltViewModel()
) {
    val networkStatus by networkViewModel.networkStatus.collectAsStateWithLifecycle()
    
    Scaffold(...) {
        Box {
            MemoripNav(...)
            NetworkStatusBanner(
                status = networkStatus,
                modifier = Modifier.align(Alignment.TopCenter)
            )
        }
    }
}
```

---

## UI/UX 표시

### 상단 배너 표시

**`NetworkStatusBanner.kt`**

```kotlin
@Composable
fun NetworkStatusBanner(
    status: NetworkStatus,
    modifier: Modifier = Modifier
) {
    var isVisible by remember { mutableStateOf(false) }
    
    LaunchedEffect(status) {
        isVisible = when (status) {
            NetworkStatus.Unavailable, NetworkStatus.Losing, NetworkStatus.Lost -> true
            NetworkStatus.Available -> {
                if (isVisible) {
                    delay(2000L)  // 2초 표시 후 숨김
                }
                false
            }
        }
    }
    
    AnimatedVisibility(
        visible = isVisible,
        enter = expandVertically(),
        exit = shrinkVertically()
    ) {
        Box(
            modifier = modifier
                .fillMaxWidth()
                .height(40.dp)
                .background(backgroundColor)
        ) {
            Text(text = statusMessage)
        }
    }
}
```

**표시 규칙:**
- 연결 끊김/약함: 즉시 표시
- 연결됨: 2초간 표시 후 자동 숨김

**색상:**
- Available: 초록색
- Losing/Lost/Unavailable: 빨간색

**메시지:**
- Lost/Unavailable: "네트워크 연결이 끊어졌습니다"
- Losing: "네트워크 연결이 약합니다"  
- Available: "네트워크에 연결되었습니다"
