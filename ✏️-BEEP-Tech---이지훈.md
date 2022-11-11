> 이지훈의 기술 블로그

## 👨‍🔧 자동화

### 리뷰어 등록을 자동으로 해보자!

[참고](https://goodgid.github.io/Github-CODEOWNERS/#summary)

> 다양한 방법이 존재하지만 Team으로 다루는 방법으로 이야기 해보겠습니다!

<img width="700" alt="스크린샷 2022-11-11 오전 3 04 37" src="https://user-images.githubusercontent.com/53300830/201173126-81d42053-e999-4d43-97fc-9c20d58bfbbc.png">  

- 본인이 속한 소속에서 위에 Teams 탭에 들어간다.
- 지금은 이미 팀이 존재하지만 사진에서 빨간 네모로 해놓은 `New Team` 으로 만들자!

<img width="700" alt="image" src="https://user-images.githubusercontent.com/53300830/201173655-44e4f2e6-d489-447f-b3f5-750c0e9d6ec1.png">

- Members 탭에 본인이 원하는 팀원을 초대해주세요!

이렇게 하면 PR을 올릴때 해당 팀에 모든 인원이 추가가 될 것입니다!   

만약 특정 인원만을 추가하고 싶다면 팀을 추가하는 방법 말고 `*.java @goodGid1 @goodGid2 @goodGid3` 이런식으로 추가하시면 됩니다!

<img width="339" alt="스크린샷 2022-11-11 오전 3 06 37" src="https://user-images.githubusercontent.com/53300830/201173144-b6e31e47-5285-402a-85f3-1205fc75882a.png">  

- 그리고 메인화면에 이런 사진이 보일텐데 여기서 네모친 곳을 꼭 기억해주세요

<img width="1265" alt="스크린샷 2022-11-11 오전 3 07 05" src="https://user-images.githubusercontent.com/53300830/201173154-b981ab54-aba5-4909-9e30-ed0695a97e1d.png">  

- 본인 프로젝트에서 .github(파일 경로 참고해주세요!) 에서 `CODEOWNERS` 파일을 만들고 이전 사진에서 네모친 곳에 적힌 것을 적어주시면 됩니다.

### 우리는 PR을 날리고서 Merge 되면 브랜치를 없애고 싶어!

> PR을 날린뒤 해당 Branch를 어떻게할까 팀원들과 고민한 결과 없애기로 결정해서 어떻게 할까 하다가 아래와 같은 속성이 있어 적용을 하게 됐습니다 :) 

<img width="800" alt="image" src="https://user-images.githubusercontent.com/53300830/201261874-6aa2584b-b4ce-4fd3-aaec-3d6cd6876a45.png">

## 😇 아키텍처 

### 내가 생각한 클린 아키텍처 구조!

![제목 없는 다이어그램-페이지-1 drawio (1)](https://user-images.githubusercontent.com/53300830/201174939-a084bffa-c279-4a4e-97cf-b806cc516d07.png)



