# 英日文朗讀器

匯入英文或日文文章後，網頁會逐字標示並朗讀，可以選聲音、調整語速。點一下單字就能離線查詢（英漢：ECDICT，日文：JMdict）。

## 檔案

- `index.html`：網頁本體
- `dict.json`：英漢字典（ECDICT + Tatoeba 例句）
- `dict_ja.json`：日文字典（JMdict + Tatoeba 例句，17,383 個常用詞附繁體中文解釋）

## 使用

- 線上使用：開啟 GitHub Pages 網址。
- 本機使用：直接打開 `index.html`。第一次查單字時，依畫面指示選擇 `dict.json`、`dict_ja.json`，選一次之後瀏覽器會記住。
- 「匯入圖片」需要 Claude 的圖片辨識，只能在 claude.ai 上使用；其他功能在任何地方都能用。

## 授權

- ECDICT：MIT License
- JMdict：© EDRDG，CC BY-SA 4.0
- Tatoeba 例句：CC BY 2.0 FR
