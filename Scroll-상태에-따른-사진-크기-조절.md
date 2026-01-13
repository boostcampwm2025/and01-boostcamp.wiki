# 장소 상세 화면 Scroll 상태에 따른 사진 크기 조절
## 목표
| 스크롤 전 | 스크롤 후 |
|---|---|
| <center><img width="215" height="484" src="https://github.com/user-attachments/assets/6ee1181f-28a8-4fe5-b6fe-b0915c071ec2" /><br/><sub>초기 진입 시 몰입도 확보</sub></center> | <center><img width="215" height="484" src="https://github.com/user-attachments/assets/a9eec20e-dd91-42aa-bae0-db7d7019b7a8" /><br/><sub>스크롤 시 정보 가독성 강화</sub></center> |

## 문제 상황
처음에는 단순히 사진의 크기 조절을 위해 `Modifier.graphicsLayer`를 활용하여 scale 조절을 하니 사진의 크기는 줄었으나 공간을 차지하고 있는 문제 발생했습니다.
이는 `Modifier.graphicsLayer`의 scale 값을 갱신하게 되면 Draw 단계 중 GPU가 그리는 단계만 다시 진행하게 됩니다. 즉, Layout 단계와 Draw 단계 중 DrawModifier를 적용하는 부분은 넘어가고, graphicsLayer가 적용되는 부분만을 진행하게 됩니다. 이는 Pixel을 그리는 단계이므로 실질적으로 그 전에 배치되었던 공간을 변경하지 않습니다. 그렇기 때문에 사진은 작아지도록 보여지지만 그 전에 사진이 가지고 있던 공간은 유지되고 있었습니다.
따라서 `Modifier.graphicsLayer`를 사용하기 보다는 `Modifier.height()`에 scroll 상태에 따라 변경되는 height 값을 넣어 Layout 단계에서 다시 시작하도록 변경했습니다.

## 학습 내용
### 컴포넌트의 그리기 과정
Composable은 기본적으로 Composition -> Layout -> Draw 총 3단계에 거쳐서 그립니다.

**Composition**
Composition 단계에서는 UI 트리 구조를 생성하고 상태 의존성을 기록하는 단계입니다.

**Layout**
Layout 단계에서는 위치와 크기를 측정합니다.

**Draw**
Draw 단계에서는 Layout 단계까지의 정보를 바탕으로 Canvas에 그리기 명령을 기록합니다.

### Modifier의 함수와 단계별 영향
Modifier의 함수 중에는 Layout, Draw 단계에 영향을 주는 것들이 존재하고, graphicsLayer를 사용해 추가적인 작업 또한 가능합니다.

**Layout**
Layout 단계에 영향을 주는 Modifier함수에는 흔히 사용하는 `height()`, `width()`와 같은 함수들이 크기를 제한하는 함수와 `offset()`과 같이 위치를 정하는 함수들이 포함됩니다.

**Draw**
Draw 단계에 영향을 주는 Modifeir 함수에는 `drawBehind()`, `drawWithContent()`등 Draw 단계에서 pixel을 그릴 때 적용되는 함수들입니다.

**graphicsLayer**
Modifier의 확장 함수 `graphicsLayer{}`역시 Draw 단계에 영향을 주기는 하지만 graphicsLayer 독립적으로 처리가 가능합니다.
`graphicsLayer{}`의 경우에 GPU를 사용하며 Draw 단계 이후에 생성된 레이어(RenderNode)를 기반으로 DrawModifier를 재실행 없이 GPU 합성 단계에서 시각적 변형을 적용할 수 있도록 합니다.

### 실행되는 흐름
```
Composition
   ↓
Layout (measure + place)
   ↓
Draw (CPU) # Canvas 명령 기록
   ↓
GraphicsLayer (Layer 생성 / 속성 반영) # 레이어 변형 정보 설정
   ↓
GPU 합성 (RenderNode) # 실제 픽셀 출력
   ↓
Screen
```