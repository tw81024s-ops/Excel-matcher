# Excel 資料比對工具

純前端、單檔 HTML 的 Excel/CSV 比對工具。把 A 來源檔的欄位依共同 key 對應、補進 B 主檔。B 順序完全保留,找不到對應填「無對應」。檔案只在使用者瀏覽器處理,**不會上傳任何伺服器**,適合處理商業/帳務資料。

## 特色

- **單檔 HTML**,雙擊打開就能用,不需安裝、不需後端
- **本機處理**,商業資料不外流
- **B 主檔順序不動**,A 來源檔可上傳多份,自動合併
- **多種比對選項**:忽略前後空白、忽略英文大小寫、數字鬆散比對(`007 = 7 = 7.0`)
- **欄位衝突自動處理**:A 帶入欄位若與 B 同名,自動加上 `(A)` 後綴
- **重複 key 處理**:A 多份檔案中同一個 key 重複出現時,以「先出現者」優先
- **多工作表支援**:每個檔案可下拉切換要使用的工作表
- **產出統計**:總列數、成功對應、無對應、A 重複略過

## 使用方式

### 方式一:下載直接用

1. 到 [Releases](../../releases) 或直接下載 `index.html`
2. 雙擊用瀏覽器打開
3. 依畫面四步驟操作

### 方式二:GitHub Pages 託管

`Settings → Pages → Source 選 main branch / root` 即可線上使用。URL 會是:

```
https://<你的帳號>.github.io/<repo-name>/
```

### 方式三:本機克隆

```bash
git clone https://github.com/<你的帳號>/excel-matcher.git
cd excel-matcher
# 用任何方式打開 index.html 即可,例如:
python3 -m http.server 8000   # 然後瀏覽器開 http://localhost:8000
```

## 操作步驟

1. **上傳主檔 B**(順序基準,只能一份)
2. **上傳來源檔 A**(可多份,會自動合併對應表)
3. **設定對應 key 與要帶入的欄位**
   - 選 B 的 key 欄位
   - 選 A 的 key 欄位(若 B、A 同名會自動預選)
   - 勾選要從 A 帶入 B 的欄位
   - 視需要勾選比對選項
4. **執行比對**,確認統計與預覽,點「下載 Excel」

## 技術細節

- 解析引擎:[SheetJS (xlsx)](https://sheetjs.com/) `0.18.5`,從 cdnjs 載入
- 支援格式:`.xlsx`、`.xls`、`.csv`
- 資料流:`FileReader → XLSX.read → sheet_to_json` 全部在瀏覽器記憶體完成
- 輸出:`XLSX.writeFile`,檔名為 `比對結果_YYYYMMDD.xlsx`

## 容量參考

純前端無硬上限,實務經驗:

| 列數 | 表現 |
|------|------|
| 數萬列以下 | 順暢 |
| 10 ~ 30 萬列 | 會明顯變慢 |
| 50 萬列以上 / 單檔 > 100–200 MB | 有當掉風險 |

`.xlsx` 解壓後吃記憶體較大,大檔建議先轉 `.csv` 再處理。

## 隱私聲明

本工具完全在瀏覽器本機執行,**檔案不會上傳至任何伺服器**。原始碼公開可審閱(`index.html` 全部邏輯都在裡面)。唯一的外部請求是從 cdnjs 載入 SheetJS。如需完全離線版本,可把 SheetJS 改成本地檔案 — 見下方。

## 完全離線版本(進階)

1. 下載 [xlsx.full.min.js](https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js) 放到同資料夾
2. 把 `index.html` 裡的:
   ```html
   <script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>
   ```
   改成:
   ```html
   <script src="xlsx.full.min.js"></script>
   ```

## 授權

MIT License,詳見 [LICENSE](LICENSE)。
