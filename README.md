**한국어** · [English](README.en.md)

# PhotoNav (리뉴얼 예정) · 마음에 드는 사진을 촬영 가이드로

![대구근대역사관 예시 사진에서 추출한 두 사람의 윤곽과 비교 사진](docs/showcase/museum-ko.png)

**“나도 이렇게 찍어 줘”라는 부탁이 제일 어려운 사람을 위해.**

친구가 보여준 사진을 보고도 몇 걸음 물러서야 할지, 화면에 배경을 얼마나 담아야 할지 감이 안 올 때가 있습니다. PhotoNav는 그 사진에서 인물의 윤곽을 따서 카메라 화면에 겹쳐 보여줍니다. 친구의 얼굴과 발끝을 가이드에 맞춰 찍고, 원본과 비교해 다음 컷에서 바꿀 점을 찾을 수 있습니다.

*두 사람의 윤곽과 77.9%는 기존 실험의 AI 예시 사진 한 쌍을 비교한 결과입니다. 리뉴얼 첫 검증은 1인 전신 촬영부터 시작합니다.*

[클릭형 데모](https://yf560.github.io/NaverAiAgent_Photo-navigation-mvp/prototype/) · [기획서](https://yf560.github.io/NaverAiAgent_Photo-navigation-mvp/) · [리뉴얼 기획안](docs/renewal.md)

### 현재 프로토타입

![촬영 지점 지도, 무대 배경 투샷 선택, 두 사람의 위치와 지붕선 안내](docs/showcase/flow-ko.png)

*현재 데모에서는 미리 준비된 사진을 고르고 모의 카메라로 구도를 맞춰 볼 수 있습니다.*

## 예시 사진을 골라 구도 맞추기

1. 장소별 예시 사진과 추천 시간대를 함께 보며 원하는 장면을 고릅니다.
2. 해시태그로 촬영 구도를 좁히고 프레임을 선택합니다.
3. 촬영 화면에서 무대 지붕선과 두 사람의 얼굴 위치를 안내선에 맞춥니다.

## 기획서 개편

처음 보는 사람이 촬영 지점을 선택하는 과정을 바로 따라갈 수 있도록 [첫 화면과 MVP 설명](https://github.com/yf560/NaverAiAgent_Photo-navigation-mvp/commit/8194032)을 재구성했습니다. [태그를 이용한 탐색 과정](https://github.com/yf560/NaverAiAgent_Photo-navigation-mvp/commit/7e0c745)을 화면에 반영하고 [기획서에서 데모로 이동하는 경로](https://github.com/yf560/NaverAiAgent_Photo-navigation-mvp/commit/aa18372)를 연결했습니다.

## 검증 범위

공개 데모에서는 화면 전환을 확인할 수 있습니다. 지도 연동과 API, DB 모델은 [설계 문서](index.html)에 담았습니다. 실제 현장에서 사용자가 원하는 촬영 지점을 찾는 데 걸리는 시간과 도착 성공률은 추가 검증이 필요합니다.
