암호화

## KeyStore

https://developer.android.com/training/articles/keystore?hl=ko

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

```
AES
Blowfish
DES
DESede(DES encrypt-decrypt-encrypt, 3DES, Triple-DES)
DiffieHellman
DSA
OAEP
PBEWith(digest)And(encryption) ->(digest: MD5, SHA256 등, encryption: DES, AES_128 등)
PBE
RC2
```

- 알고리즘 모드

```
None(없음)
CBC (Cipher Block Chaining)
CFB (Cipher Feedback), CFBx(x는 비트 수, ex) CFB8)
CTR (Counter)
CTS (Cipher Text Stealing)
ECB (Electric Codebook)
OFB (Output Feedback), OFBx
PCBC (Propagating Cipher Block Chaining)
```

- Cipher에서 지원하는 알고리즘 패딩의 종류

```
NoPadding(패딩 없음)
*ISO10126Padding
**OAEPPadding(Optimal Asymmetric Encryption Padding), OAEPWith(digest)And(mgf)Padding
PKCS1Padding(RSA 알고리즘과 같이 사용)
PKCS5Padding(패딩 크기 값을 갖는 바이트를 크기 만큼 반복해서 Padding)
SSL3Padding
```

위 3개를 조합해서 Cipher 인스턴스를 생성

```kotlin
Cipher.getInstance("AES/CBC/PCKS7Padding")

// const로 관리
private const val KEY_ALGORITHM = KeyProperties.KEY_ALGORITHM_AES
private const val BLOCK_MODE = KeyProperties.BLOCK_MODE_CBC
private const val ENCRYPTION_PADDING = KeyProperties.ENCRYPTION_PADDING_PKCS7
private const val TRANSFORMATION = "$KEY_ALGORITHM/$BLOCK_MODE/$ENCRYPTION_PADDING"
Cipher.getInstance(TRANSFORMATION)
```

CBC 또는 GCM 모드에서 256비트 키를 갖는 AES 이 권장 알고리즘이라고 하여 사용하기로 했다. 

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

>>> ���Z��H�_	���
```
- secretKey를 가지고 용도에 맞게 cipher를 init합니다.  (Cipher.ENCRYPT_MODE/Cipher.ENCRYPT_MODE)
- `doFianl`로 암호화/복호화할 수 있습니다.
- 암호화를 하면 `cipher.iv`라는 값이 튀어나오는데, 따로 지정하지 않아 랜덤값이 생성됩니다.
- 복호화를 할 땐 암호화할 때 튀어나왔던 저 `cipher.iv`가 필요합니다.
- `cipher.iv`는 무.조.건 16bit 여야만 합니다.

---

암호화는 했는데... AES가 뭔지는 알아야겠지? 🤔

## AES


- Advanced Encryption Standard
- 대칭키 알고리즘: 암호화와 복호화 과정에서 동일한 키를 사용한다.
- AES-128, AES-192, AES-256 (뒤에 붙은 숫자는 키의 길이. bit)

## CBC

![Cipher Block Chaining](https://user-images.githubusercontent.com/69582122/206920488-c55ee34d-b5fe-4800-82aa-8c01f363b1a7.png)

- AES는 128비트의 고정된 블록 단위로 암호화를 수행한다 (Cipher Block Chaining)
- 이전에 암호화 했던 블록과 XOR 연산을 하며 암호화 수행
-> 첫번째로 암호화되는 블록은 XOR 할 대상이 없다
-> 이때 쓰이는 것이 IV (Initailiztion Vector).

128비트 단위로 수행되기 때문에 IV도 128비트, 곧 16바이트여야만 했던 이유가 이것이다.

128비트보다 작은 블록이 생길 경우 지정한 패딩 방식에 따라 값을 채워서 암호화 한다.


