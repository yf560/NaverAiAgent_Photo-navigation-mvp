# 포토 내비게이션 · 네이버 지도 기반 MVP

지도에서 명소를 찾아 도착해도 예시 사진과 같은 구도가 나오는 위치는 다시 찾아야 합니다. PhotoNav는 **사진을 찍고 싶은 장소와 카메라를 들고 서야 할 지점**을 구분해 길찾기를 설계한 프로젝트입니다.

[클릭형 데모](https://yf560.github.io/NaverAiAgent_Photo-navigation-mvp/prototype/) · [기획서](https://yf560.github.io/NaverAiAgent_Photo-navigation-mvp/)

## 사진 선택에서 길찾기까지

1. 장소별 예시 사진과 추천 시간대를 함께 보며 원하는 장면을 고릅니다.
2. 해시태그로 촬영 구도를 좁히고 프레임을 선택합니다.
3. 선택한 사진을 기준으로 촬영 지점까지 이동하는 안내를 확인합니다.

## 기획서 개편

처음 보는 사람이 촬영 지점을 선택하는 과정을 바로 따라갈 수 있도록 [첫 화면과 MVP 설명](https://github.com/yf560/NaverAiAgent_Photo-navigation-mvp/commit/8194032)을 재구성했습니다. [태그를 이용한 탐색 과정](https://github.com/yf560/NaverAiAgent_Photo-navigation-mvp/commit/7e0c745)을 화면에 반영하고 [기획서에서 데모로 이동하는 경로](https://github.com/yf560/NaverAiAgent_Photo-navigation-mvp/commit/aa18372)를 연결했습니다.

## 검증 범위

공개 데모에서는 화면 전환을 확인할 수 있습니다. 지도 연동과 API, DB 모델은 [설계 문서](index.html)에 담았습니다. 실제 현장에서 사용자가 원하는 촬영 지점을 찾는 데 걸리는 시간과 도착 성공률은 추가 검증이 필요합니다.
