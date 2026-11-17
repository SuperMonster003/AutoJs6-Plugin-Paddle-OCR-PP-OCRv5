{{ instruction_p_what }}

### {{ instruction_h3_start }}

{{ placeholder_instruction_start_steps }}

### {{ instruction_h3_script }}

{{ instruction_p_script_screen }}

```js
let texts = ocr.paddle();
console.log(texts);
```

{{ instruction_p_script_file }}

```js
let texts = ocr.paddle("./test.png");
console.log(texts);
```

{{ instruction_p_script_detect }}

```js
let results = ocr.paddle.detect("./test.png");
results
    .filter((o) => o.confidence >= 0.8)
    .forEach((o) => console.log(o.text, o.bounds));
```

{{ placeholder_instruction_script_notes }}

### {{ instruction_h3_requirements }}

{{ placeholder_instruction_requirements }}

{{ instruction_p_more }}
