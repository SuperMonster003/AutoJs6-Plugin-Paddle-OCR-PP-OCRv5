Paddle OCR (PP-OCRv5)는 AutoJs6 스크립트를 위해 화면이나 이미지 속 글자를 인식하며, 인식은 기기에서 완전히 오프라인으로 이루어집니다. 글자만 가져올 수도 있고, 각 텍스트의 신뢰도와 위치도 함께 가져올 수도 있어 화면에서 글자를 찾거나 이미지 내용을 읽는 데 쓸 수 있습니다.

### 시작하기

1. AutoJs6 플러그인 센터에서 이 플러그인이 사용 설정되어 있는지 확인합니다.
2. 스크립트에서 `ocr.paddle()`을 호출하면 현재 화면을 인식하고, `ocr.paddle("이미지 경로")`를 호출하면 이미지 파일을 인식합니다. 예시는 아래를 참고하세요.

### 스크립트에서 사용하기

현재 화면의 글자를 인식하여 문자열 배열을 반환합니다 (처음 실행할 때 화면 캡처 권한을 요청합니다):

```js
let texts = ocr.paddle();
console.log(texts);
```

이미지 파일 속 글자를 인식합니다:

```js
let texts = ocr.paddle("./test.png");
console.log(texts);
```

신뢰도와 위치도 필요하면 `detect`를 사용합니다. 각 결과에는 글자, 신뢰도, 사각형 범위가 들어 있습니다:

```js
let results = ocr.paddle.detect("./test.png");
results
    .filter((o) => o.confidence >= 0.8)
    .forEach((o) => console.log(o.text, o.bounds));
```

- 이 플러그인에는 여러 변형이 있습니다: Mobile (기본값), Server (고정밀), 그리고 English, Korean, Latin, Thai, Greek, Arabic 등 다국어 변형. 한국어, 태국어, 아랍어 등의 글자를 인식하려면 해당 변형을 설치하세요.
- Paddle OCR 플러그인이 여러 개 설치되어 있으면 기본으로 쓸 플러그인을 이 플러그인 설정 화면의 "변형 우선순위"에서 조정할 수 있으며, 호출할 때 지정할 수도 있습니다. 예: `ocr.paddle("./test.png", { variant: "v5", profile: "server" })`.

### 요구 사항

- Android 8.0 이상, AutoJs6 6.8.0 이상.
- 화면을 인식하려면 AutoJs6의 화면 캡처를 허용해야 합니다.

인식 영역 지정, 결과 필터링 등 더 많은 사용법은 AutoJs6 문서의 [Optical Character Recognition (OCR)](https://supermonster003.github.io/AutoJs6-Documentation/#/ocr) 장을 참고하세요.
