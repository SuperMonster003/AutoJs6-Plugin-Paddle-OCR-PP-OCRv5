Paddle OCR (PP-OCRv5) reconoce el texto de la pantalla o de imágenes para los scripts de AutoJs6, completamente sin conexión en el dispositivo. Puede devolver solo el texto o también la confianza y la posición de cada fragmento de texto, para buscar texto en la pantalla o leer el contenido de imágenes.

### Primeros pasos

1. Compruebe que este plugin está activado en el centro de plugins de AutoJs6.
2. Llame a `ocr.paddle()` en un script para reconocer la pantalla actual, o a `ocr.paddle("ruta/a/la/imagen")` para reconocer un archivo de imagen; vea los ejemplos más abajo.

### Uso en scripts

Reconocer el texto de la pantalla actual y devolver un array de cadenas (la primera ejecución solicita el permiso de captura de pantalla):

```js
let texts = ocr.paddle();
console.log(texts);
```

Reconocer el texto de un archivo de imagen:

```js
let texts = ocr.paddle("./test.png");
console.log(texts);
```

Use `detect` cuando también se necesiten la confianza y la posición; cada resultado contiene el texto, su confianza y su rectángulo delimitador:

```js
let results = ocr.paddle.detect("./test.png");
results
    .filter((o) => o.confidence >= 0.8)
    .forEach((o) => console.log(o.text, o.bounds));
```

- Este plugin tiene varias variantes: Mobile (predeterminada), Server (alta precisión) y variantes multilingües como English, Korean, Latin, Thai, Greek y Arabic. Instale la variante correspondiente para reconocer coreano, tailandés, árabe y otras escrituras.
- Cuando hay varios plugins de Paddle OCR instalados, el que se usa de forma predeterminada se ajusta en "Prioridad de variante" en la pantalla de ajustes de este plugin, o se indica en cada llamada, por ejemplo `ocr.paddle("./test.png", { variant: "v5", profile: "server" })`.

### Requisitos

- Android 8.0 o posterior y AutoJs6 6.8.0 o posterior.
- Para reconocer la pantalla hay que permitir que AutoJs6 capture la pantalla.

Para más usos, como las regiones de reconocimiento y el filtrado de resultados, consulte el capítulo [Optical Character Recognition (OCR)](https://supermonster003.github.io/AutoJs6-Documentation/#/ocr) de la documentación de AutoJs6.
