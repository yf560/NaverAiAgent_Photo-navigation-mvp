**한국어** · [English](README.en.md)

# PhotoNav (리뉴얼 예정) · 사진으로 찾는 촬영 지점

![대구근대역사관 예시 사진에서 추출한 두 사람의 윤곽과 비교 사진](docs/showcase/museum-ko.png)

**같은 건물 앞에서 찍었는데, 왜 사진 속 두 사람은 더 작게 보일까요?**

PhotoNav는 예시 사진에서 인물의 윤곽을 따내 촬영 화면에 겹쳐 보여줍니다. 오른쪽 사진에서는 두 사람의 발이 가이드보다 위에 있고 몸도 오른쪽으로 치우쳤습니다. 촬영자는 이 차이를 보며 거리와 구도를 조정할 수 있습니다.

*대구근대역사관에서의 구도를 비교하기 위해 프로젝트에서 사용한 AI 예시 사진과 실제 투명 가이드입니다. 아래 클릭형 데모는 대구 야외음악당을 배경으로 합니다.*

### 현재 프로토타입

![촬영 지점 지도, 무대 배경 투샷 선택, 두 사람의 위치와 지붕선 안내](docs/showcase/flow-ko.png)

*[클릭형 데모](https://yf560.github.io/NaverAiAgent_Photo-navigation-mvp/prototype/)의 모의 카메라 화면입니다. [기획서](https://yf560.github.io/NaverAiAgent_Photo-navigation-mvp/)*

## 사진 선택에서 길찾기까지

1. 장소별 예시 사진과 추천 시간대를 함께 보며 원하는 장면을 고릅니다.
2. 해시태그로 촬영 구도를 좁히고 프레임을 선택합니다.
3. 촬영 화면에서 무대 지붕선과 두 사람의 얼굴 위치를 안내선에 맞춥니다.

## 기획서 개편

처음 보는 사람이 촬영 지점을 선택하는 과정을 바로 따라갈 수 있도록 [첫 화면과 MVP 설명](https://github.com/yf560/NaverAiAgent_Photo-navigation-mvp/commit/8194032)을 재구성했습니다. [태그를 이용한 탐색 과정](https://github.com/yf560/NaverAiAgent_Photo-navigation-mvp/commit/7e0c745)을 화면에 반영하고 [기획서에서 데모로 이동하는 경로](https://github.com/yf560/NaverAiAgent_Photo-navigation-mvp/commit/aa18372)를 연결했습니다.

## 검증 범위

공개 데모에서는 화면 전환을 확인할 수 있습니다. 지도 연동과 API, DB 모델은 [설계 문서](index.html)에 담았습니다. 실제 현장에서 사용자가 원하는 촬영 지점을 찾는 데 걸리는 시간과 도착 성공률은 추가 검증이 필요합니다.
