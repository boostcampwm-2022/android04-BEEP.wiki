> 이지훈의 기술 블로그

<details>
<summary> 👨‍🔧 리뷰어 등록을 자동으로 해보자!</summary>
<div markdown="1">

## 리뷰어 등록에는 다양한 방법이 존재한다!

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

</div>
</details>

<details>
<summary> 😇 아키텍처</summary>
<div markdown="1">

> 제가 이해하고 있는 클린 아키텍처의 구조 입니다.

![제목 없는 다이어그램-페이지-1 drawio (1)](https://user-images.githubusercontent.com/53300830/201174939-a084bffa-c279-4a4e-97cf-b806cc516d07.png)

</div>
</details>

<details>
<summary> 🤔 Mockk</summary>
<div markdown="1">

## Mockk

```gradle
testImplementation 'junit:junit:4.12' // junit
androidTestImplementation("org.mockito:mockito-android:2.24.5")
testImplementation 'org.mockito:mockito-inline:2.21.0'

// kotlin을 사용한다면 core보다는 inline을 추천한다!
testImplementation 'org.mockito:mockito-inline:2.21.0'
// testImplementation 'org.mockito:mockito-core:2.28.2'
```

```gradle
// java.lang.RuntimeException: Method toString in android.content.pm.PackageInfo not mocked. See http://g.co/androidstudio/not-mocked for details.
// 위와같은 에러가 뜬다면 아래 설정이 됐는지 꼭 확인해주세요! 
android {
    ...
    testOptions {
        unitTests.returnDefaultValues = true
    }
}
```

[공식문서](https://mockk.io/)  

### 모의 객체 생성

```kotlin
// 1. mockk<타입>()
private val mockValidator1 = mockk<CreationValidator>()
// 2. 타입 추론
private val mockValidator2 : CreationValidator = mockk()
```

### Answer 정의

``` kotlin
@Test
fun someMockTest() {
    every { mock.someMethod(1) } returns "YES" // "YES" 리턴
    every { mock.someMethod(2) } throws SomeException() // 오류 발생
    every { mock.call() } just Runs // Unit 함수 실행
    
    assertEquals("OK", mock.someMethod(1))
    assertThrows<SomeException> { mock.someMethod(2) }
}
```

- 임의의 인자 값과 일치하도록 하는 것도 가능하다.

```kotlin
@Test
fun someMockTest() {
    every { mock.anyMethod(any(), 3) } returns "YSE"
    assertEquals("YSE, mock.anyMethod(10, 3))
}
```

- Relaxed Mock
- Mocck은 호출 대상에 대한 스텁 정의를 하지 않으면 오류를 발생한다.

```kotlin
val mock = mockk<Some>()
mock.someMethod(1) // --> io.mockk.MockKException: no answer found for: Some(#1).someMethod(1)
```

```kotlin 
val mock = mockk<Some>(relaxed = true)
mock.someMethod(1) // --> 0 리턴
```

### 호출 여부 검증
```kotlin 
val mock = mockk<Some>(relaxed = true)

mock.someMethod(1)
mock.anyMethod(1, 3)

verify { mock.someMethod(1) }
verify { mock.anyMethod(any(), 3) }
```

### 그럼 mockk는 어떻게 생성되고 있던걸까?

[참고 블로그](https://zenn.dev/oboenikui/articles/af44c158f9fa35)

```kotlin
open class OpenClass
class FinalClass
abstract class AbstractClass
interface Interface

class ExampleTest {
    @Test
    fun `mock instance class`() {
        val o: OpenClass = mockk()
        val f: FinalClass = mockk()
        val a: AbstractClass = mockk()
        val i: Interface = mockk()

        println(o::class)
        println(f::class)
        println(a::class)
        println(i::class)
    }
}
```

- 그러면 이건 어떤 출력이 나올까?
- o는 OpenClass f는 FinalClass 이런식으로 출력이 나올까?

```
com.example.mockk_example.OpenClass
class com.example.mockk_example.FinalClass
class com.example.mockk_example.AbstractClass$Subclass0
class com.example.mockk_example.Interface$Subclass1
```

- 전혀 예상하지 못한 결과이다.
- 일반 클래스는 지정한 클래스의 인스턴스가 생성됐지만 추상 클래스나 인터페이스의 경우 subClass가 생성 됐다.
- Java는 인터페이스나 추상 클래스의 인스턴스를 그대로 생성할 수 없기 때문에 Mock 인스턴스를 생성할때도 같은 제약이 적용이 된다!

> AbstractClass$Subclass0 / Interface$Subclass1 어떻게 생성이 된건지 궁금하신 분들은 ByteBuddy 라는 라이브러리를 좀 더 자세히 보면 좋을거 같습니다 [참고 링크](https://github.com/mockk/mockk/blob/1.10.3/agent/jvm/src/main/kotlin/io/mockk/proxy/jvm/transformation/InliningClassTransformer.kt)

</div>
</details>

<details>
<summary> 🎓 Room One to Many</summary>
<div markdown="1">

## Room One to Many

### ✍️ 우선 Room 부터 간단하게 요약해보자!

[공식 블로그](https://developer.android.com/training/data-storage/room)  

> AAC Room Library는 안드로이드 앱에서 SQLite 데이터베이스를 쉽고 편리히게 사용할 수 있도록 해주는 라이브러리이다.

### 🤝 Room Relation 

> One to One / Many to Many / One to Many 가 존재하지만 여기서는 제가 사용한 One to Many 위주로 보겠습니다!

```kotlin
@Entity(tableName = GIFTICON_TABLE)
data class GifticonEntity(
    @PrimaryKey
    @ColumnInfo(name = "id")
    val id: String,
    @ColumnInfo(name = "user_id") val userId: String,
    @ColumnInfo(name = "name") val name: String,
    @ColumnInfo(name = "brand") val brand: String,
    @ColumnInfo(name = "expire_at") val expireAt: Date,
    @ColumnInfo(name = "barcode") val barcode: String,
    @ColumnInfo(name = "is_cash_card") val isCashCard: Boolean,
    @ColumnInfo(name = "balance") val balance: Int,
    @ColumnInfo(name = "memo") val memo: String,
    @ColumnInfo(name = "is_used") val isUsed: Boolean
) {
    companion object {
        const val GIFTICON_TABLE = "gifticon_table"
    }
}
```

```kotlin
@Entity(tableName = SECTION_TABLE)
data class SectionEntity(
    @PrimaryKey(autoGenerate = true)
    @ColumnInfo(name = "section_id")
    val id: Long = 1,
    @ColumnInfo(name = "min_x") val minX: String,
    @ColumnInfo(name = "min_y") val minY: String
) {

    companion object {
        const val SECTION_TABLE = "section_table"
    }
}
```

하나의 Section(공간) 에는 Brand(브랜드 위치 정보)를 갖고 있다.  
- 즉 `Section:Brand = 1:N` 이 성립이 된다!  
- 그러므로 아래와 같은 One to Many 클래스가 만들어진다.

```kotlin
data class BrandWithSections(
    @Embedded val sectionEntity: SectionEntity,
    @Relation(
        parentColumn = PARENT_COLUMN_ID,
        entityColumn = ENTITY_COLUMN_ID
    )
    val brands: List<BrandEntity>
) {

    companion object {
        private const val PARENT_COLUMN_ID = "section_id"
        private const val ENTITY_COLUMN_ID = "parent_section_id"
    }
}
```

@Embedded
- Room에서 obejct를 표현하기 위한 어노테이션이다.

@Relation
- 부모와 자식 관계를 정의하기 위한 어노테이이다.
- parentColum에는 부모의 값을, entityColumn에는 자식에서 사용하고 있는 부모의 값을 입력해주면 된다.

### 📋 Section과 Brand 관계를 보여주는 Dao

```kotlin
@Dao
interface BrandWithSectionDao {
    @Query("SELECT * FROM section_table WHERE section_id =:sectionId")
    suspend fun getBrands(sectionId: Long): List<BrandWithSections>
}
```

@Transaction
- Brand와 Section을 갖고오기 위해 Room 에서는 두 개의 쿼리문이 들어간다.
- 그렇기에 이것을 자동으로 해주기 위해서는 @Transaction 어노테이션을 사용해야만 한다.

### ⛔️ 여기서 생기는 문제
**Section을 삭제한다고 할 때 해당 Section과 연관된 Brand는 필요 없는 정보가 된다.**

- 즉 Section을 지웠을때 해당 Section_Id에 해당하는 Brand도 지워줘야 한다.
- 이것을 직접 하나하나 다 지워주는건 되게 귀찮은 일이다.

이것을 해결해주는 방법은 ForeginKey이다!

```kotlin
@Entity(
    tableName = BRAND_TABLE,
    foreignKeys = [
        ForeignKey(
            entity = SectionEntity::class,
            parentColumns = arrayOf("section_id"),
            childColumns = arrayOf("parent_section_id"),
            onDelete = ForeignKey.CASCADE
        )
    ]
)
data class BrandEntity(
... 생략
```
- onDelete 속성에 NO_ACTION, RESETICT, SET_NULL, SET_DEFAUT, CASCADE 값을 적용할 수 있다.
- 여기서 사용하는 CASCADE는 부모가 삭제되거나 수정이 된다면 자식 또한 삭제 혹은 수정되게 된다.

### 😀 그럼 이걸 테스트 코드로 증명해보자!

```kotlin
@Test
@DisplayName("[성공] 룸에서 Section을 지우면 Brand들도 지워진다")
fun deleteSectionWithBrands() = runTest {
    // given
    dao.insertSectionWithBrands(sectionEntity, brandPlaceInfos)

    // when
    dao.deleteSection(1L)
    val brands = dao.getBrands(1L)

    // then
    Truth.assertThat(brands.isEmpty()).isTrue()
}

companion object {
    private val sectionEntity = SectionEntity(
        minX = "100",
        minY = "200"
    )

    private val brandPlaceInfos = listOf(
        BrandPlaceInfo(
            addressName = "경기도 용인시 기흥구",
            placeName = "경기도 용인시 기흥구",
            placeUrl = "https",
            brand = "스타벅스",
            x = "210",
            y = "110"
        )
    )
}
```

<img width="478" alt="image" src="https://user-images.githubusercontent.com/53300830/202897622-f8f43ab2-687b-4f9e-b7b6-24a0515af655.png">    

정상적으로 잘 통과하는 모습이다!

> 현재는 One to Many만 정리했지만 시간이 된다면 One to One, Many to Many도 정리해볼 예정이다.  
> 뭔가 Spring때 했던 JPA랑 비슷한 개념들이 있어서 그런지 이해하는데는 수월했다.
</div>
</details>

## 검색 결과를 Room에 캐싱해보자!

> 어쩌다보니 카카오 검색 결과를 캐싱을 하게 된 사람의 이야기입니다...

### ❓ 왜 검색 결과를 캐싱을 하게 됐는가?

- 매번 카카오 검색을 해서 유저에게 결과를 보여주기에는 suspend 되는 구간이 너무 많다. (10개 브랜드 기준 약 3초간 대기)
- 카카오 검색 API는 달에 100,000회 까지만 무료로 제공을한다.
- 그러면 만약 우리 앱이 대박을 치게 되거나 우리가 특정 주기로 계속 위치를 검색해서 쿠폰을 추천해줘야 한다면?
- 100,000회로는 부족할수도 있다!..

> 이런 흐름으로 저희는 카카오 검색 결과를 캐싱하게 됐습니다.  

### 🤔 그럼 캐싱을 어떻게 해야하지?..
> 이 부분이 정말 막막했다. 어떤 방식으로, 어떤 기준으로, 무엇을? 모든게 막혀있었는데 팀원과 하나하나 풀어가다보니 실마리가 잡혔다.

![image](https://user-images.githubusercontent.com/53300830/201963067-5a4db5fa-4ed6-4caf-821b-c6c52fd59094.png)  

현재 제가 생각하는 로직은 위와 같습니다.

그런데 여기서 핵심은 **"현재 위치를 기반으로 해당 섹션이 존재하는지 확인을 한다."**  
대강 그림으로 보자면 아래와 같은 섹션이 만들어질 것입니다.

![image](https://user-images.githubusercontent.com/53300830/201963916-41f800d7-64fa-4edb-84cf-d178c71cd809.png)

이러한 하나의 섹션을 룸에 저장을 해야 하는데 무슨 좌표를 기준으로 저장을 해야하지?.. 내가 알고 있는건 **위도 경도**인데...  

- 우선 그림처럼 사각형으로 섹션을 저장한다고 가정을 하면 `왼쪽위, 오른쪽위, 왼쪽아래, 오른쪽아래` 즉 꼭짓점의 좌표들이 필요하다
- 근데 나는 내 위치에 대한 위도 경도(중심 좌표)를 알고 있다!
- 그러면 내 위치를 기준으로 계산을 하면 되겠다!

### 😇 위도 경도 좌표를 기준으로 꼭짓점 좌표를 구해보자!
[기상학 지도에서 위도 1도, 경도 1도는 몇 km일까?](https://m.blog.naver.com/jungjinkim97/222089434441)  
[Calculate distance -> 거의 논문](http://www.movable-type.co.uk/scripts/latlong.html)  
[위도 경도 1초간 거리 계산법](https://m.blog.naver.com/PostView.nhn?blogId=bkpark777&logNo=80142944295&proxyReferer=https:%2F%2Fwww.google.co.kr%2F)

> 우선 사전 지식으로 위도,경도 1도당 몇 m인지를 알고 있어야 하는데 여기다가 설명하기엔 너무 길어서 제가 참고한 내용들 위에 다 링크 걸어둘테니 참고해주세요 :) 

```kotlin
// 지구의 둘레는  2 * 3.14159 * 6380 = 40086km
// 360도로 나오면 111km가 나온다.
// 그렇기에 1도는 180 / (1 * 3.14159 * 6380)
private fun latitudeInDifference(diff: Int): Double {
    return diff * 180.0 / (Math.PI * earth)
}

// 그럼 경도1도의 길이는 어떻게 구하는걸까?
// 2 * 3.14159 * R * cos A / 360 인 것이다!..
// 경도 1도는 180 / (1 * 3.14159 * 6380 * cos(radians(latitude))
private fun longitudeInDifference(latitude: Double, diff: Int): Double {
    return diff * 180 / (Math.PI * earth * cos(Math.toRadians(latitude)))
}
```
> 물론 이 공식이 틀렸을 수도 있습니다... 나름 열심히 읽어보고 구현을 한건데 혹시나 틀렸으면 슬쩍 DM 주시면 감사하겠습니다!

- 이러한 공식으로 latitude, longitude를 구했습니다.
- 그러면 중앙 좌표랑 각 꼭짓점 좌표들을 찍으면 아래와 같습니다!  

![image](https://user-images.githubusercontent.com/53300830/201969820-eb384031-649a-46b6-93e2-18a047e1191b.png)

이렇게 구한 좌표들을 토대로 이제 Room에 저장하고 불러올때 내 좌표가 Room에 저장된 좌표 안에 존재하는지 확인을 하면 됩니다!!  

> 물론 아직 끝난 것은 아닙니다.   
> 이제 저장하고 불러오는 것을 어떻게 그리고 이렇게 했을때의 단점도 존재하기 때문에 그 점들을 하나하나 처리해나가야죠 :) 

![image](https://user-images.githubusercontent.com/53300830/201970063-3e3e53d3-d189-4009-80cb-70e189f3c606.png)

---

## Custom Exception와 Result를 적극 활용해보자!

> 우선 Result를 잘 다뤄보자.   
> Result를 잘 다루기 위해서는 runCatcing을 알아야한다. 블록 안에서 성공 실패 여부가 캡슐화된 Result<T> 형태로 리턴한다.

![Untitled](https://user-images.githubusercontent.com/53300830/206889126-3ca24852-805b-400f-955b-241f0880e7e7.png)

```kotlin
@InlineOnly
@SinceKotlin("1.3")
public inline fun <R> runCatching(block: () -> R): Result<R> {
  return try {
    Result.success(block())
  } catch (e: Throwable) {
    Result.failure(e)
  }
}
```

```kotlin
val colorName: Result<String> = runCatching {
    when (color) {
        Color.BLUE -> "파란색"
        Color.RED -> "빨간색"
        Color.YELLOW -> "노란색"
        Color.ARMARNTH -> throw Error("처음 들어보는 색")
    }
}.onSuccess {  ->
    // 성공시 실행
}.onFailure { it:Throwable ->
    // 실패시 실행
}
```

### 프로퍼티

- Result<T> 타입은 isSuccess와 isFailure를 프로퍼티로 갇는다.

```kotlin
if(colorName.isSuccess){ 성공시 호출 }
if(colorName.isFailure){ 실패시 호출 }
```

## Result 타입에서 값 가져오기

```kotlin
colorName.getOrThrow() 
// runBlocking문에서 에러가 발생한경우 해당에러를 리턴합니다.

colorName.getOrDefault(defaultValue = "미상") 
//runBlocking문에서 에러가 발생한경우 defaultValue 파라미터를 리턴합니다.

colorName.getOrNull()
// runBlock문에서 에러가 발생한경우 null값을 리턴합니다.

colorName.getOrElse{ exception: Throwable -> 
	..
}
// runBlocking문에서 에러가 발생한경우 exception을 인자로받아
// 블록안의 값을 리턴합니다.캡슐화된 타입값과 같아야하기때문에 다른타입을
// 리턴하고싶다면 아래 mapCatching을 사용해야합니다.
```

```kotlin
val firstUserAge: Result<Int> = runCatching {
    "123"
}.map { it: String ->
    it.toInt()
}

val secondUserAge: Result<Int> = runCatching {
    "123"
}.mapCatching { it: String ->
    it.toInt()
}
```

- 둘 다 `getOrNull()` 인스턴스 호출시 123 값을 리턴한다.
- 동일하게 동작하는 것 같아 보이지만 에러가 발생한다면 다르게 처리하게 된다.

### map

```kotlin
try {
    runCatching {
        database.getUser(id)
    }.map { user: User? ->
        //강제로 에러를 발생시킵니다.
        throw Error("유저정보를 가져올 수 없습니다.")
    }.onSuccess {
        //map 블록에서 에러 발생시 실행되지않습니다.
    }.onFailure {
        //map 블록에서 에러 발생시 실행되지 않습니다.
    }
} catch (e:Exception) {
    //map 블록에서  발생한 에러를 인자로받아 호출됩니다.
}
```

### mapCatching

```kotlin
runCatching {
    database.getUser(id)
}.mapCatching { user: User? ->
    //강제로 에러를 발생시킵니다.
    throw Error("유저정보를 가져올 수 없습니다.")
}.onSuccess {
    //mapCatching 블록에서 에러 발생시 실행되지않습니다.
}.onFailure {
    //mapCatching 블록에서 에러 발생시 호출됩니다. 
}
```

### Recover, RecoverCatching

> map이 runCatcing이 성공할 경우 호출됐다면 recover은 실패했을때 호출 된다.

- runCacing 문에서 에러가 발생할 경우 recover, recoverCatching문이 호출된 후 리턴갓을 onSuccess로 전달한다.
- 하지만 map과 mapCatching이 다른 것처럼 둘은 다르다.

```kotlin
try {
    runCatching {
       throw Error("runBlock문 에러발생")
    }.recover { it: String ->
        throw Error("recover문 에러발생")
    }.onFailure {
        //에러가 전달되지않습니다.
    }
} catch (e: Exception) {
    //recover에서 발생한 에러가 받아집니다.
}
```

```kotlin
runCatching {
    throw Error("runBlock문 에러발생")
}.recoverCatching { it: String ->
    throw Error("recover문 에러발생")
}.onFailure {
    //이곳에서 에러를 받습니다.
}
```

## 그러면 CustomException을 만들어서 runCatching으로 처리해보자!

### data 레이어
```kotlin
sealed class BeepErrorData(
    override val message: String? = null,
    override val cause: Throwable? = null
) : Exception(message, cause) {

    // data 레이어에서 생길 수 있는 문제 명시
    object NetworkFailure : BeepErrorData()
}
```

```kotlin
// BrandRemoteDataSourceImpl
override suspend fun getBrandPlaceInfo(
    brandName: String,
    x: Dms,
    y: Dms,
    size: Int
): Result<List<BrandPlaceInfoDataContainer.BrandPlaceInfoData>> {
    val vertex = LocationConverter.getVertex(x, y)

    // 네트워크 요청간에 exception이 생길 수도 있는 곳에 runCatching으로 잡는다.
    val result = runCatching { networkApiService.getAllBrandPlaceInfo(brandName, vertex, size).documents }
    return when (val exception = result.exceptionOrNull()) { // 결과를 exceptionOrNull로 빼준다.
        null -> result // null 이면 값이 정상적으로 들어왔다는 의미
        is UnknownHostException -> Result.failure(BeepErrorData.NetworkFailure) // UnknownHostException를 내가 지정한 NetworkFailure로 변경해서 에러 위임
        else -> Result.failure(exception) // 그 외의 에러들 전부 exception에 넣어서 위임
    }
}
```

이렇게 실행돼서 돌아온 값을 핸들링 해보자!

```kotlin
getBrandPlaceInfosUseCase()
    .onSuccess { brands ->
        // 성공일 때 로직 처리
    }
    .onFailure { throwable ->
        when (throwable) {
            BeepError.NetworkFailure -> // 네트워크 에러 처리
            else -> // 에러 처리
        }

    }
```

- viewModel에서 해당 UseCase의 반환값이 Result 객체로 들어오니 2가지 정도의 선택지를 가질 수 있다.
- onSuccess -> Result.Success 일때 실행할 로직
- onFailure -> Result.Failure 일때 실행할 로직

> 이렇게 Exception을 상속 받은 클래스를 직접 만들어서 error을 핸들링하고 각 Result에 맞춰서 여러가지 상태를 부여할 수 있다!

## View의 Event를 처리하기 위한 상태 클래스를 만들어보자!

```kotlin
sealed class UiState {
    object Loading : UiState()
    data class Success(val item: BrandPlaceInfoUiModel) : UiState()
    object NetworkFailure : UiState()
    object NotFoundResults : UiState()
    object Failure : UiState()
}

```

- ViewModel에서 이렇게 사용이 가능하다.

```kotlin

private val _uiState: MutableEventFlow<UiState<Unit>> = MutableEventFlow()
val uiState = _uiState.asEventFlow()

getBrandPlaceInfosUseCase()
    .onSuccess { brands ->
        when (brands.isNullOrEmpty()) {
            true -> _uiState.emit(UiState.NotFoundResults)
            false -> _uiState.emit(UiState.Success(brands))
        }
    }
    .onFailure { throwable ->
        _uiState.emit(
            when (throwable) {
                BeepError.NetworkFailure -> UiState.NetworkFailure
                else -> UiState.Failure
            }
        )
    }
```

- View에서 Collect해서 이벤트에 따라서 처리를 해주면 된다.
- 비즈니스 로직 `getBrandPlaceInfosUseCase()` 은 상태값(UiState)만 변경을 한다.
- 상태가 변경될 때마다 View에서 Collect 해서 해당 상태로 업데이트를 하면 된다.

### 그러면 이런 코드들의 이점은 무엇일까?

- viwe의 업데이트와 비즈니스 로직 코드를 완벽하게 분리할 수 있다.
  - 즉 상태 관리와 비즈니스 로직에 각각 집중을 할 수 있게 됩니다.
- 상태 값에 따른 UI 변화를 한 눈에 확인할 수 있다.
- 상태에 따른 SideEffect를 고려하지 않아도 된다.

### 그럼 지금 UiState가 완벽한가?

- 그건 아니다. 지금 Item은 특정 클래스에만 의존적이다.
- 즉 나 혼자 쓸려고 만든거나 마찬가지이고 다른 사람들은 이 클래스를 또 만들어서 처리해야만 한다.
- 그렇기에 이것은 개선을 해야만 하고 할 방법은 존재한다.

### 제네릭을 활용한 일반화

```kotlin

// 개선 전

sealed class UiState {
    object Loading : UiState()
    data class Success(val item: BrandPlaceInfoUiModel) : UiState()
    object NetworkFailure : UiState()
    object NotFoundResults : UiState()
    object Failure : UiState()
}

// 개선 후

sealed class UiState<out T> {
    object Loading : UiState<Nothing>()
    data class Success<out T>(val item: T) : UiState<T>()
    object NetworkFailure : UiState<Nothing>()
    object NotFoundResults : UiState<Nothing>()
    object Failure : UiState<Nothing>()
}

```

- 이러한 일반화를 통해 Network를 사용하는 모든 비즈니스 로직에서 재사용이 가능해졌다!


### 마지막 정리

- 상태를 설계해서 별도로 관리한다.
- 비즈니스 로직은 상태값만 변경한다.
- UI는 상태가 변경되는 것을 감지해서 자동으로 변경하게 한다.
- 비즈니스 로직이 변경돼도 UI코드에 영향을 주지 않는다.
- 비즈니스 로직과 UI 코드가 분리가 됐다.