## 기록하는 사람
<img width="146" alt="image" src="https://user-images.githubusercontent.com/53300830/200325713-fc0e0ef2-a9bd-43ea-803f-636e4e6bb038.png">

## ✅ Daily 01
### Wiki
- Ground Rule
  - 몇시부터 몇시를 코어 타임으로 할지
  - 밥시간 등등
- Convention
  - Git, Resource, Kotlin 컨벤션
- Setting
  - ktlint 적극 활용

### 프로젝트
- 멀티모듈 활용
- 클린 아키텍처 기반
- gradle -> kts 마이그레이션 적용
  - 여러 import 구문들 List로 합쳐서 Boilerplate Code 제거

### 리뷰어님과의 만남
- 첫주는 수요일 20시에 만남을 갖기로 결정
- 현재 우리가 구현 예정인 프로젝트에 대해서 간략하게 설명

## ✅ Daily 02

### 위치 권한

- 사용자가 인증을 하게 되면 권한을 요청
- 권한을 받지 않은 경우
  - 홈 화면 상단에 위치 정보를 요청하는 UI
- 위치 권한이 있는 경우
  - 홈 화면 상단에 거리에 따른 기프티콘 목록 UI
  - 기프티콘 추가와 동시에 해당 브랜드를 DB에 저장

### 기프티콘 추가 방식

- 카카오톡, 메세지 등에서 이미지 전달을 통해 추가
- 앱 내에서 + 버튼을 통해 추가
  - 갤러리로 이동