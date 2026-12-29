**한국어** · [English](README.en.md)

# PhotoNav (리뉴얼 예정) · 사진으로 찾는 촬영 지점

![PhotoNav · 촬영 지점과 두 사람의 구도를 표현한 AI 콘셉트 이미지](docs/showcase/photonav.png)

**대구 야외음악당에 도착했다. 그런데 이 사진은 어디서 찍었지?**

같은 광장에서도 카메라를 든 위치와 높이에 따라 무대 지붕선이 달라집니다. PhotoNav는 장소를 찾은 다음, 원하는 사진을 골라 화면 속 윤곽선에 배경과 인물을 맞춰보는 과정을 연결합니다.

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
