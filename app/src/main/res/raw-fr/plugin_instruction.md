Paddle OCR (PP-OCRv5) reconnaît le texte affiché à l'écran ou contenu dans des images pour les scripts AutoJs6, entièrement hors ligne sur l'appareil. Il peut renvoyer le texte seul, ou aussi la confiance et la position de chaque fragment de texte, pour trouver du texte à l'écran ou lire le contenu d'images.

### Prise en main

1. Vérifiez que ce plugin est activé dans le centre des plugins d'AutoJs6.
2. Appelez `ocr.paddle()` dans un script pour reconnaître l'écran actuel, ou `ocr.paddle("chemin/vers/image")` pour reconnaître un fichier image; voir les exemples ci-dessous.

### Utilisation dans les scripts

Reconnaître le texte de l'écran actuel et renvoyer un tableau de chaînes (la première exécution demande l'autorisation de capture d'écran):

```js
let texts = ocr.paddle();
console.log(texts);
```

Reconnaître le texte d'un fichier image:

```js
let texts = ocr.paddle("./test.png");
console.log(texts);
```

Utilisez `detect` lorsque la confiance et la position sont aussi nécessaires; chaque résultat contient le texte, sa confiance et son rectangle englobant:

```js
let results = ocr.paddle.detect("./test.png");
results
    .filter((o) => o.confidence >= 0.8)
    .forEach((o) => console.log(o.text, o.bounds));
```

- Ce plugin existe en plusieurs variantes: Mobile (par défaut), Server (haute précision) et des variantes multilingues comme English, Korean, Latin, Thai, Greek et Arabic. Installez la variante correspondante pour reconnaître le coréen, le thaï, l'arabe et d'autres écritures.
- Lorsque plusieurs plugins Paddle OCR sont installés, celui utilisé par défaut se règle dans "Priorité de variante" sur l'écran des paramètres de ce plugin, ou s'indique à chaque appel, par exemple `ocr.paddle("./test.png", { variant: "v5", profile: "server" })`.

### Prérequis

- Android 8.0 ou version ultérieure et AutoJs6 6.8.0 ou version ultérieure.
- La reconnaissance de l'écran nécessite d'autoriser AutoJs6 à capturer l'écran.

Pour d'autres usages, comme les zones de reconnaissance et le filtrage des résultats, consultez le chapitre [Optical Character Recognition (OCR)](https://supermonster003.github.io/AutoJs6-Documentation/#/ocr) de la documentation AutoJs6.
