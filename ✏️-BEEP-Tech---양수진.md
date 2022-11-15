> 양수진의 기술 블로그

<details>
<summary>🔥 Firebase Google 로그인 세팅 중 겪은 오류</summary>
<div markdown="1">

## 🔥 Firebase Google 로그인 세팅 중 겪은 오류

### 1. google-services.json 

![image](https://user-images.githubusercontent.com/69582122/201480972-b9f4456a-f32a-45d8-a8ee-694e6b843800.png)

Firebase의 인증키 등 정보가 담긴 파일입니다. 보통은 프로젝트 상위 폴더에 넣고 빌드하면 `bulid - generated - res - google-services` 경로에 `values.xml` 파일이 생성됩니다. `values.xml` 파일 내에는 누가 봐도 중요해 보이고 없으면 연동 안 될 것 같고 유출시키면 큰일 날 것 같은 값들이 생깁니다.

![image](https://user-images.githubusercontent.com/69582122/201481225-26c2bc8f-5cd6-42f7-abf1-85e6a8aa1987.png)

![image](https://user-images.githubusercontent.com/69582122/201481351-6f409ebf-b9bc-4056-b8a8-ec07197e8f89.png)

BEEP의 모듈 구조는 다음과 같습니다. 예. 멀티모듈입니다.
Firebase 인증을 요청할 `presentation` 모듈의 최상위 폴더에 `google-services.json` 파일을 위치시키면 됩니다. 
그리고 빌드시키면... `values.xml` 파일이 생성 안 됩니다. 이제 살펴봐야 하는 곳은 `google-service.json` 파일 자체입니다. 

```
{
  "project_info": {
    "project_number":
    "project_id": 
    "storage_bucket":
  },
  "client": [
    {
      "client_info": {
        "mobilesdk_app_id": 
        "android_client_info": {
          "package_name": "com.lighthouse.beep"
        }
      },
      "oauth_client": [
        {
          "client_id": 
          "client_type": 
          "android_info": {
            "package_name": "com.lighthouse.beep",
            "certificate_hash": 
          }
        },
        {
          "client_id": 
          "client_type":
          "android_info": {
            "package_name": "com.lighthouse.beep",
            "certificate_hash":
          }
        },
```

이런 식의 json 파일인데, 싱글 모듈이 아니기 때문에 사용할 모듈 이름으로 `package_name`을 고쳐주어야 합니다. 

```
{
  "project_info": {
    "project_number":
    "project_id": 
    "storage_bucket":
  },
  "client": [
    {
      "client_info": {
        "mobilesdk_app_id": 
        "android_client_info": {
          "package_name": "com.lighthouse.presentation"
        }
      },
      "oauth_client": [
        {
          "client_id": 
          "client_type": 
          "android_info": {
            "package_name": "com.lighthouse.presentation",
            "certificate_hash": 
          }
        },
        {
          "client_id": 
          "client_type":
          "android_info": {
            "package_name": "com.lighthouse.presentation",
            "certificate_hash":
          }
        },
```

위와 같이 바꿔주고 Rebuild 해주면 정상적으로 `values.xml`이 생성됩니다.

### 2. Ignoring header X-Firebase-Locale because its value was null.

우여곡절 끝에 `values.xml`의 값으로 구글 로그인 요청을 시도하면 저 로그가 뜨면서 무반응일 수 있습니다.

> 실제 디바이스에서 실행시키면 정상작동합니다. 

### 3. com.google.android.gms.common.SignInButton

![image](https://user-images.githubusercontent.com/69582122/201482112-b414aee3-ad7b-41da-8b36-6bbcf0681ab8.png) [구글 로그인 브랜드 가이드라인](https://developers.google.com/identity/branding-guidelines?hl=ko)

구글 소셜 로그인 버튼에 대한 가이드라인을 준수해야 합니다. 일일히 준수하기 귀찮으니 google play service에 포함된 `gms.common.SignInButton`를 갖다 썼습니다.

![image](https://user-images.githubusercontent.com/69582122/201482108-ce6db222-83dd-42cf-b1f4-f4c90aadd187.png)

`app:buttonSize="wide"`설정으로 넓은 스타일로 바꿔주어도 황당하게도 로고가 보이지 않습니다.

> 실제 디바이스에서 실행시키면 정상적으로 나타납니다.

![image](https://user-images.githubusercontent.com/69582122/201482223-825c689b-4a12-455c-86e5-b06d66a964db.png)

</div>
</details>



