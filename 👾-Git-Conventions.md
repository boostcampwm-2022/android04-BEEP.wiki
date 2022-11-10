## 커밋 컨벤션

[참고](https://shshksh.notion.site/4994f5f076704b789ccc644bd63310a3)

```
Issue #{이슈번호} feat: blog 데이터 바인딩 직용

- 리사이클러뷰 아이템 onClick, adapter 추가
```
- Issue #{이슈번호} 는 자동생성 된다.

### type : 커밋의 성격을 나타낸다.

* `feat`: 새로운 기능

* `fix` : 버그 수정

* `docs`: Readme 같은 document 수정

* `style` : 코드 포맷팅 등 세미클론 작업 (기존의 코드나 로직은 절대로 변경돼서는 안된다.)

* `refactor` : 코드 리팩토링

* `test` : 테스트 코드 추가

* `chore` : 프로젝트 환경설정 변경, 빌드 구성 변경 등에 사용

### subject : 커밋 메시지의 제목을 나타낸다.

* 메세지 제목은 굳이 영어로 하지 않아도 된다.

* 총 50자 이내로 하며 마침표를 사용하지 않는다.

### body : 커밋이 단순하다면 생략

* 어떤 작업을 수행했는지와 목적을 작성한다.

* what → why → how

* 각 라인은 72자를 초과해서는 안된다.

### footer : issue number


## 커밋 전략

1. 커밋을 진행할때는 실행이 가능한 단위
2. 가능한 작은 단위로 커밋을 진행한다.

## 브랜치 전략

adnroid04-BEEP(upstream) ↔︎ developer(upstream) ↔︎ feature(local) 

fix branch