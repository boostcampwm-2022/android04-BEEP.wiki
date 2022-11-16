> 박명범의 기술 블로그

## `XML` ConstraintLayout - Group 다루기

## `XML` EditText 의 labelFor 에 대해 알아보자

## 바코드에 대해 알아보자

### 바코드의 종류

바코드의 종류는 정말 많다... [이 사이트 참고](https://barcode.tec-it.com/en)

![image](https://user-images.githubusercontent.com/44221447/202109223-b673e460-8cef-4bf3-b07e-f1efaf0d027c.png)

리니어 형태만 이 정도이고, 아래의 섹션 별로 엄청나게 많은 바코드 종류가 존재한다.

![image](https://user-images.githubusercontent.com/44221447/202109392-547f6bc4-1959-44dd-8e6b-e7d176b44402.png)

![image](https://user-images.githubusercontent.com/44221447/202109473-1f7b556b-30aa-4c68-8421-2f56c50a2169.png)

그 중 기프티콘에 사용되는 바코드는 `Code-128` 타입이다. 세계적으로 판매용 상품에 가장 많이 사용되는 타입이기도 하다.

### Code-128

ASCII 코드를 사용한다. 즉, 숫자+문자 조합 혹은 숫자만 등등 다양한 형태로 사용된다. (ASCII 코드가 128 비트로 돼 있어서 Code-128 이라는 이름이 붙은 듯)

> 7개의 섹션으로 구분된다

1. Quite zone
2. Start symbol
3. Encoded data
4. Check symbol (필수)
5. Stop symbol
6. Final bar (이걸 Stop symbol 로 보는 경우도 있다)
7. Quite zone

이 중 4 번의 Check symbol 은 바코드를 검증하기 위해 사용되며 모든 symbol 들에 대해 ([weighted sum](https://en.wikipedia.org/wiki/Weight_function) % 103) 연산으로 검증된다.

> 바의 사이즈는 4단계로 구분된다

> 하나의 문자는 **바 3개 + 공백 3개** 로 표시한다

![image](https://user-images.githubusercontent.com/44221447/202118134-578ce485-7985-49ad-9b52-c08fe20eb5de.png)

> Start symbol(코드셋) 은 3 종류가 있다. `CODE-A`, `CODE-B`, `CODE-C`. 이 종류에 따라 표시할 수 있는 문자가 달라진다

그리고 SHIFT 문자를 사용하면 바코드 중간에서 코드셋을 변경할 수도 있다. 특히 `CODE-C` 를 사용하면 하나의 단위에 2개의 숫자를 사용할 수 있어서 더 많은 정보를 한 번에 표현할 수도 있다

[참고](https://www.keyence.co.kr/ss/products/auto_id/barcode_lecture/basic/code128/)

### 바코드에 띄어쓰기도 포함되나?

띄어쓰기도 바코드로 만들 수 있다

![SmartSelect_20221116-153914_GiftyBox.jpg](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/bce1896f-e2f7-4b47-9403-ce38055d2544/SmartSelect_20221116-153914_GiftyBox.jpg)

*원본*

<img src="https://user-images.githubusercontent.com/44221447/202121635-a2522b46-cf3e-4faa-aa96-ea3ba1bcbeee.png" width="30%" />

밑에 숫자에는 띄어쓰기가 포함되어 있다. 이 띄어쓰기가 포함된 바코드일까?

*띄어쓰기 포함*

<img src="https://user-images.githubusercontent.com/44221447/202121429-6aa3402c-a672-43fd-abf9-9d4751f23269.png" width="30%" />

*띄어쓰기 미포함*

<img src="https://user-images.githubusercontent.com/44221447/202121532-b82f8bf1-fb82-48c5-bbe2-bbba4d14092a.png" width="30%" />

비교를 해보면 띄어쓰기가 포함되지 않은 바코드와 일치하는 것을 알 수 있다. 우리도 띄어쓰기를 제외한 바코드를 만들고, 숫자를 보여줄 땐 4개씩 끊어서 보여주면 될 듯 하다
