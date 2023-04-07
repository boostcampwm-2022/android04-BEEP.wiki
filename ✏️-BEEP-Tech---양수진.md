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



<details>
<summary>👆 안드로이드에서 지문 인증 하기!</summary>
<div markdown="1">

## 안드로이드에서 지문 인증 하기! 

API 23부터 `FingerprintManager`를 이용해서 지문 인식을 사용할 수 있게 되었다. 
그리고 API 29부터는 `androidx.biometric` 라이브러리가 등장하며 deprecated 되었다.
BEEP의 MIN SDK는 API 23이므로 23 ~ 28 대응을 위해 버전에 따라 각각 FingerprintManager와 BiometricPrompt를 사용토록했다.
(이때까지는 알지 못했던 사실이 있다.. )

![BEEP-지문_인증 drawio](https://user-images.githubusercontent.com/69582122/203838961-d7ad2937-f536-46bb-9199-679aef83632e.png)


### FingerprintManager

> This class was deprecated in API level 28.
See BiometricPrompt which shows a system-provided dialog upon starting authentication. In a world where devices may have different types of biometric authentication, it's much more realistic to have a system-provided authentication dialog since the method may vary by vendor/device.


FingerprintManager로 지문 인증을 하기 위해서는 2가지 준비물이 필요하다. 

첫번째 준비물은 `CryptoObject` 다. `CryptoObject`는 안드로이드 `KeyStore`에서 생성하여 관리된다. `CryptoObject`와 KeyStore에 관한 내용은 이 다음에 암호화에서 자세히 다룰 예정이다. 멜웨어가 지문 센서에서 반환된 결과를 가로채서 변조하거나 하는 위험이 있을 수 있으므로 지문 인증 요청의 무결성을 보호하기 위해 필요하다는 사실만 알고 넘어가도록 하겠다. 


두번째 준비물은 Custom BottomSheetDialog가 필요하다. 지문 인증을 시도하면 뜨는 그 창을 개발자가 그려서 보여주어야 한다. xml 레이아웃 만들라는 말이다.

![image](https://user-images.githubusercontent.com/69582122/203839157-ec6254ba-208d-4eb2-ad56-39f43b27879d.png)



가장 먼저 Manifest에서 USE_FINGERPRINT을 주어야 한다. ~~줄이 쫙 그어져서 나옵니다.. 그 이유는 뒤에서 밝혀집니다..~~

```kotlin
<uses-permission android:name="android.permission.USE_FINGERPRINT" />
```

이제 Context에서 FingerprintMagnager를 생성하여 `FingerprintManager`에서 제공하는 기능들로 구현하기만 하면 된다.

```kotlin
fingerprintManager = FingerprintManagerCompat.from(activity.applicationContext)
```

지문 인증을 요청하기 전, 지문 인증 사용 가능 여부를 알아볼 수 있다.

- `public boolean hasEnrolledFingerprints()`
   - 기기에 지문이 등록되어 있는지 확인
   - 등록되어 있지 않다면 `registerForActivityResult`로 설정 화면으로 보내주는 등의 행동을 구현하면 된다.
- `public boolean isHardwareDetected()`
   - 지문인식이 사용 가능한 기기인지 확인한다.
   - 슬프지만 여기서 `false`면 진짜 못 쓰는거다. 


이제 지문 인증을 사용할 수 있는지까지도 검사했다. 이제 지문 인증을 시도해보자.

```kotlin
    public void authenticate(@Nullable CryptoObject crypto, int flags,
            @Nullable CancellationSignal cancel, @NonNull AuthenticationCallback callback,
            @Nullable Handler handler)
```

- CryptoObject: 위에서 언급한 CryptoObject를 넣어주면 된다. Compat이 아닌 버전에서는 필수이다. 
- AuthenticationCallback: 지문 인증 결과에 따른 콜백이다. `FingerprintManagerCompat.AuthenticationCallback` 을 구현해주면 된다. 


#### FingerprintManagerCompat.AuthenticationCallback

```kotlin
   override fun onAuthenticationFailed() {
      super.onAuthenticationFailed()  
      // 인증 실패 시 행동
   }

   override fun onAuthenticationSucceeded(result: FingerprintManagerCompat.AuthenticationResult?) {
      super.onAuthenticationSucceeded(result)   
      // 인증 성공 시 행동      
   }

   override fun onAuthenticationError(errorCode: Int, errString: CharSequence?) {
      super.onAuthenticationError(errorCode, errString)    
      // 인증 중 에러 발생 시 행동
      // 어떤 에러가 발생했는지 알려준다.
   }
```
    
여기서 주목해야 하는 것은 `onAuthenticationError` 이다. 정말 다양한 에러가 발생하고, 그에 따른 대응을 해주어야 한다. 

```java
    public static final int FINGERPRINT_ACQUIRED_GOOD = 0;
    public static final int FINGERPRINT_ACQUIRED_IMAGER_DIRTY = 3;
    public static final int FINGERPRINT_ACQUIRED_INSUFFICIENT = 2;
    public static final int FINGERPRINT_ACQUIRED_PARTIAL = 1;
    public static final int FINGERPRINT_ACQUIRED_TOO_FAST = 5;
    public static final int FINGERPRINT_ACQUIRED_TOO_SLOW = 4;
    public static final int FINGERPRINT_ERROR_CANCELED = 5;
    public static final int FINGERPRINT_ERROR_HW_NOT_PRESENT = 12;
    public static final int FINGERPRINT_ERROR_HW_UNAVAILABLE = 1;
    public static final int FINGERPRINT_ERROR_LOCKOUT = 7;
    public static final int FINGERPRINT_ERROR_LOCKOUT_PERMANENT = 9;
    public static final int FINGERPRINT_ERROR_NO_FINGERPRINTS = 11;
    public static final int FINGERPRINT_ERROR_NO_SPACE = 4;
    public static final int FINGERPRINT_ERROR_TIMEOUT = 3;
    public static final int FINGERPRINT_ERROR_UNABLE_TO_PROCESS = 2;
    public static final int FINGERPRINT_ERROR_USER_CANCELED = 10;
    public static final int FINGERPRINT_ERROR_VENDOR = 8;
```

몇 개만 알아보자면

- FINGERPRINT_ERROR_NO_FINGERPRINTS: 등록된 지문이 없음
- FINGERPRINT_ERROR_LOCKOUT: 5회 틀릴 시 일시적으로 지문 센서가 비활성화
- FINGERPRINT_ERROR_LOCKOUT_PERMANENT: 진짜 너~~~~~무 많이, 자주 틀려서 영구적으로 지문 센서가 비활성화
- FINGERPRINT_ERROR_USER_CANCELED: Custom BottomSheetDialog 의 Negative Button을 눌러 지문 인증이 취소됨

... 등이 있다. 
UI든 시스템이든 에러 코드에 맞게 하나하나 대응해주어야 한다. 아래는 에러 코드에 맞게 Custom BottomSheetDialog 를 갱신하는 모습이다. 

![지문인증_28](https://user-images.githubusercontent.com/69582122/203839215-65ab5d73-3f29-48fb-8950-72bfae9411fe.gif)
![지문인증_28_많이틀림](https://user-images.githubusercontent.com/69582122/203839221-0828c103-9149-47ec-80f6-70b1664cbaf1.gif)

그러면 이제 `authenticate`에 필요한 인자를 모두 준비했으니 진짜진짜 인증을 할 수 있다.

```kotlin
   fingerprintManager.authenticate(
         FingerprintManagerCompat.CryptoObject(getFingerprintCipherUseCase()),
         0,
         cancellationSignal,
         fingerprintCallback,
         null
   )
```

할 수 있을거라 생각했지만... `authenticate`을 호출하고 무반응이다. 가장 중요한 포인트이다.
**`authenticate`를 호출한 후 어느 종류간에 상관없이 `BottomSheetDialog`를 `show()` 해주지 않으면 지문 인증이 시작되지 않는다.** 
이 사실을 모른 채.. 디버깅을 하느랴 정~말 많은 시간을 소비했다. 일반적인 기능이 아니기도 하고 이미 deprecate까지 된 기능이기 때문에 자료가 정말 없었다. 

`fingerprintBottomSheetDialog.show(activity.supportFragmentManager, "FingerprintBottomSheetDialog")`

`BottomSheetDialog`를 보여주고 나면 지문 인식을 대기하는 상태에 들어서게 되고, 인증에 관한건 시스템이 알아서 처리한 후 `AuthenticationCallback`으로 알려준다. 

---

### BiometricPrompt

API 29부터 지원되는 생체 인식 라이브러리이다. BiometricManager에는 지문 뿐만 아니라 얼굴 인식 등의 생체 인식이 포함되어 있다. 

FingerprintManager와 비교했을 때 귀찮은 구현이 확 줄어든다. 내가 느낀 장점들은 다음과 같다.

- Custom Dialog 필요 없이 알아서 기기에 알맞는 지문 인증 UI를 그려준다. 화면에 지문 인식 센서가 있는 경우 그 위치에 딱 보여준다. 
- 실패, 오류 등에 대한 UI도, 재시도 등의 시스템도 알아서 처리해준다.
- CryptoObject의 사용은 선택 사항이다. 


androidx의 biometric 라이브러리에 포함되어 있기 때문에 dependency를 추가해주어야 한다.

```gradle
def biometric_version = '1.0.0'
implementation "androidx.biometric:biometric:$biometric_version"
```

FingerprintManager에서 그랬듯 BiometricManager를 만들어 준다.

```kotlin
val biometricManager = BiometricManager.from(activity.applicationContext)
```

Custom Dialog를 만드는 대신 `BiometricPrompt`를 아래와 같이 만들 수 있다. 따로 레이아웃을 설정할 필요 없이 문구만 달아주면 ok다.
```kotlin
    private val promptInfo: BiometricPrompt.PromptInfo by lazy {
        BiometricPrompt.PromptInfo.Builder().apply {
            setTitle("지문 인증")
            setDescription("기기에 저장된 기프티콘을 보호합니다.")
            setNegativeButtonText("취소")
        }.build()
    }

```

![image](https://user-images.githubusercontent.com/69582122/203839455-0ea03cc6-a449-4a5c-9d7a-8cc936a903a8.png)

`canAuthenticate` 함수로 지문 인증 사용 가능 여부를 확인할 수 있다. 사용 가능 여부 혹은 불가 이유는 INT 코드로 나온다.

```kotlin
biometricManager.canAuthenticate(BiometricManager.Authenticators.BIOMETRIC_STRONG or BiometricManager.Authenticators.DEVICE_CREDENTIAL)

// 반환 코드 목록
   BIOMETRIC_SUCCESS, // 사용 가능
   BIOMETRIC_STATUS_UNKNOWN, // 사용 불가, 일부분이 현재 api와 incompatibility한 경우 
   BIOMETRIC_ERROR_UNSUPPORTED, // 지문 인증을 지원하지 않는 안드로이드 버전
   BIOMETRIC_ERROR_HW_UNAVAILABLE, // 일시적으로 기기가 지문 인증을 사용할 수 없는 상태 
   BIOMETRIC_ERROR_NONE_ENROLLED, // 등록된 지문, 보안 수단이 없음
   BIOMETRIC_ERROR_NO_HARDWARE, // 생체 센서가 없음
   BIOMETRIC_ERROR_SECURITY_UPDATE_REQUIRED // 보안 업데이트를 하기 전까지 센서를 사용할 수 없음
```

#### BiometricPrompt.AuthenticationCallback

지문 인증 결과에 따라 호출되는 Callback이다. 

```kotlin
   override fun onAuthenticationSucceeded(result: BiometricPrompt.AuthenticationResult) {
      super.onAuthenticationSucceeded(result)
      // 인증 성공 시 행동    
   }

   override fun onAuthenticationError(errorCode: Int, errString: CharSequence) {
      super.onAuthenticationError(errorCode, errString)
      // 인증 중 에러 발생 시 행동
      // 어떤 에러가 발생했는지 알려준다.
   }

```
- `onAuthenticationFailed()`도 override 하여 사용할 수 있지만 실패 시 UI 갱신과 재시도를 알아서 처리해주기 때문에 굳이 구현하지 않았다.


이제 아까 만든 `BiometricPrompt.PromptInfo`와 `BiometricPrompt.AuthenticationCallback`을 넣어서 `authenticate`를 시도하면 지문 인증을 시도한다.
나머지는 알아서 해준다! 

```kotlin
 private val biometricPrompt: BiometricPrompt = BiometricPrompt(activity, authenticationCallback)
 biometricPrompt.authenticate(promptInfo)
```

![지문인증_31](https://user-images.githubusercontent.com/69582122/203839390-74b7a813-7613-489a-976f-101eb4c37224.gif)


---

### 사실 FingerprintManager를 따로 구현하지 않아도 됐었다.

위의 모든 구현을 하고 나서 알게된 충격적인 사실이었다. 사실, BiometricManager 안에서 API 28 이하에서는 FingerprintManagerCompat로 대응하도록 코드가 짜여있다...~!


>  On devices running Android 10 (API 29) and above, this will query the framework's version of android.hardware.biometrics.BiometricManager. On Android 9.0 (API 28) and prior versions, this will query androidx.core.hardware.fingerprint.FingerprintManagerCompat

```kotlin

   @Nullable
   androidx.core.hardware.fingerprint.FingerprintManagerCompat getFingerprintManager();   

   ...

   @Override
   @Nullable
   public androidx.core.hardware.fingerprint.FingerprintManagerCompat getFingerprintManager() {
      return androidx.core.hardware.fingerprint.FingerprintManagerCompat.from(mContext);
   }

```
이런 식의 코드가... 잔뜩...

**Q. 구현할 때 이것도 안 알아보고 구현했나요?**

A. 전 억울해요.. 

왜냐면... API 23 ~ 28 기기에서 `BiometricManager`로 구현할 때 아래 코드를 뱉었다니까요?!

```
    /**
     * The user can't authenticate because the specified options are incompatible with the current
     * Android version.
     */
    public static final int BIOMETRIC_ERROR_UNSUPPORTED = -2;

```
➡ 이걸 보고 안 되는구나! 하고 직접 deprecated 된 FingerprintManager를 무덤에서 꺼내와서 귀찮은 구현을 했습니다. _deprecated 될 만 했음_

**Q. 된다는데 왜 님은 안 됐나요?**

A. 알고보니 딱 한 부분 놓친 부분이 있었습니다. 

![지문인증-청천벽력](https://user-images.githubusercontent.com/69582122/203839574-c979e6e6-df59-4d6f-b650-18c9810eaadd.png)

`biometricManager.canAuthenticate(BiometricManager.Authenticators.BIOMETRIC_STRONG or BiometricManager.Authenticators.DEVICE_CREDENTIAL)`

장치에 PIN, 패턴 등의 보안 장치가 걸려 있는지에 대한 `BiometricManager.Authenticators.DEVICE_CREDENTIAL`가 API 29 아래로 지원을 하지 않았던 것이었습니다. 그러니까.. 지문 인증을 사용 못하는 것이 아니라 사용 가능 여부를 검사할 때가 문제였던 겁니다. 


```kotlin
val biometricAvailable = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
      biometricManager.canAuthenticate(BiometricManager.Authenticators.BIOMETRIC_STRONG or BiometricManager.Authenticators.DEVICE_CREDENTIAL)
   } else {
      biometricManager.canAuthenticate(BiometricManager.Authenticators.BIOMETRIC_WEAK)
   }

```

이것을 위처럼 버전 별로 분기를 나눠주면 따로 FingerprintManager로 구현할 필요가 없습니다. 
심지어 **Custom BottomSheetDialog도 따로 만들지 않아도 BiometricPrompt로 UI가 자동생성 됩니다.** 
귀찮은 에러별 대응도 알아서 해줍니다.

#### 오늘의 교훈
> 내부 구현에는 답이 있다.

삽질을 무진장 많이 했지만... 삽질 중 만들었던 `Cipher` 관련 코드를 PIN 암호화에서 재사용할 수 있었습니다. 나름의 수확이 있었기에.. 헛되지 않은.. 삽질.. 이었다고.. 생각하지만 거의 3일의 노력이 너무 아까운데 어쩌죠? 😂

</div>
</details>


<details>
<summary>🕵️‍♀️ 양탐정의 viewModelScope.launch 살인사건 수사일지</summary>
<div markdown="1">

## 🕵️‍♀️ 양탐정의 viewModelScope.launch 살인사건 수사일지

### 사건 개요

PIN 인증을 하는 PinDialog. 첫번째 인증 이후에 인증 완료가 되지 않는 현상 발생

https://user-images.githubusercontent.com/69582122/204814435-5bd3871c-1f3e-4f38-960c-1301bd7cfd3b.mp4

6번째 핀이 입력되면 `gotoNextStep()` 이 호출됨
`gotoNextStep()`은 호출 되는데 그 속 viewModelScope가 launch가 안 됨



```kotlin
override fun goNextStep() {
    viewModelScope.launch {
        if (getCorrespondWithPinUseCase(pinString.value)) {
            _pinMode.value = PinSettingType.COMPLETE
        } else {
            _pinMode.value = PinSettingType.WRONG
        }
        delay(1000L)
        _pinString.value = ""
        _pinMode.value = PinSettingType.CONFIRM
    }
}
```

아래와 같이 로그를 찍어보았다.

**`viewModelScope.launch` 이 숨진 채 발견되었다.**


```kotlin
override fun goNextStep() {
    Timber.tag("WHY").d("PinDialogViewModel: goNextStep 호출 ${pinString.value} ${pinMode.value}")
    Timber.tag("WHY").d("PinDialogViewModel: viewModelScope.launch{} ${viewModelScope.launch{}}")
    viewModelScope.launch {
        Timber.tag("WHY").d("PinDialogViewModel: 여기")
        if (getCorrespondWithPinUseCase(pinString.value)) {
            _pinMode.value = PinSettingType.COMPLETE
        } else {
            _pinMode.value = PinSettingType.WRONG
        }
        delay(1000L)
        _pinString.value = ""
        _pinMode.value = PinSettingType.CONFIRM
    }
}
```

![생명주기](https://user-images.githubusercontent.com/69582122/204814567-83e72516-20f8-43e3-b6f9-79dbb85a3bd4.png)


주목할 점이 두가지 있다

- 같은 ViewModel 객체이다
- 처음 job은 Completed, 나중 job은 Canceled

---

### 일단 문제의 시발점인 ViewModel.viewModelScope부터

```kotlin 

private const val JOB_KEY = "androidx.lifecycle.ViewModelCoroutineScope.JOB_KEY"

public val ViewModel.viewModelScope: CoroutineScope
    get() {
        val scope: CoroutineScope? = this.getTag(JOB_KEY)
        if (scope != null) {
            return scope
        }
        return setTagIfAbsent(
            JOB_KEY,
            CloseableCoroutineScope(SupervisorJob() + Dispatchers.Main.immediate)
        )
    }

internal class CloseableCoroutineScope(context: CoroutineContext) : Closeable, CoroutineScope {
    override val coroutineContext: CoroutineContext = context

    override fun close() {
        coroutineContext.cancel()
    }
}
```

🕵️‍♀️ **양탐정의 코멘트**

- JOB_KEY 로 CoroutineScope 을 찾아온다. 아마 getTag 안에는 JOB_KEY로 CoroutineScope를 찾아오는 코드가 있겠지.
- CoroutineScope가 존재하지 않으면 setTagIfAbsent가 실행되는군. 없으니까 CoroutineScope를 만들고, JOB_KEY로 저장하는 코드가 있겠지


**검증**

> getTag 안에는 JOB_KEY로 CoroutineScope를 찾아오는 코드가 있겠지.

```java
<T> T getTag(String key) {
    if (mBagOfTags == null) {
        return null;
    }
    synchronized (mBagOfTags) {
        return (T) mBagOfTags.get(key);
    }
}
```

> setTagIfAbsent가 실행되는군. 없으니까 CoroutineScope를 만들고, JOB_KEY로 저장하는 코드가 있겠지
```java
<T> T setTagIfAbsent(String key, T newValue) {
    T previous;
    synchronized (mBagOfTags) {
        previous = (T) mBagOfTags.get(key);
        if (previous == null) {
            mBagOfTags.put(key, newValue);
        }
    }
    T result = previous == null ? newValue : previous;
    if (mCleared) {
        // It is possible that we'll call close() multiple times on the same object, but
        // Closeable interface requires close method to be idempotent:
        // "if the stream is already closed then invoking this method has no effect." (c)
        closeWithRuntimeException(result);
    }
    return result;
}

```

🔍 viewModelScope 생성 시 mBagOfTags 에 CloseableCoroutineScope 를 저장하고 return 해주고 있다.

🕵️‍♀️ **양탐정의 물음표**

mBagOfTags 말이야.. 일단 CloseableCoroutineScope 은 저장되고 있는 것은 확인했어.

CloseableCoroutineScope만 저장하는 건 아니니까 Object 형 인거겠지? 다른 값으로 뭐가 또 들어갈까?



### ViewModel이 clear될 땐 무슨 일이 벌어지는가?

🕵️‍♀️ **양탐정의 사건 추적**

ViewModel이 clear 된 이후에 문제가 발생하니까 이젠 clear를 뜯어봐야겠어


```java
@MainThread
final void clear() {
    mCleared = true;
    // Since clear() is final, this method is still called on mock objects
    // and in those cases, mBagOfTags is null. It'll always be empty though
    // because setTagIfAbsent and getTag are not final so we can skip
    // clearing it
    if (mBagOfTags != null) {
        synchronized (mBagOfTags) {
            for (Object value : mBagOfTags.values()) {
                // see comment for the similar call in setTagIfAbsent
                closeWithRuntimeException(value);
            }
        }
    }
    // We need the same null check here
    if (mCloseables != null) {
        synchronized (mCloseables) {
            for (Closeable closeable : mCloseables) {
                closeWithRuntimeException(closeable);
            }
        }
    }
    onCleared();
}

```

🕵️‍♀️ **양탐정의 코멘트**
- mCleared 는 이 ViewModel이 clear 되었다는 flag같아. setTagIfAbsent 에서도 사용하고 있었어. 
- mBagOfTags 를 for로 순회하고 있어! closeWithRuntimeException 의 동작을 살펴볼 필요가 있겠어.
- mCloseables 는 또 뭐지? 처음 보는 녀석인데?... 는 ViewModel의 필드에 있던 녀석이다 
    - `private final Set<Closeable> mCloseables = new LinkedHashSet<>();` 
    - 일단 뭔지 잘 모르겠으니 넘기자

**검증**

> closeWithRuntimeException 의 동작을 살펴볼 필요가 있겠어.

```java
private static void closeWithRuntimeException(Object obj) {
    if (obj instanceof Closeable) {
        try {
            ((Closeable) obj).close();
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }
}
```

🔍 예상대로 뭔가 `close` 하고 있어!! 이 `close`는 `Closeable`의 것이야. 


```java
public interface Closeable extends AutoCloseable {
    public void close() throws IOException;
}
```

🕵️‍♀️ *"... 우리 어디서 본 적 없니?"*

```kotlin 

private const val JOB_KEY = "androidx.lifecycle.ViewModelCoroutineScope.JOB_KEY"

public val ViewModel.viewModelScope: CoroutineScope
    get() {
        val scope: CoroutineScope? = this.getTag(JOB_KEY)
        if (scope != null) {
            return scope
        }
        return setTagIfAbsent(
            JOB_KEY,
            CloseableCoroutineScope(SupervisorJob() + Dispatchers.Main.immediate)
        )
    }

internal class CloseableCoroutineScope(context: CoroutineContext) : Closeable, CoroutineScope {
    override val coroutineContext: CoroutineContext = context

    override fun close() {
        coroutineContext.cancel()
    }
}
```

🕵️‍♀️ **양탐정의 코멘트**
- CloseableCoroutineScope 은 Closeable를 구현하고 있고, close에서는 `coroutineContext.cancel()`를 호출하고 있어!
- `coroutineContext.cancel()`를 확인하니 `Job`을 cancel하고 있는 것을 확인했어!

```
public fun CoroutineContext.cancel(cause: CancellationException? = null) {
    this[Job]?.cancel(cause)
}
```

🕵️‍♀️ 이제 다시 ViewModel의 clear로 돌아가보자.

```java
@MainThread
final void clear() {
    mCleared = true;
    // Since clear() is final, this method is still called on mock objects
    // and in those cases, mBagOfTags is null. It'll always be empty though
    // because setTagIfAbsent and getTag are not final so we can skip
    // clearing it
    if (mBagOfTags != null) {
        synchronized (mBagOfTags) {
            for (Object value : mBagOfTags.values()) {
                // see comment for the similar call in setTagIfAbsent
                closeWithRuntimeException(value);
            }
        }
    }
    // We need the same null check here
    if (mCloseables != null) {
        synchronized (mCloseables) {
            for (Closeable closeable : mCloseables) {
                closeWithRuntimeException(closeable);
            }
        }
    }
    onCleared();
}
```

💡 clear이 실행되면 ViewModel이 가지고 있는 CloseableCoroutineScope를 close 하고 난 뒤 onCleared()를 호출하고 있다!


### 중간 정리


![생명주기](https://user-images.githubusercontent.com/69582122/204814686-542a21da-b1e1-4de6-bddd-f7eeaee48ff5.png)


1. 처음으로 `ViewModel.viewModelScope`에 접근한 순간 `ViewModel` 속 `mBagOfTags`에 `CloseableCoroutineScope`인 `viewModelScope`가 등록된다. 
2. 첫 인증 후 `Dialog(Fragment)`가 Destroy 되면서 `ViewModel`도 `clear`된다.
3. `clear`하여 `viewModelScope`가 `cancel` 되었다.
4. 우리가 다시 만난 `ViewModel` 속 `viewModelScope`는... 이미 Cancel 되어 차갑게 식어 있었다.... 

🕵️‍♀️ **양탐정의 의문**

*다시 ViewModel을 꺼내올 때, 어떻게 꺼내지길래 똑같은 ViewModel이 그대로 돌아오는거지?*

*사건은 다른 국면을 맞이하게 되는데...*

### ViewModel은 onCleared가 호출되고 나서 어떻게 다시 돌아오는가?

ViewModel을 아래와 같이 가져오고 있다. 

```kotlin
class PinDialog(private val authCallback: AuthCallback) : BottomSheetDialogFragment(R.layout.fragment_pin) {

    private val binding: FragmentPinBinding by viewBindings()
    private val viewModel: PinDialogViewModel by viewModels()
```

```kotlin
@MainThread
public inline fun <reified VM : ViewModel> Fragment.viewModels(
    noinline ownerProducer: () -> ViewModelStoreOwner = { this },
    noinline extrasProducer: (() -> CreationExtras)? = null,
    noinline factoryProducer: (() -> Factory)? = null
): Lazy<VM> {
    val owner by lazy(LazyThreadSafetyMode.NONE) { ownerProducer() }
    return createViewModelLazy(
        VM::class,
        { owner.viewModelStore },
        {
            extrasProducer?.invoke()
            ?: (owner as? HasDefaultViewModelProviderFactory)?.defaultViewModelCreationExtras
            ?: CreationExtras.Empty
        },
        factoryProducer ?: {
            (owner as? HasDefaultViewModelProviderFactory)?.defaultViewModelProviderFactory
                ?: defaultViewModelProviderFactory
        })
}
...
```
🕵️‍♀️ **양탐정의 코멘트**

😨 조금 난해하네... 천천히 뜯어보자
- 최종적으로 return 되는 값은 `createViewModelLazy()`의 return 값이야.. 내 눈은 속일 수 없어
- owner 는 ViewModelStoreOwner 이다. 
- `owner.viewModelStore` 로 `ViewModelStore`을 가져오고 있어. ViewModelStore의 내부를 확인해야할 필요가 있겠군.
- 일단  `createViewModelLazy()`를 살피는게 우선이겠군. 

```kotlin
@MainThread
public fun <VM : ViewModel> Fragment.createViewModelLazy(
    viewModelClass: KClass<VM>,
    storeProducer: () -> ViewModelStore,
    extrasProducer: () -> CreationExtras = { defaultViewModelCreationExtras },
    factoryProducer: (() -> Factory)? = null

): Lazy<VM> {
    val factoryPromise = factoryProducer ?: {
        defaultViewModelProviderFactory
    }
    return ViewModelLazy(viewModelClass, storeProducer, factoryPromise, extrasProducer)
}
```

- 이러쿵 저러쿵해서 결론은 `ViewModelLazy`라는 객체를 반환하는군.

```kotlin
public class ViewModelLazy<VM : ViewModel> @JvmOverloads constructor(
    private val viewModelClass: KClass<VM>,
    private val storeProducer: () -> ViewModelStore,
    private val factoryProducer: () -> ViewModelProvider.Factory,
    private val extrasProducer: () -> CreationExtras = { CreationExtras.Empty }
) : Lazy<VM> {
    private var cached: VM? = null

    override val value: VM
        get() {
            val viewModel = cached
            return if (viewModel == null) {
                val factory = factoryProducer()
                val store = storeProducer()
                ViewModelProvider(
                    store,
                    factory,
                    extrasProducer()
                ).get(viewModelClass.java).also {
                    cached = it
                }
            } else {
                viewModel
            }
        }

    override fun isInitialized(): Boolean = cached != null
}
```
- `cached`에 캐싱이 되어 있으면 그 ViewModel를 return 하는군.
- 캐싱이 되어 있지 않으면 `ViewModelProvider`에게서 ViewModel을 가져오고 캐싱을 하는군.

🕵️‍♀️ **양탐정의 추측**

두 가지 가정을 할 수 있겠어.

첫번째 가정은 다시 만난 ViewModel은 cached에 캐싱 되어 있던 녀석이었던 거야. 하지만 ViewModelLazy라는 객체가 계속 유지되고 있었다는 전제가 필요해. 
두번째 가정은 ViewModelProvider 내에서 어찌저찌 ViewModel을 잘 가지고 있다가 돌려준거야. 자세한 내막은 잘 모르겠지만.. 

➡ 일단 ViewModelProvider.get을 둘러보자

```kotlin
    @MainThread
    public open operator fun <T : ViewModel> get(modelClass: Class<T>): T {
        val canonicalName = modelClass.canonicalName
            ?: throw IllegalArgumentException("Local and anonymous classes can not be ViewModels")
        return get("$DEFAULT_KEY:$canonicalName", modelClass)
    }

    @Suppress("UNCHECKED_CAST")
    @MainThread
    public open operator fun <T : ViewModel> get(key: String, modelClass: Class<T>): T {
        val viewModel = store[key]
        if (modelClass.isInstance(viewModel)) {
            (factory as? OnRequeryFactory)?.onRequery(viewModel)
            return viewModel as T
        } else {
            @Suppress("ControlFlowWithEmptyBody")
            if (viewModel != null) {
                // TODO: log a warning.
            }
        }
        val extras = MutableCreationExtras(defaultCreationExtras)
        extras[VIEW_MODEL_KEY] = key
        // AGP has some desugaring issues associated with compileOnly dependencies so we need to
        // fall back to the other create method to keep from crashing.
        return try {
            factory.create(modelClass, extras)
        } catch (e: AbstractMethodError) {
            factory.create(modelClass)
        }.also { store.put(key, it) }
    }
```

🕵️‍♀️ **양탐정의 코멘트**
- get 하려는 클래스의 이름으로 객체를 찾고 있어.
- store은 ViewModelStore이야. ViewModelStore 에서 key인 클래스의 이름으로 찾아오고 있어.
- 복잡한 사정은 모르겠지만 주석을 읽어보니 
> Returns an existing ViewModel or creates a new one in the scope (usually, a fragment or an activity), associated with this ViewModelProvider.
- 스코프에 존재하는 ViewModel을 가져오거나 새로 만들고 있다.
    - 존재하는 경우에는 ViewModelStore에서 가져온다
    - 존재하지 않는 경우에는 `Factory`를 통해 생성한다. 
        - `public fun <T : ViewModel> create(modelClass: Class<T>, extras: CreationExtras): T =
            create(modelClass)` 


```java
public class ViewModelStore {

    private final HashMap<String, ViewModel> mMap = new HashMap<>();

    final void put(String key, ViewModel viewModel) {
        ViewModel oldViewModel = mMap.put(key, viewModel);
        if (oldViewModel != null) {
            oldViewModel.onCleared();
        }
    }

    final ViewModel get(String key) {
        return mMap.get(key);
    }

    Set<String> keys() {
        return new HashSet<>(mMap.keySet());
    }

    /**
     *  Clears internal storage and notifies ViewModels that they are no longer used.
     */
    public final void clear() {
        for (ViewModel vm : mMap.values()) {
            vm.clear();
        }
        mMap.clear();
    }
}
```

🕵️‍♀️ **양탐정의 추측**
- ViewModelStore 가 유지되는 기간을 알기만 하면.. 의문은 풀린다! 
- ViewModelStore는.. 누가 갖고 있지?


### ViewModelStore의 소유주와 알리바이를 찾아서

ViewModelStore는 ViewModelStoreOwner가 가지고 있다. (직관적이네)

```java
/**
 * A scope that owns {@link ViewModelStore}.
 * <p>
 * A responsibility of an implementation of this interface is to retain owned ViewModelStore
 * during the configuration changes and call {@link ViewModelStore#clear()}, when this scope is
 * going to be destroyed.
 *
 * @see ViewTreeViewModelStoreOwner
 */
@SuppressWarnings("WeakerAccess")
public interface ViewModelStoreOwner {
    /**
     * Returns owned {@link ViewModelStore}
     *
     * @return a {@code ViewModelStore}
     */
    @NonNull
    ViewModelStore getViewModelStore();
}

```

🕵️‍♀️ **양탐정의 추리**

- ViewModelStoreOwner를 구현하는 녀석의 생명주기가 곧 ViewModelStoreOwner의 생명주기다!! 
- 수상한 녀석들이 잔뜩 있다. `ComponentActivity`, `Fragment`... 

![ViewModelStoreOwner](https://user-images.githubusercontent.com/69582122/204814784-0d298ec4-450e-4146-94ce-a7c0336acf05.png)


```java
public class ComponentActivity extends androidx.core.app.ComponentActivity implements
        ...,
        ...,
        ViewModelStoreOwner,
        ...,
        ...,
        ...,
        ...,
        ...,
        ...,
        ...,
        ...,
        ...,
        ...,
        ..., {

    @NonNull
    @Override
    public ViewModelStore getViewModelStore() {
        if (getApplication() == null) {
            throw new IllegalStateException("Your activity is not yet attached to the "
                    + "Application instance. You can't request ViewModel before onCreate call.");
        }
        ensureViewModelStore();
        return mViewModelStore;
    }
```

🕵️‍♀️ *이제 거의 다 왔다! ....................... 어?!*

```kotlin
@AndroidEntryPoint
class PinDialog(private val authCallback: AuthCallback) : BottomSheetDialogFragment(R.layout.fragment_pin) {

    private val binding: FragmentPinBinding by viewBindings()
    private val viewModel: PinDialogViewModel by viewModels()
```

- 지금까지의 추리에 따르면 PinDialogViewModel가 viewModels가 아니라 activityViewModels로 activity에 귀속되어 있는 것으로 의심되었는데....  Fragment의 생명주기에 따른다?! 
- 그러면 이 PinDialog 라는 Fragment가 생성될때마다 새로운 viewModel이 생겨야 하는데... 왜.. 이러지..?


### 범인은 바로... 나?!!!

🕵️‍♀️ *기억을 되짚어보니.. 먼 옛날.. 쓴 코드가 생각나...*

```kotlin
    private fun authPin(supportFragmentManager: FragmentManager, authCallback: AuthCallback) {
        if (::pinDialog.isInitialized.not()) {
            pinDialog = PinDialog(authCallback)
        }
        pinDialog.show(supportFragmentManager, PIN_TAG)
    }
```

🕵️‍♀️ *Fragment를 하나 생성해서 재활용하고 있었네....*

➡ Fragment의 생명주기에 따른 ViewModelStore에 PinViewModel이 존재하고... 

➡ 같은 Fragment이니까.. 당연히 같은 ViewModel을 가져온 채로 살아 있다가...

➡ Fragment 가 Detach 될 때 ViewModel은 clear가 되고, viewModelScope는 cancel 되었다.

➡ 다시 꺼내서 viewModelScope를 애타게 불러봐도 이미 싸늘한 cancel 상태였다. 

➡ 그래서 viewModelScope.launch 속 코드는 실행되지 않았다! 

### 다시 일상생활로 돌아가다

```kotlin
    private fun authPin(supportFragmentManager: FragmentManager, authCallback: AuthCallback) {
       PinDialog(authCallback).show(supportFragmentManager, PIN_TAG)
    }
```

호출할 때마다 새로운 Dialog를 만들어 주는 것으로 해당 문제를 해결했다. 근본적인 문제는...
https://developer.android.com/topic/libraries/architecture/viewmodel

재사용 가능한 UI 구성요소의 홀더로 ViewModel을 사용하지 말라는 문구가 공식문서에 떡하니 있었다.
**하나에!** *문서를!* **둘에!** *잘읽자!* ***악!!***


</div>
</details>

<details>
<summary> 🔑 쉿! Chiper와 KeyStore </summary>
<div markdown="1">

## KeyStore

[https://developer.android.com/training/articles/keystore?hl=ko](https://developer.android.com/training/articles/keystore?hl=ko)

- 앱 서명에 사용하는 `Android KeyStore Service`와는 다른 `KeyStore`입니다!!
- 암호화 키를 컨테이너에 저장. 컨테이너에 저장된 정보를 사용자가 직접 추출하거나 열어볼 수 없고 시스템 측에서만 접근 가능
- 앱 삭제 시 키도 함께 삭제, APK를 까서 접근도 불가
- Android M (API 23) 이상부터 사용 가능

**PIN번호를 암호화, 복호화하는 비밀키를 KeyStore에 저장해서 안전하게 보호하자!**

## Cipher로 암호화 & 복호화

### 요약

1. 비밀키 획득
2. 용도에 맞게 Cipher 생성 및 init
3. `doFinal`로 암호화/복호화

---

## 1. 비밀키 획득

비밀키가 없으면? KeyGenerator를 이용해 비밀키를 만들어 Keystore에 저장!

이미 비밀키를 만들었다면? KeyStore에서 가져와서 사용!

KeyStore에서 별칭 String을 기준으로 key를 구별한다.

```kotlin
    private fun getKey(keyName: String): Key {
        if (keyStore.isKeyEntry(keyName).not()) {
            createKey(keyName)
        }
        return keyStore.getKey(keyName, null)
    }

```

키가 없다면 아래와 같이 생성하고 있습니다.

```kotlin
    private fun createKey(keyName: String) {
        val keyGenerator = KeyGenerator.getInstance(KEY_ALGORITHM, KEYSTORE_NAME)
        val keyGenParameterSpec = when (keyName) {
            KEY_NAME_FINGERPRINT -> {
                KeyGenParameterSpec.Builder(
                    KEY_NAME_FINGERPRINT,
                    KeyProperties.PURPOSE_ENCRYPT
                ).setBlockModes(BLOCK_MODE)
                    .setEncryptionPaddings(ENCRYPTION_PADDING)
                    .setUserAuthenticationRequired(false)
                    .build()
            }
            KEY_NAME_PIN -> {
                KeyGenParameterSpec.Builder(
                    KEY_NAME_PIN,
                    KeyProperties.PURPOSE_ENCRYPT or KeyProperties.PURPOSE_DECRYPT
                ).setBlockModes(BLOCK_MODE)
                    .setEncryptionPaddings(ENCRYPTION_PADDING)
                    .setDigests(KeyProperties.DIGEST_SHA256)
                    .setUserAuthenticationRequired(false)
                    .build()
            }
            else -> return
        }
        keyGenerator.init(keyGenParameterSpec)
        keyGenerator.generateKey()
    }

```

- PIN과 Fingerprint 2가지 곳에서 key가 필요(했었음)해서 구별해서 생성하도록
- 암호화/복호화를 해야하는 PIN은 `PURPOSE_ENCRYPT`와 `PURPOSE_DECRYPT` 속성을 모두 가지도록 설정
- BlockMode, Padding 등의 옵션을 설정. 자세한 설명은 아래에서 이어집니다.

## 2. Cipher

- javax.crypto.Cipher에 포함된 클래스
- Cipher로 손쉽게 암호화, 복호화할 수 있다.
- 지원 알고리즘
    - AES, DES, Blowfish, DESede, DSA, RC2, PBE 등…
- 알고리즘 모드
    - None, CBC(Cipher Block Chaining), CFB(Cipher Feedback), CTR(Counter) 등…
- Cipher에서 지원하는 알고리즘 패딩
    - NoPadding, PKCS5Padding, PKCS7Padding 등…

위 3개를 조합해서 Cipher 인스턴스를 생성

**CBC 또는 GCM 모드에서 256비트 키를 갖는 AES 방식**이 권장 알고리즘이라고 해서

`Cipher.getInstance("AES/CBC/PKCS7Padding")` 를 사용하기로 했다.

```kotlin
// const로 관리
private const val KEY_ALGORITHM = KeyProperties.KEY_ALGORITHM_AES
private const val BLOCK_MODE = KeyProperties.BLOCK_MODE_CBC
private const val ENCRYPTION_PADDING = KeyProperties.ENCRYPTION_PADDING_PKCS7
private const val TRANSFORMATION = "$KEY_ALGORITHM/$BLOCK_MODE/$ENCRYPTION_PADDING"
Cipher.getInstance(TRANSFORMATION)
```

## 3. 암호화/복호화

```kotlin
val pin = "258025"
val cipher = Cipher.getInstance(TRANSFORMATION)

// 암호화
cipher.init(Cipher.ENCRYPT_MODE, secretKey)
val encrypted = cipher.doFinal(pin.toByteArray(Charsets.UTF_8))
val iv = cipher.iv

// 복호화
cipher.init(Cipher.DECRYPT_MODE, secretKey, IvParameterSpec(iv))
val decrypted = cipher.doFinal(encrypted)
println(decrypted)

>>> ���Z��H�_	���
```

- secretKey를 가지고 용도에 맞게 cipher를 init합니다. (Cipher.ENCRYPT_MODE/Cipher.ENCRYPT_MODE)
- `doFianl`로 암호화/복호화할 수 있습니다.
- 암호화를 하면 `cipher.iv`라는 값이 튀어나오는데, 따로 지정하지 않아 랜덤값이 생성됩니다.
- 복호화를 할 땐 암호화할 때 튀어나왔던 저 `cipher.iv`가 필요합니다.
- `cipher.iv`를 지정한다면 무.조.건 16bit 여야만 합니다.

---

## 암호화는 했는데... AES가 뭔지는 알아야겠지? 🤔

## AES

- Advanced Encryption Standard
- 대칭키 알고리즘: 암호화와 복호화 과정에서 동일한 키를 사용한다.
- AES-128, AES-192, AES-256 (뒤에 붙은 숫자는 키의 길이. bit)

## CBC

![https://user-images.githubusercontent.com/69582122/206920488-c55ee34d-b5fe-4800-82aa-8c01f363b1a7.png](https://user-images.githubusercontent.com/69582122/206920488-c55ee34d-b5fe-4800-82aa-8c01f363b1a7.png)

- AES는 128비트의 고정된 블록 단위로 암호화를 수행한다 (Cipher Block Chaining)
- 이전에 암호화 했던 블록과 XOR 연산을 하며 암호화 수행
-> 첫번째로 암호화되는 블록은 XOR 할 대상이 없다
-> 이때 쓰이는 것이 IV (Initailiztion Vector).
- 128비트 단위로 수행되기 때문에 IV도 128비트, 곧 16바이트여야만 했던 이유가 이것이다.
- 128비트보다 작은 블록이 생길 경우 지정한 패딩 방식에 따라 값을 채워서 암호화 한다. 우리가 지정한 `PKCS7Padding` 이 여기에 해당한다.
    - 일단.. 여기까지 알아보도록 하자...

</div>
</details>

<details>
<summary> 👷🏻 WorkManager 알림과 위젯을 사용해보자! </summary>
<div markdown="1">


[이지훈](https://github.com/lee-ji-hoon)과 공동으로 작성한 내용입니다.

### 역할 분담

양수진: 알림

이지훈: 위젯

## **WorkerManager가 필요했던 이유**

---

**만료 임박 기프티콘 알림**

- 매일 Room에 저장된 기프티콘 중 만료일까지 3일, 7일, 14일 남은 기프티콘 알림을 보낸다.
- 알림은 각 기프티콘 단위로 보내진다. 
    - ex) 아메리카노 T 기프티콘의 만료일이 3일 남았습니다!
- 알림을 누르면 Pending Intent로 해당 기프티콘의 상세 액티비티를 보여준다.

**위치 기반 기프티콘 추천 위젯**

- 현재 위치를 기반으로 유저에게 기프티콘을 추천해야 한다.
- 위치를 계속 collect 할 필요는 없어 보이고 특정 시간 마다 업데이트가 됐으면 좋겠다.

매일 알림과 위젯을 사용할 때, 꼭 특정 시간대에 정확할 필요는 없었다. 조금 지연되어도 상관 없다.
어쨌든 꾸준히 내가 작업을 요청한 것들이 처리하기만 하면 됐다.

### 아래와 같은 선택지에서 우리팀에 맞는 것을 선택할 수 있었다!

**백그라운드 작업 분류 *(*공식 문서 피셜*)***

- Immediate: 즉시 시작하고 완료되어야 하는 작업. 신속해야 함
- Long Running: 처리하는 데 오래 걸릴 수 있는 작업. (10분 이상일 수 있음)
- Deferrable: 나중에 시작하며 주기적으로 실행될 수 있는 예약된 작업

**지속성**

- Persistent work: 앱 혹은 기기가 재시작 되었을 때에도 반복적으로 실행된다.
- Impersistent work: 프로세스가 끝나면 지속되지 않는다.

<aside>
💡 **우리의 알림 기능은 Persistent한 Deferrable 작업이다. 고로 Deferrable한 작업에 추천되는 WorkManager를 사용하기로 결정했다.**

</aside>

## WorkManager

---

### WorkManager란?

- 개발자를 대신해서 비동기로 백그라운드 작업을 처리한다.
- 앱이 종료되거나 기기가 다시 시작돼도 안정적으로 실행이 되는 지연 가능한 비동기 작업을 처리하는데 적합하다!

**그럼 여기서 우리가 취할 수 있는 WorkManager의 장점은**

- 반복적으로 실행할 작업을 예약할 수 있다.
- 내부적으로 SQLite DB에 저장되어 기기를 재부팅해도 작업이 유지되고, 다시 예약되도록 보장된다.
- 절전 기능을 사용하여 배터리 소모 걱정 없다!
- 작업이 실패해도 유연하게 재시도를 한다.
- 코루틴과 연결할 수 있는 유연성이 있다. 단, 상호 배타적인 것은 아니고.. WorkManager를 통해 예약된 작업 내에서 코루틴 사용이 가능하다.

### 흐름

1. Worker 클래스를 정의하여 `doWork()` 메서드를 override 한다.
2. WorkRequest에 제약 조건, 입력 데이터를 할당한다.
    - `OneTimeWorkRequest`
    - `PeriodicWorkRequest`
3. WorkRequest로 WorkManager에 `enqueue`하여 작업을 예약한다.

### Worker

- 백그라운드에서 처리하고 싶은 작업을 정의하기 위해서 사용하는 추상 클래스이다.
- doWork()
    - WorkManager에서 처리할 작업을 정의하며, WorkManager에서 제공하는 백그라운드 스레드에서 실행이 된다.
    - 작업을 완료하고 결과에 따라 Worker 클래스 내에 정의된 Result 값 중에 하나를 리턴해야만 한다.
        - Result.success() : 작업이 성공적으로 완료
        - Result.failure(): 작업이 실패로 완료
        - Result.retry(): 작업에 오류가 발생하여 재시도가 필요함

### WorkRequest

- 작업이 언제, 어떻게 처리될지를 정의합니다.
- 처리할 작업인 Work와 작업 반복 여부, 작업 실행 조건, 제약 사항 등 작업에 대한 정보가 담겨있다.
- onTimeWorkRequest : 반복하지 않고, 한번만 실행될 작업의 요청을 나타내는 클래스
- PeriodicWorkRequest : 여러번 실행할 작업의 요청을 나타내는 클래스

**WorkRequest 작업 제약 조건**

- NetworkType: 작업 실행에 필요한 네트워크 유형을 제한
- BatteryNotLow: 배터리가 부족하면 작업을 실행하지 않음
- RequiresCharging: 기기가 충전중일 때만 실행
- DeviceIdle: 기기가 유휴 상태일때만 실행.
- StorageNotLow: 기기 저장공간이 부족하지 않을 때만 실행

## WorkManager with Hilt

---

- Worker에서 다양한 작업을 수행시키다 보니 UseCase등이 주입되어야 할 때가 생겼다.
    - Room DB에서 특정 조건에 맞는 데이터 조회
    - 위치 정보를 가져와 활용하기
- Hilt로 삽입할 수 있음
    - 단, 추가 프로세서가 필요함

```groovy
dependencies {
    implementation("androidx.hilt:hilt-work:1.0.0")
    // When using Kotlin.
    kapt("androidx.hilt:hilt-compiler:1.0.0")
}
```

```kotlin
@HiltWorker
class NotificationWorker @AssistedInject constructor(
    @Assisted context: Context,
    @Assisted workerParams: WorkerParameters,
    private val notificationHelper: NotificationHelper,
    private val getGifticonsUseCase: GetGifticonsUseCase
) : CoroutineWorker(context, workerParams)
```

- Worker의 WorkerParamters 등을 의존성 주입하기 어렵다 *(왜인지는 알아보는 중)*
    - AssitedInject 로 동적인 파라미터들을 넣어주면 가능
- Worker 를 생성하기 위해서는 WorkManager의 configuration을 설정해야만 한다.
    - WorkManager의 Configuration에 set해준 HiltWorkerFactory에서 Worker가 생성된다고 한다.

```kotlin
@HiltAndroidApp
class BeepApplication : Application(), Configuration.Provider {

    @Inject
    lateinit var workerFactory: HiltWorkerFactory

    override fun getWorkManagerConfiguration() =
        Configuration.Builder()
            .setWorkerFactory(workerFactory)
            .build()
}
```

→ 이제 WorkManager를 Hilt를 통해 Custom Configuration 하게 되었다. 

→  Custom Configuration 가 동작하기 위해서는 WorkManager의 default provider가 동작하지 않도록 해야한다

→ AndroidManifest.xml 에서 아래와 같이 막아줄 수 있답니다. 

```groovy
<provider
    android:name="androidx.startup.InitializationProvider"
    android:authorities="${applicationId}.androidx-startup"
    android:exported="false"
    tools:node="merge">
    <meta-data
        android:name="androidx.work.WorkManagerInitializer"
        android:value="androidx.startup"
        tools:node="remove" />
</provider>
```

[[HiltWorker | Android Developers](https://developer.android.com/reference/androidx/hilt/work/HiltWorker)](https://developer.android.com/reference/androidx/hilt/work/HiltWorker)

[[WorkManager | Android Developers](https://developer.android.com/jetpack/androidx/releases/work#2.6.0-alpha01)](https://developer.android.com/jetpack/androidx/releases/work#2.6.0-alpha01)

### Worker에 주입하는게 아니라 WorkManager를 주입하고 싶다면?!

- `Initializer<WorkManager>` 를 구현하는 WorkManager Hilt Module을 설정하면 된다.
- 이젠 WorkManager를 ViewModel 등에 주입시킬 수 있다!


</div>
</details>

<details>
<summary> 🎀 애니메이션으로 삡에 숨결 불어넣기 </summary>
<div markdown="1">

## PIN 인증 애니메이션

---
![ezgif com-gif-maker (11)](https://user-images.githubusercontent.com/69582122/230571071-90743b83-ccf6-43a0-8693-d18106ff784f.gif){: width="40%" height="40%"}

![ezgif com-gif-maker (12)](https://user-images.githubusercontent.com/69582122/230571112-458e4e7b-cbcc-47fc-a740-1da09fc15340.gif){: width="40%" height="40%"}


직접 만든 PIN 인증 레이아웃

- 키패드를 누르는데 심심하다는 느낌을 많이 받았다
- 인증에 성공했는지, 실패했는지 잘 모르겠다

→ 애니메이션을 넣어 보완해보았다!

### 하지만… PIN Fragment의 코드가…

```kotlin
viewModel.pinMode.collect { mode ->
  when (mode) {
      PinSettingType.CONFIRM -> ...
      PinSettingType.WRONG -> {
         ...
          playWrongPinAnimation()
      }
      PinSettingType.COMPLETE -> {
          binding.ivCheck.apply {
              visibility = View.VISIBLE
              startAnimation(fadeUpAnimation)
          }
          ...
          ...
```

- PinSettingType.WRONG일 때 흔들리는 애니메이션 재생
- PinSettingType.COMPLETE일 때 체크 등장시키며 애니메이션 재생

```kotlin
private fun playWrongPinAnimation() {
        binding.ivPin0.startAnimation(shakeAnimation)
        binding.ivPin1.startAnimation(shakeAnimation)
        binding.ivPin2.startAnimation(shakeAnimation)
        binding.ivPin3.startAnimation(shakeAnimation)
        binding.ivPin4.startAnimation(shakeAnimation)
        binding.ivPin5.startAnimation(shakeAnimation)
    }
```

- view animation을 적용하려면.. view를 알아야겠지? 받아라 6개 view 동시 animation!!

### View의 코드를 예쁘게 줄여볼 수 없을까

- 똑같은 애니메이션을 적용해야 하는 뷰가 여러개면 코드가 반복된다
- 프로젝트 전체적으로 dataBinding을 사용하지만 view animation을 적용하기 위해 View에서 viewBinding 으로 쓰는 코드가 늘어났다.
- dataBinding으로 애니메이션을 컨트롤하면 참 예쁠텐데
    
    → 💡 BindingAdapter로 빼보자! 
    

### 애니메이션 코드를 BindAdapter로 눈에서 치워버리자

```kotlin
@BindingAdapter(value = ["animation", "animationCondition"], requireAll = false)
fun View.playAnimation(animation: Animation, condition: Boolean? = null) {
    if (condition != false) {
        startAnimation(animation)
    } else {
        clearAnimation()
    }
}

@BindingAdapter(value = ["animationId", "animationIdCondition"], requireAll = false)
fun View.playAnimationById(resId: Int?, condition: Boolean? = null) {
    resId ?: return

    if (condition != false) {
        startAnimation(AnimationUtils.loadAnimation(context, resId))
    } else {
        clearAnimation()
    }
}

@BindingAdapter(value = ["isAnimatedVisible", "visibleAnimation", "goneAnimation"], requireAll = false)
fun View.playVisibilityAnimation(visible: Boolean, visibleAnimation: Animation?, goneAnimation: Animation?) {
    if (visible) {
        visibility = View.VISIBLE
        visibleAnimation?.let { startAnimation(it) }
    } else {
        goneAnimation?.let { startAnimation(it) }
        visibility = View.GONE
    }
}
```

- 공통: condition에는 `condition="@{stateFlow == 상태.어떤상태}"` 으로 상태 변화에 따라 애니메이션을 재생
- playAnimation: condition이 true가 될 때마다 애니메이션 재생
- playAnimationById: `R.anim.애니메이션` 형식으로 애니메이션 재생
- playVisibilityAnimation: 애니메이션 재생과 함께 `visiblity` 변경

### 어떻게 써야할까

- 애니메이션이 생기는 족족 전부 바인딩 어댑터로 만들면.. 끝도 없을 것
- 이렇게 쓴다면 공통적으로 쓰일만한 애니메이션을 만들어 쓰면 참 좋겠다
    - ex) visibility 변경 시 애니메이션과 함께 변하는 경우

## 더 개선할 수는 없을까

---

- 애니메이션이 매~우 다양하다면 일일히 바인딩 어댑터로 만들수는 없고..
- 애니메이션과 조건을 따로따로 속성으로 달아줘야하고.. (`playVisibilityAnimation` 의 경우에는 3개까지 달아야할 수도 있다)
    - 사실상 만든 사람의 설명이 없으면 다른 팀원들이 사용하기 어렵다.

```xml
app:animation="@{@anim/anim_fadein_up}"
app:animationCondition="@{vm.pinMode == PinSettingType.COMPLETE}"
```

- 상태에 따라 수십개의 애니메이션을 바꾸어 출력해야 한다면?
- 조건이 여러개의 Flow와 연관되어 매우 복잡하다면?
    - xml에 `app:animationCondition="@{vm.pinMode == PinSettingType.COMPLETE && vm.pinMode2 == PinSettingType.COMPLETE && vm.pinMode3 == PinSettingType.COMPLETE}"` 이렇게 적을 수 밖에 없는 노릇이다.

![hmm](https://user-images.githubusercontent.com/69582122/230571180-6f3c69d9-2fdb-41f6-b4a2-fb60bb12e616.png){: width="100" height="100"}


*음….* 

*분산된 애니메이션 정보를 한데 모으면서*

*상태에 따라 휙휙 바뀌게 할 수는 없을까?*

![aha](https://user-images.githubusercontent.com/69582122/230571326-421d3ec8-0a54-4b4b-b473-a24d9ae6b6c0.png){: width="100" height="100"}

💡 *애니메이션 정보 자체를 StateFlow로 가지고 있으면 되는거 아냐??*

🔽기존에 프로젝트에 적용되어 있던 UiText를 애니메이션 버전으로 만들어보자!!

```kotlin
sealed class UIText {

    object Empty : UIText()

    data class DynamicString(val string: String) : UIText()

    class StringResource(
        @StringRes val resId: Int,
        vararg val args: Any
    ) : UIText()

    fun asString(context: Context): String {
        return when (this) {
            is DynamicString -> string
            is StringResource -> context.getString(resId, *args)
            is Empty -> ""
        }
    }
}
```

## StateFlow로 애니메이션 정보 관리하기

```kotlin
sealed class AnimInfo {

    object Empty : AnimInfo()

    data class DynamicAnim(val animation: Animation, val condition: Boolean) : AnimInfo()

    data class AnimResource(
        @AnimRes val resId: Int,
        val condition: Boolean
    ) : AnimInfo()
}
```

- Empty
    - StateFlow의 초기값으로 활용
    - 애니메이션을 재생하지 않는 상태
- DyanmicAnim
    - `Animation` 으로 애니메이션 재생
    - 코드 상에서도 `Animation` 객체를 만들어 사용할 수 있다.
- AnimResource
    - `R.anim.id` 와 같은 애니메이션 리소스 id로 애니메이션 재생

### 하나의 BindingAdapter로 대통합!

```kotlin
@BindingAdapter("animInfo")
fun View.playAnimationByAnimInfo(animInfo: AnimInfo?) {
    animInfo ?: return

    when (animInfo) {
        is AnimInfo.Empty -> return
        is AnimInfo.AnimResource -> {
            if (animInfo.condition) {
                startAnimation(AnimationUtils.loadAnimation(context, animInfo.resId))
            } else {
                clearAnimation()
            }
        }
        is AnimInfo.DynamicAnim -> {
            if (animInfo.condition) {
                startAnimation(animInfo.animation)
            } else {
                clearAnimation()
            }
        }
    }
}
```

- `AnimInfo` 에 따라 애니메이션을 재생하는 BindingAdapter
- xml에 애니메이션 정보를 분산시켜 적을 필요 없이 `app:animInfo="@{vm.animationStateFlow}"` 이런 식으로 `StateFlow<AnimInfo>` 를 달아주면 `AnimInfo` 내용에 따라 동작

 

```kotlin
val animationStateFlow = stateFlow.combine(visibleFlow) { condition, isVisible ->
        if (condition) {
            AnimInfo.AnimResource(R.anim.anim_fadein_up, isVisible)
        } else {
            AnimInfo.AnimResource(R.anim.anim_jump, isVisible)
        }
    }.stateIn(viewModelScope, SharingStarted.Eagerly, AnimInfo.Empty)
```

- 이런식으로 애니메이션의 조건과 관련된 flow들을 combine해서 조건에 따른 `AnimInfo` 를 가지도록 한다면…

→ 복잡한 조건을 XML에서 처리할 필요 없이 상태에 따라 애니메이션을 재생할 수 있다!

---

## 더 개선한다면?

지금은 xml 을 이용한 view animation만 대응하게 했지만, 다른 animation도 AnimInfo를 확장시키면 지원할 수 있을 것 같다. 차차 다양한 애니메이션을 적용하면서 확장시켜보자!
</div>
</details>

