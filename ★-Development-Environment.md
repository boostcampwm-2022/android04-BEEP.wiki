### import Wildcard 방지
[Wildcard - 방지](https://hooun.tistory.com/18)    
![import](https://user-images.githubusercontent.com/9216335/200279155-b9ed2363-940d-4a53-bf88-f49e5c20bf28.png)  
File - Settings - Editor - Kotlin - imports
* Top-Level Symbols
  * Use single name import 선택

### Hard wrap Setting
![wrappingAndBraces](https://user-images.githubusercontent.com/9216335/200279819-d1c7650e-69ea-445c-b9f2-ea9f3d7abc39.png)  
File - Settings - Editor - Kotlin - Wrapping and Braces
* Hard wrap at : 120

### ktLint
[ktlint](https://pinterest.github.io/ktlint/)  
![ktlinkt](https://user-images.githubusercontent.com/9216335/200279894-d17cd466-b70e-4dba-9f50-1dc22364b7a7.png)  
File - Settings - Plugins - ktlint  

### JSON To Kotlin
![JSON to Kotlin Class](https://user-images.githubusercontent.com/9216335/200764885-471e2e28-20ed-40d3-93cf-cadaa10ec111.png)
File - Settings - Plugins - JSON to Kotlin Class

## Firebase 디지털 지문 추가

**Keytool 이 없다면**

1. [[jdk 설치](https://www.oracle.com/java/technologies/downloads)](https://www.oracle.com/java/technologies/downloads)
2. 환경변수 추가
- Win + R → sysdm.cpl ,3
- ex) C:\Program Files\Java\jdk-19\bin

**SHA-1 키확인**

- keytool -list -v -alias androiddebugkey -keystore %USERPROFILE%\.android\debug.keystore  
- 비밀번호는 android  

**Firebase 키 등록**

- Firebase 프로젝트 - 설정 - 디지털 지문 추가  
- `google-services.json` 파일은 app 모듈 밑에 저장  
(ignore 여부 확인!)

## Github 를 Settings/Preferences 에서 노출

![Github Issue](https://user-images.githubusercontent.com/9216335/201003703-fedf5e03-1ea7-460a-b6d7-353c07040242.png)
-Settings - Plugins - GitHub
