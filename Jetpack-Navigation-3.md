# Jetpack Navigation 3

## 📋 목차
- [개요](#개요)
- [버전 정보](#버전-정보)
- [Nav2와의 차이점](#nav2와의-차이점)
- [핵심 개념](#핵심-개념)
- [설치 및 설정](#설치-및-설정)
- [기본 구현](#기본-구현)
- [고급 기능](#고급-기능)
- [마이그레이션 가이드](#마이그레이션-가이드)
- [참고 자료](#참고-자료)

---

## 개요

**Jetpack Navigation 3**는 Jetpack Compose를 위해 처음부터 새롭게 설계된 네비게이션 라이브러리입니다. 기존 Navigation 2가 2018년 XML과 Fragment를 위해 만들어진 것과 달리, Nav3는 Compose의 선언적 프로그래밍 모델과 상태 관리를 핵심으로 구축되었습니다.

### 주요 특징
- ✅ **개발자가 백스택을 완전히 제어**
- ✅ **타입 안전한 네비게이션**
- ✅ **Compose 네이티브 설계**
- ✅ **적응형 레이아웃 지원**
- ✅ **모듈화 친화적**
- ✅ **테스트 용이성**

---

## 버전 정보

| 항목 | 내용 |
|------|------|
| **최초 발표** | Google I/O 2025 (2025년 5월) |
| **안정 버전** | 1.0.0 (2025년 11월) |
| **최소 SDK** | API 23 (Android 6.0) |
| **컴파일 SDK** | API 36 이상 |
| **의존성** | Jetpack Compose 전용 |

---

## Nav2와의 차이점

### 🔄 아키텍처 비교

| 측면 | Navigation 2 | Navigation 3 |
|------|-------------|-------------|
| **설계 기반** | XML/Fragment (2018) | Compose 네이티브 |
| **백스택 소유권** | 라이브러리가 내부 관리 | 개발자가 직접 소유 및 제어 |
| **상태 관리** | 라이브러리 내부 상태와 앱 상태 분리 | 단일 진실 공급원 (Single Source of Truth) |
| **타입 안전성** | 문자열 기반 라우트 (런타임 오류 가능) | 데이터 클래스 기반 (컴파일 타임 안전) |
| **백스택 타입** | `NavController` 내부 관리 | `SnapshotStateList<T>` (Compose State) |

### 🎯 주요 개선 사항

#### 1. **백스택 제어권**
```kotlin
// Navigation 2: NavController가 백스택 관리
navController.navigate("profile/$userId")
navController.popBackStack()

// Navigation 3: 개발자가 리스트로 직접 관리
val backStack = remember { mutableStateListOf<Any>(Home) }
backStack.add(Profile(userId = "123"))  // 네비게이션
backStack.removeLastOrNull()             // 뒤로가기
```

#### 2. **타입 안전성**
```kotlin
// Navigation 2: 문자열 기반 (런타임 오류 위험)
navController.navigate("profile/${userId}") 
composable("profile/{id}") { /* ... */ }  // 오타 시 런타임 크래시

// Navigation 3: 타입 안전 (컴파일 타임 검증)
@Serializable
data class Profile(val userId: String)

backStack.add(Profile(userId = "123"))  // 컴파일 타임 검증
```

#### 3. **상태 관리**
```kotlin
// Navigation 2: 복잡한 ViewModel 공유
val parentEntry = remember { 
    navController.getBackStackEntry("parent_route") 
}
val sharedViewModel = hiltViewModel<MyViewModel>(parentEntry)

// Navigation 3: 간단한 스코프 관리
// NavEntry 단위로 자동 스코핑
val viewModel = viewModel<MyViewModel>()
```

#### 4. **적응형 레이아웃**
```kotlin
// Navigation 2: 복잡한 우회 방법 필요

// Navigation 3: 네이티브 Scene API
ListDetailLayoutExample(
    paneExpansionState = rememberPaneExpansionState(),
    listPane = { /* 리스트 화면 */ },
    detailPane = { /* 상세 화면 */ }
)
```

### 📊 기능 비교표

| 기능 | Navigation 2 | Navigation 3 |
|------|-------------|-------------|
| **XML Navigation Graph** | ✅ 지원 | ❌ 미지원 (Compose 전용) |
| **Fragment 지원** | ✅ 지원 | ❌ 미지원 (Compose만) |
| **백스택 가시성** | ❌ 블랙박스 | ✅ 완전 공개 |
| **테스트 용이성** | ⚠️ UI 레이어 필요 | ✅ 순수 리스트 조작 |
| **적응형 레이아웃** | ⚠️ 추가 작업 필요 | ✅ Scenes API 내장 |
| **예측 가능한 뒤로가기** | ⚠️ 추가 설정 필요 | ✅ 기본 지원 |
| **모듈화** | ⚠️ 복잡함 | ✅ 설계부터 모듈화 고려 |
| **커스터마이징** | ⚠️ 제한적 | ✅ 모든 컴포넌트 교체 가능 |

### 🚀 왜 Nav3가 필요했나?

Navigation 2는 7년 전에 설계되었고, 지속적으로 개선되어 왔지만 앱 개발 방식이 근본적으로 변화했습니다. 선언적 UI를 사용한 반응형 프로그래밍이 이제 표준이 되었고, Nav3는 이러한 접근 방식을 수용합니다.

기존 Jetpack Navigation 라이브러리는 2018년 AndroidX와 Compose가 등장하기 전에 발표되었습니다. 본래 목적은 잘 수행했지만, 현대적인 Compose 패턴과 함께 작업할 때 여러 제한사항이 있었습니다.

---

## 핵심 개념

### 1. 백스택 (Back Stack)

백스택은 실제로 콘텐츠를 포함하지 않고, 키(keys)라고 하는 콘텐츠에 대한 참조를 포함합니다.

```kotlin
// 키 정의
data object Home
data class ProductDetail(val productId: String)

// 백스택 생성
val backStack = remember { 
    mutableStateListOf<Any>(Home)  // 시작 화면
}
```

**백스택 타입**: `SnapshotStateList<T>`
- `T`는 모든 타입 가능 (일반적으로 `Any` 또는 커스텀 인터페이스)
- Compose State로 백업되어 자동 관찰 가능
- 직렬화 가능한 키를 사용하면 프로세스 종료에도 상태 유지

### 2. NavEntry

NavEntry는 컴포저블 함수를 포함하는 클래스로, destination을 나타냅니다. 사용자가 앞으로 이동하거나 뒤로 돌아갈 수 있는 단일 콘텐츠 조각입니다.

```kotlin
NavEntry(
    key = ProductDetail(productId = "123"),
    metadata = mapOf("animation" to "fade")
) {
    ProductDetailScreen(productId = "123")
}
```

**메타데이터**:
- `String` 키와 `Any` 값의 맵
- NavDisplay가 콘텐츠 표시 방법을 결정하는 데 사용
- 예: 특정 화면의 애니메이션 오버라이드

### 3. Entry Provider

키를 NavEntry로 변환하는 함수입니다.

**방법 1: 직접 람다 작성**
```kotlin
entryProvider = { key ->
    when (key) {
        is Home -> NavEntry(key) { HomeScreen() }
        is ProductDetail -> NavEntry(key) { 
            ProductDetailScreen(key.productId) 
        }
        else -> NavEntry(Unit) { ErrorScreen() }
    }
}
```

**방법 2: entryProvider DSL**
```kotlin
entryProvider = entryProvider {
    entry<Home> { HomeScreen() }
    entry<ProductDetail> { key -> 
        ProductDetailScreen(key.productId) 
    }
}
```

### 4. NavDisplay

NavDisplay는 백스택을 관찰하고 그에 따라 UI를 업데이트합니다.

```kotlin
NavDisplay(
    backStack = backStack,
    onBack = { backStack.removeLastOrNull() },
    entryProvider = { /* ... */ }
)
```

**기본 동작**:
- 백스택의 최상위 NavEntry를 단일 페인 레이아웃으로 표시
- 백스택 변경 시 자동으로 UI 업데이트
- 기본 전환 애니메이션 제공

### 5. 데이터 흐름

```
사용자 상호작용
    ↓
백스택 변경 (add/remove)
    ↓
NavDisplay가 변경 감지
    ↓
Entry Provider에 키 요청
    ↓
NavEntry 반환
    ↓
UI 업데이트 및 애니메이션
```

---

## 설치 및 설정

### Gradle 설정

**libs.versions.toml**
```toml
[versions]
nav3Core = "1.0.0"
lifecycleViewmodelNav3 = "2.10.0"
kotlinSerialization = "2.1.21"
kotlinxSerializationCore = "1.8.1"
material3AdaptiveNav3 = "1.3.0-alpha04"

[libraries]
# 핵심 라이브러리 (필수)
androidx-navigation3-runtime = { 
    module = "androidx.navigation3:navigation3-runtime", 
    version.ref = "nav3Core" 
}
androidx-navigation3-ui = { 
    module = "androidx.navigation3:navigation3-ui", 
    version.ref = "nav3Core" 
}

# 선택적 애드온
androidx-lifecycle-viewmodel-navigation3 = { 
    module = "androidx.lifecycle:lifecycle-viewmodel-navigation3", 
    version.ref = "lifecycleViewmodelNav3" 
}
kotlinx-serialization-core = { 
    module = "org.jetbrains.kotlinx:kotlinx-serialization-core", 
    version.ref = "kotlinxSerializationCore" 
}
androidx-material3-adaptive-navigation3 = { 
    group = "androidx.compose.material3.adaptive", 
    name = "adaptive-navigation3", 
    version.ref = "material3AdaptiveNav3" 
}
```

**build.gradle.kts (Module)**
```kotlin
plugins {
    // Kotlin Serialization (타입 안전 라우트용)
    alias(libs.plugins.jetbrains.kotlin.serialization)
}

dependencies {
    // 핵심 라이브러리
    implementation(libs.androidx.navigation3.runtime)
    implementation(libs.androidx.navigation3.ui)
    
    // 선택적 라이브러리
    implementation(libs.androidx.lifecycle.viewmodel.navigation3)
    implementation(libs.androidx.material3.adaptive.navigation3)
    implementation(libs.kotlinx.serialization.core)
}
```

---

## 기본 구현

### 1. 라우트 정의

```kotlin
import kotlinx.serialization.Serializable

@Serializable
data object Home

@Serializable
data class ProductList(val category: String)

@Serializable
data class ProductDetail(
    val productId: String,
    val fromCategory: String? = null
)
```

**주의사항**:
- `@Serializable` 어노테이션 필수
- 인자가 없으면 `object` 또는 `data object` 사용
- 인자가 있으면 `data class` 사용
- 선택적 인자는 nullable + 기본값 설정

### 2. 백스택 생성

```kotlin
@Composable
fun MyApp() {
    val backStack = remember { 
        mutableStateListOf<Any>(Home)
    }
    
    NavDisplay(
        backStack = backStack,
        onBack = { 
            if (backStack.size > 1) {
                backStack.removeLastOrNull()
            }
        },
        entryProvider = entryProvider {
            entry<Home> {
                HomeScreen(
                    onNavigateToCategory = { category ->
                        backStack.add(ProductList(category))
                    }
                )
            }
            
            entry<ProductList> { key ->
                ProductListScreen(
                    category = key.category,
                    onProductClick = { productId ->
                        backStack.add(
                            ProductDetail(
                                productId = productId,
                                fromCategory = key.category
                            )
                        )
                    },
                    onBack = { backStack.removeLastOrNull() }
                )
            }
            
            entry<ProductDetail> { key ->
                ProductDetailScreen(
                    productId = key.productId,
                    onBack = { backStack.removeLastOrNull() }
                )
            }
        }
    )
}
```

### 3. 지속 가능한 백스택

```kotlin
@Serializable
sealed interface AppRoute : NavKey

@Serializable
data object Home : AppRoute

@Serializable
data class Profile(val userId: String) : AppRoute

@Composable
fun MyApp() {
    // 구성 변경 및 프로세스 종료에도 유지됨
    val backStack = rememberNavBackStack<AppRoute>(
        initialKey = Home
    )
    
    NavDisplay(
        backStack = backStack,
        onBack = { backStack.removeLastOrNull() },
        entryProvider = entryProvider {
            entry<Home> { /* ... */ }
            entry<Profile> { /* ... */ }
        }
    )
}
```

---

## 고급 기능

### 1. 커스텀 애니메이션

**전역 애니메이션 설정**
```kotlin
NavDisplay(
    backStack = backStack,
    transitionSpec = {
        fadeIn(tween(300)) togetherWith fadeOut(tween(300))
    },
    entryProvider = { /* ... */ }
)
```

**개별 화면 애니메이션 오버라이드**
```kotlin
entry<ProductDetail>(
    metadata = mapOf(
        NavDisplay.TransitionSpecKey to { 
            slideIntoContainer(
                towards = AnimatedContentTransitionScope.SlideDirection.Start
            ) togetherWith slideOutOfContainer(
                towards = AnimatedContentTransitionScope.SlideDirection.Start
            )
        }
    )
) { key ->
    ProductDetailScreen(key.productId)
}
```

**예측 가능한 뒤로가기 제스처**
```kotlin
NavDisplay(
    backStack = backStack,
    predictivePopTransitionSpec = {
        // 스와이프 제스처에 최적화된 애니메이션
        scaleIn(initialScale = 0.9f) togetherWith 
        fadeOut(tween(150))
    },
    entryProvider = { /* ... */ }
)
```

### 2. Scenes API - 적응형 레이아웃

**리스트-디테일 레이아웃**
```kotlin
@Composable
fun ListDetailExample() {
    val backStack = rememberNavBackStack<AppRoute>(ProductList)
    
    ListDetailLayout(
        listPane = {
            ProductListPane(
                onItemClick = { id ->
                    backStack.add(ProductDetail(id))
                }
            )
        },
        detailPane = {
            // 백스택의 최상위 항목이 ProductDetail일 때만 표시
            val topEntry = backStack.lastOrNull()
            if (topEntry is ProductDetail) {
                ProductDetailPane(topEntry.productId)
            }
        }
    )
}
```

**Material3 Adaptive Scenes 사용**
```kotlin
dependencies {
    implementation("androidx.compose.material3.adaptive:adaptive-navigation3:1.3.0-alpha04")
}
```

```kotlin
@Composable
fun AdaptiveListDetail() {
    val navigator = rememberListDetailPaneScaffoldNavigator()
    val backStack = rememberNavBackStack<AppRoute>(Home)
    
    ListDetailPaneScaffold(
        directive = navigator.scaffoldDirective,
        value = navigator.scaffoldValue,
        listPane = {
            AnimatedPane {
                ProductListScreen(
                    onProductClick = { id ->
                        backStack.add(ProductDetail(id))
                        navigator.navigateTo(ListDetailPaneScaffoldRole.Detail)
                    }
                )
            }
        },
        detailPane = {
            AnimatedPane {
                val detail = backStack.lastOrNull() as? ProductDetail
                if (detail != null) {
                    ProductDetailScreen(detail.productId)
                }
            }
        }
    )
}
```

### 3. ViewModel 스코핑

```kotlin
dependencies {
    implementation("androidx.lifecycle:lifecycle-viewmodel-navigation3:2.10.0")
}
```

```kotlin
@Composable
fun MyApp() {
    val backStack = rememberNavBackStack<AppRoute>(Home)
    
    NavDisplay(
        backStack = backStack,
        // ViewModel 스코핑 데코레이터 추가
        entryDecorators = listOf(
            rememberSaveableStateHolderNavEntryDecorator(),
            rememberViewModelStoreNavEntryDecorator()
        ),
        onBack = { backStack.removeLastOrNull() },
        entryProvider = entryProvider {
            entry<ProductDetail> { key ->
                // 이 ViewModel은 ProductDetail NavEntry에 스코핑됨
                val viewModel = viewModel<ProductDetailViewModel>()
                ProductDetailScreen(key.productId, viewModel)
            }
        }
    )
}
```

**동작 방식**:
- NavEntry가 백스택에 추가될 때 ViewModel 생성
- NavEntry가 백스택에 있는 동안 ViewModel 유지
- NavEntry가 백스택에서 제거될 때 ViewModel 정리

### 4. 모듈화된 네비게이션

**네비게이션 키 모듈 분리**
```kotlin
// :feature:product:api 모듈
@Serializable
data object ProductList : NavKey

@Serializable
data class ProductDetail(val id: String) : NavKey
```

**Feature 모듈에서 Entry Provider 정의**
```kotlin
// :feature:product:impl 모듈
fun productEntryProvider(): (Any) -> NavEntry? = { key ->
    when (key) {
        is ProductList -> NavEntry(key) { ProductListScreen() }
        is ProductDetail -> NavEntry(key) { ProductDetailScreen(key.id) }
        else -> null
    }
}
```

**앱 모듈에서 조합**
```kotlin
// :app 모듈
@Composable
fun MyApp() {
    val backStack = rememberNavBackStack<Any>(Home)
    
    NavDisplay(
        backStack = backStack,
        onBack = { backStack.removeLastOrNull() },
        entryProvider = { key ->
            // 각 feature 모듈의 entry provider 순회
            productEntryProvider()(key)
                ?: userEntryProvider()(key)
                ?: cartEntryProvider()(key)
                ?: NavEntry(Unit) { ErrorScreen() }
        }
    )
}
```

### 5. 네비게이션 이벤트 처리

**결과 반환 (State 방식)**
```kotlin
// CompositionLocal로 결과 공유
val LocalNavigationResult = compositionLocalOf<MutableState<String?>> { 
    mutableStateOf(null) 
}

@Composable
fun MyApp() {
    val navigationResult = remember { mutableStateOf<String?>(null) }
    
    CompositionLocalProvider(LocalNavigationResult provides navigationResult) {
        NavDisplay(
            backStack = backStack,
            entryProvider = entryProvider {
                entry<ProductList> {
                    val result = LocalNavigationResult.current.value
                    LaunchedEffect(result) {
                        if (result != null) {
                            // 결과 처리
                            LocalNavigationResult.current.value = null
                        }
                    }
                    ProductListScreen()
                }
                
                entry<AddProduct> {
                    AddProductScreen(
                        onProductAdded = { productId ->
                            LocalNavigationResult.current.value = productId
                            backStack.removeLastOrNull()
                        }
                    )
                }
            }
        )
    }
}
```

### 6. 딥링크 처리

```kotlin
@Composable
fun MyApp(
    deepLink: Uri? = null
) {
    val backStack = rememberNavBackStack<AppRoute>(Home)
    
    LaunchedEffect(deepLink) {
        deepLink?.let { uri ->
            when {
                uri.pathSegments.firstOrNull() == "product" -> {
                    val productId = uri.pathSegments.getOrNull(1)
                    if (productId != null) {
                        backStack.clear()
                        backStack.add(Home)
                        backStack.add(ProductDetail(productId))
                    }
                }
            }
        }
    }
    
    NavDisplay(
        backStack = backStack,
        entryProvider = { /* ... */ }
    )
}
```

---

## 마이그레이션 가이드

### 전제 조건

- ✅ `compileSdk 36` 이상
- ✅ Compose 전용 프로젝트 (Fragment/View는 미지원)
- ✅ 문자열 기반 라우트를 타입 안전 라우트로 마이그레이션 완료
- ✅ 테스트 커버리지 권장

### 지원되지 않는 기능

- ❌ Fragment/View 기반 destination
- ❌ XML Navigation Graph
- ❌ `singleTop` launchMode
- ❌ Navigation Graph의 중첩된 그래프

### 마이그레이션 단계

#### 1단계: 의존성 추가
```kotlin
// build.gradle.kts
dependencies {
    implementation("androidx.navigation3:navigation3-ui:1.0.0")
    implementation("androidx.navigation3:navigation3-runtime:1.0.0")
}
```

#### 2단계: 라우트를 NavKey로 변환
```kotlin
// Before (Nav2)
@Serializable
data class ProductDetail(val id: String)

// After (Nav3)
@Serializable
data class ProductDetail(val id: String) : NavKey
```

#### 3단계: NavController 대체
```kotlin
// Before (Nav2)
val navController = rememberNavController()

NavHost(
    navController = navController,
    startDestination = Home
) {
    composable<Home> { HomeScreen(navController) }
    composable<Profile> { ProfileScreen(navController) }
}

// After (Nav3)
val backStack = rememberNavBackStack<AppRoute>(Home)

NavDisplay(
    backStack = backStack,
    onBack = { backStack.removeLastOrNull() },
    entryProvider = entryProvider {
        entry<Home> { HomeScreen { backStack.add(Profile) } }
        entry<Profile> { ProfileScreen { backStack.removeLastOrNull() } }
    }
)
```

#### 4단계: 네비게이션 호출 변경
```kotlin
// Before (Nav2)
navController.navigate(ProductDetail(id = "123"))
navController.popBackStack()

// After (Nav3)
backStack.add(ProductDetail(id = "123"))
backStack.removeLastOrNull()
```

#### 5단계: ViewModel 스코핑 마이그레이션
```kotlin
// Before (Nav2)
val backStackEntry = remember(navController) {
    navController.getBackStackEntry<ProductDetail>()
}
val viewModel = hiltViewModel<ProductDetailViewModel>(backStackEntry)

// After (Nav3)
// NavDisplay에 decorator 추가
entryDecorators = listOf(
    rememberViewModelStoreNavEntryDecorator()
)

// NavEntry 내에서 직접 사용
entry<ProductDetail> {
    val viewModel = viewModel<ProductDetailViewModel>()
    ProductDetailScreen(viewModel)
}
```

### AI 에이전트를 활용한 마이그레이션

Google은 Gemini in Android Studio를 활용한 마이그레이션을 권장합니다:

1. [마이그레이션 가이드](https://developer.android.com/guide/navigation/navigation-3/migration-guide)를 마크다운으로 다운로드
2. 프로젝트에 저장
3. Gemini Agent Mode에서: `"Migrate this project to Navigation 3 using @migration-guide.md"`
4. 에이전트가 생성한 변경사항을 주의 깊게 리뷰

---

## 테스트

### 단위 테스트

Nav3는 UI 레이어 없이 순수 리스트 조작으로 테스트 가능합니다:

```kotlin
@Test
fun `navigate to product detail and back`() {
    // Given
    val backStack = mutableStateListOf<AppRoute>(Home)
    
    // When: 제품 상세로 이동
    backStack.add(ProductDetail("123"))
    
    // Then
    assertEquals(2, backStack.size)
    assertEquals(ProductDetail("123"), backStack.last())
    
    // When: 뒤로가기
    backStack.removeLastOrNull()
    
    // Then
    assertEquals(1, backStack.size)
    assertEquals(Home, backStack.last())
}
```

### UI 테스트

```kotlin
@Test
fun `clicking product navigates to detail screen`() {
    composeTestRule.setContent {
        MyApp()
    }
    
    composeTestRule
        .onNodeWithText("Product 123")
        .performClick()
    
    composeTestRule
        .onNodeWithText("Product Detail")
        .assertIsDisplayed()
}
```

---

## 성능 고려사항

### 1. 백스택 크기 관리

```kotlin
// 백스택이 너무 커지지 않도록 제한
fun navigateTo(key: AppRoute) {
    if (backStack.size > MAX_BACKSTACK_SIZE) {
        // 오래된 항목 제거
        backStack.removeAt(1) // Home은 유지
    }
    backStack.add(key)
}
```

### 2. 메모리 관리

```kotlin
// NavEntry가 백스택에서 제거되면 자동으로 메모리 해제
// ViewModel도 자동으로 cleared됨 (decorator 사용 시)
```

### 3. 상태 최적화

```kotlin
// 무거운 상태는 ViewModel에 저장
@Composable
fun ProductListScreen() {
    val viewModel = viewModel<ProductListViewModel>()
    val products by viewModel.products.collectAsState()
    
    // UI는 경량으로 유지
    LazyColumn {
        items(products) { product ->
            ProductItem(product)
        }
    }
}
```

---

## 디버깅 팁

### 1. 백스택 상태 확인

```kotlin
@Composable
fun DebugBackStack(backStack: SnapshotStateList<*>) {
    Text(
        text = "BackStack: ${backStack.joinToString(" -> ")}",
        modifier = Modifier.fillMaxWidth(),
        fontSize = 12.sp
    )
}
```

### 2. 네비게이션 로깅

```kotlin
fun navigateTo(key: AppRoute) {
    Log.d("Navigation", "Navigate to: $key")
    Log.d("Navigation", "Current stack: $backStack")
    backStack.add(key)
}

fun navigateBack() {
    val removed = backStack.lastOrNull()
    Log.d("Navigation", "Navigate back from: $removed")
    backStack.removeLastOrNull()
    Log.d("Navigation", "Current stack: $backStack")
}
```

### 3. Entry Provider 디버깅

```kotlin
entryProvider = { key ->
    Log.d("EntryProvider", "Resolving key: $key")
    when (key) {
        is Home -> {
            Log.d("EntryProvider", "Creating Home entry")
            NavEntry(key) { HomeScreen() }
        }
        else -> {
            Log.e("EntryProvider", "Unknown key: $key")
            NavEntry(Unit) { ErrorScreen() }
        }
    }
}
```

---

## 베스트 프랙티스

### 1. 라우트 구조화

```kotlin
// 패키지별로 라우트 그룹화
sealed interface AppRoute : NavKey

sealed interface AuthRoute : AppRoute {
    @Serializable data object Login : AuthRoute
    @Serializable data object Register : AuthRoute
}

sealed interface MainRoute : AppRoute {
    @Serializable data object Home : MainRoute
    @Serializable data class Profile(val userId: String) : MainRoute
}
```

### 2. 네비게이션 로직 캡슐화

```kotlin
class Navigator(private val backStack: SnapshotStateList<AppRoute>) {
    fun navigateToHome() {
        backStack.clear()
        backStack.add(Home)
    }
    
    fun navigateToProfile(userId: String) {
        backStack.add(Profile(userId))
    }
    
    fun navigateBack(): Boolean {
        return if (backStack.size > 1) {
            backStack.removeLastOrNull()
            true
        } else {
            false
        }
    }
    
    fun popTo(route: AppRoute) {
        val index = backStack.indexOf(route)
        if (index >= 0) {
            backStack.subList(index + 1, backStack.size).clear()
        }
    }
}
```

### 3. Entry Provider 모듈화

```kotlin
// 각 feature별 entry provider
object ProductEntryProvider {
    fun create(): (Any) -> NavEntry? = { key ->
        when (key) {
            is ProductList -> NavEntry(key) { ProductListScreen() }
            is ProductDetail -> NavEntry(key) { ProductDetailScreen(key.id) }
            else -> null
        }
    }
}

// 합성
entryProvider = { key ->
    ProductEntryProvider.create()(key)
        ?: UserEntryProvider.create()(key)
        ?: NavEntry(Unit) { NotFoundScreen() }
}
```

### 4. 타입 안전성 강화

```kotlin
// 제네릭을 활용한 강타입 백스택
@Composable
inline fun <reified T : NavKey> TypedNavDisplay(
    backStack: SnapshotStateList<T>,
    noinline onBack: () -> Unit,
    noinline entryProvider: (T) -> NavEntry
) {
    NavDisplay(
        backStack = backStack as SnapshotStateList<Any>,
        onBack = onBack,
        entryProvider = entryProvider as (Any) -> NavEntry
    )
}
```

---

## 자주 묻는 질문 (FAQ)

### Q1: Nav2와 Nav3를 함께 사용할 수 있나요?
**A**: 네, 가능합니다. 마이그레이션 중에는 두 라이브러리를 공존시킬 수 있습니다. 단, 동일한 화면에서 두 시스템을 혼용하지 않는 것이 좋습니다.

### Q2: Fragment/View를 Nav3에서 사용할 수 있나요?
**A**: 아니요. Nav3는 Compose 전용입니다. Fragment/View를 사용해야 한다면 Nav2를 계속 사용하거나, Compose로 마이그레이션해야 합니다.

### Q3: 백스택 크기에 제한이 있나요?
**A**: 기술적 제한은 없지만, 메모리 관리를 위해 적절한 크기를 유지하는 것이 좋습니다. 일반적으로 10-20개 이하가 권장됩니다.

### Q4: 딥링크를 어떻게 처리하나요?
**A**: `LaunchedEffect`를 사용하여 URI를 파싱하고 적절한 키를 백스택에 추가하면 됩니다. (위 고급 기능 섹션 참조)

### Q5: BottomNavigationBar와 함께 사용할 수 있나요?
**A**: 네. 각 탭마다 별도의 백스택을 유지하거나, 단일 백스택에서 특정 키를 필터링하여 사용할 수 있습니다. [Recipes](https://github.com/android/nav3-recipes)에 예제가 있습니다.

### Q6: 애니메이션을 완전히 비활성화할 수 있나요?
**A**: 네. `transitionSpec`을 `EnterTransition.None`과 `ExitTransition.None`으로 설정하면 됩니다.

```kotlin
NavDisplay(
    transitionSpec = {
        EnterTransition.None togetherWith ExitTransition.None
    }
)
```

---

## 참고 자료

### 공식 문서
- [Navigation 3 Guide](https://developer.android.com/guide/navigation/navigation-3) - 공식 문서
- [Navigation 3 Basics](https://developer.android.com/guide/navigation/navigation-3/basics) - 기본 개념
- [API Reference](https://developer.android.com/jetpack/androidx/releases/navigation3) - API 레퍼런스
- [Migration Guide](https://developer.android.com/guide/navigation/navigation-3/migration-guide) - 마이그레이션 가이드

### Google 블로그
- [Announcing Jetpack Navigation 3](https://android-developers.googleblog.com/2025/05/announcing-jetpack-navigation-3-for-compose.html) - 최초 발표
- [Navigation 3 is stable](https://android-developers.googleblog.com/2025/11/jetpack-navigation-3-is-stable.html) - 안정 버전 발표
- [Nav3 Spotlight Week](https://android-developers.googleblog.com/2025/12/learn-about-our-newest-jetpack.html) - 학습 주간

### 코드 샘플
- [nav3-recipes](https://github.com/android/nav3-recipes) - 공식 레시피 저장소
- [AOSP Source Code](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:navigation3/) - 전체 소스 코드

### 커뮤니티 리소스
- [Issue Tracker](https://issuetracker.google.com/issues?q=componentid:409828) - 버그 리포트 및 기능 요청
- [Stack Overflow](https://stackoverflow.com/questions/tagged/android-navigation3) - Q&A

---

## 버전 히스토리

| 버전 | 날짜 | 주요 변경사항 |
|------|------|--------------|
| 1.0.0 | 2025-11 | 안정 버전 출시 |
| 1.0.0-rc01 | 2025-10 | Release Candidate |
| 1.0.0-beta01 | 2025-09 | Beta 버전 |
| 1.0.0-alpha11 | 2025-08 | SceneStrategy API 개선 |
| 1.0.0-alpha10 | 2025-07 | NavDisplay 오버로드 추가 |
| 1.0.0-alpha07 | 2025-06 | Predictive back 지원 |
| 1.0.0-alpha01 | 2025-05 | 최초 알파 버전 (Google I/O) |

---
