# 포토 내비게이션 · 네이버 지도 기반 MVP

어디에서 어떤 사진을 찍을지 정한 뒤 촬영 지점까지 이동하는 흐름을 설계했습니다. [클릭형 데모](https://yf560.github.io/NaverAiAgent_Photo-navigation-mvp/prototype/) · [기획서](https://yf560.github.io/NaverAiAgent_Photo-navigation-mvp/)

## yf560의 기획과 리뉴얼 기록

| 단계 | 바꾼 내용 | 근거 |
| --- | --- | --- |
| 탐색 설계 | 장소를 고를 때 예시 사진과 추천 시간대를 함께 보고, 해시태그로 촬영 프레임을 좁히도록 설계했습니다. | [화면 흐름과 태그 변경](https://github.com/yf560/NaverAiAgent_Photo-navigation-mvp/commit/7e0c745) |
| 기획서 개편 | 첫 화면과 MVP 설명을 정리해 핵심 시나리오부터 검토할 수 있게 했습니다. | [레이아웃 변경](https://github.com/yf560/NaverAiAgent_Photo-navigation-mvp/commit/8194032) |
| 시연 연결 | 기획서에서 클릭형 프로토타입으로 바로 이동하도록 배포 경로를 구성했습니다. | [배포 변경](https://github.com/yf560/NaverAiAgent_Photo-navigation-mvp/commit/aa18372) |

## 검증 범위

공개 데모에서는 화면 전환을 확인할 수 있습니다. 지도 연동과 API, DB 모델은 [설계 문서](index.html)에 담았습니다. 실제 현장에서 사용자가 원하는 촬영 지점을 찾는 데 걸리는 시간과 도착 성공률은 추가 검증이 필요합니다.
