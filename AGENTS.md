# AI 開工指引

供 Claude Code、Codex、Cursor、Gemini 等 AI 工具閱讀。使用者說「照這份文件開工」時，請依下列步驟進行。

## 先確認

1. 以繁體中文回覆，用字正式精簡。
2. 詢問使用者想做的一件事：小工具、App、介面元件、教學、素材或資料校正。未指定時，建議由中控小工具開始。
3. **現況**：標準為 1.0 草案。成果先於電腦預覽，App 畫面可於模擬器或手機測試；車機測試版 1.0.7 起可於車上試用（該版本尚待發佈），步驟見 SDK 的 `docs/車上試用.md`。
4. 未指定題目時，可由[適合新手的題目](https://github.com/haomaitw/myluxcar-community/issues?q=is%3Aopen+label%3A%22good+first+issue%22)挑選一項。各項目的標準與狀態見 `docs/開發者生態.md`。

## 製作小工具或 App

```bash
git clone https://github.com/haomaitw/myluxcar-sdk.git && cd myluxcar-sdk && ./build.sh
```

閱讀順序：

1. `AGENTS.md`（SDK 倉庫的指令與限制）
2. `docs/第一個小工具.md`
3. `docs/API參考.md`、`docs/規格.md`、`docs/設計準則.md`
4. `examples/` 中最接近的範例

完成條件：`./build-app.sh <專案>` 顯示錯誤 0，並逐張檢視 `out/preview/<專案>/` 的圖片，包含深色、淺色、無資料與過期。請將預覽圖提供給使用者確認。

## 其他工作

| 工作 | 依據 |
|---|---|
| 介面元件 | [myluxcar-ui](https://github.com/haomaitw/myluxcar-ui) 的 README，以 `./build.sh` 檢查 |
| 歌詞解析 | [myluxcar-lrc](https://github.com/haomaitw/myluxcar-lrc) 的 README，以 `./test.sh` 檢查 |
| 電腦安裝程式 | [myluxcar-installer](https://github.com/haomaitw/myluxcar-installer)，以 `bash tests/mac.sh` 或 `tests\windows.ps1` 檢查，使用模擬車機 |
| 教學、素材、測試回報 | 本倉庫 `docs/` 中對應的標準 |

## 不可做

- 控制車輛，或讀取未列於 API 參考的車輛資料。
- 未經使用者當下同意即對車機執行任何指令；車機操作限於車輛停妥、P 檔，且僅限使用者自己的車輛。
- 解除行駛中的限制，或以修改系統、略過同意的方式安裝。
- 拆解、擷取或散布個人化介面的安裝檔、金鑰與車輛模型。
- 使用未取得授權的圖片、音樂、影片、商標或字型。
- 將車牌、車身號碼、位置、帳號、電話或密碼寫入程式、紀錄或公開內容。
- 未經使用者同意即推送、張貼或送出 Pull Request。

## 送出前

1. 執行該倉庫的檢查指令，並如實回報結果；未測試的項目須明確列出。
2. 一次只處理一件事，說明修改原因與驗證方式。
3. 自製作品放在使用者自己的 GitHub 倉庫，並以「作品登錄」表單列入[作品集](作品集.md)；改進公開專案則送出 Pull Request。
