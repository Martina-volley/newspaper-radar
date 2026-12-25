# SI 的 AI 工具選報

更新日期：2026-12-25（Asia/Taipei）

觀察窗口：以 12/23 的官方更新為主，並補入 12/22 的 AI Gateway 批次處理更新；本期聚焦聲音生成、會議跟進和非同步模型工作流。功能開放範圍與資料保留條件各有差異。

## 焦點

| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 1 | [ChatGPT 與 Codex：為專案生成並分層聲音](https://help.openai.com/en/articles/20001764-generating-sound-in-chatgpt-and-codex) | OpenAI 12/23 開始推出文字提示音訊生成，可為既有或新專案加入音效、環境聲、器樂與語音，也能描述聲音出現的時間並逐步調整。功能在網頁與桌面版向付費方案推出；ChatGPT 須使用 Work 和較高推理，Instant 與 API 尚不支援。官方文件也說明目前不能輸入音訊做編輯或參考，也不支援獨立歌曲、歌詞、演唱及聲音複製。做影片、遊戲或動畫原型時，先測提示控制、時間同步、重複修改的一致性和使用量限制。 |

## 選讀

| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 2 | [ChatGPT dot：會議跟記與行動項目](https://help.openai.com/en/articles/6825453-chatgpt-release-notes) | OpenAI 12/22 更新 dot，經所有與會者同意後可用電腦音訊跟聽會議，停止錄音後產生會議筆記與行動項目；過程中也能私訊 dot 詢問剛才談過的內容。這項功能目前在 macOS 桌面版逐步提供給符合資格的 Business 與 Enterprise 使用者，Enterprise 管理員需先啟用。試用前應確認與會者同意流程、錄音與筆記的保存和存取範圍，並抽查行動項目是否把承諾、負責人和期限記對。 |
| 3 | [Vercel AI Gateway：非同步批次處理 Beta](https://vercel.com/changelog/batch-processing-now-available-on-ai-gateway) | Vercel 12/22 在 AI Gateway 推出批次處理 Beta，適用評估、分類與大量擷取等非同步文字任務，可透過 AI SDK、OpenAI Batch 或 Anthropic Message Batches 提交，並用 webhook 收結果；每批使用同一模型、完成時間可到 24 小時，輸出可能不按提交順序回傳。Vercel 表示 Gateway 不保存請求內容，但上游模型供應商會保留批次輸入與輸出，因此此功能不符合 Zero Data Retention／Audited ZDR，啟用這些設定時提交會失敗。適合低即時性工作；上線前先測失敗重送、結果 ID 對應、供應商留存政策和總成本。 |

## 快覽

| 排名 | 工具 | 更新與觀察 |
|---|---|---|

## 趨勢

| 主題 | 關聯工具 | 一句話重點 | 驗證重點 |
|---|---|---|---|
| AI 工作開始跨越單次提示，延伸到任務完成與後續跟進 | [ChatGPT dot](#item-02) · [Vercel AI Gateway 批次處理](#item-03) | dot 把會議內容整理成待辦，批次 API 則讓大量模型工作在背景執行，兩者都把產品責任延伸到結果追蹤與交付，而非只回傳一段文字。 | 檢查任務負責人與期限、失敗重送、結果關聯 ID、通知時機及資料保存政策。 |
| 音訊同時成為創作素材與工作紀錄 | [ChatGPT/Codex 聲音生成](#item-01) · [ChatGPT dot](#item-02) | 一端由文字提示產生專案聲音，另一端把會議聲音轉成可採取行動的紀錄；兩種流程都需要把音訊權限和輸出檢查納入設計。 | 前者測聲音時間點、修改一致性與內容限制；後者確認全員同意、轉錄錯誤率、筆記存取和保存期限。 |

## 來源

- [OpenAI Help Center：Generating sound in ChatGPT and Codex（功能與限制）](https://help.openai.com/en/articles/20001764-generating-sound-in-chatgpt-and-codex)
- [OpenAI Help Center：ChatGPT release notes（2026-12-22 至 12-23）](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)
- [Vercel：Batch processing now available in beta on AI Gateway（2026-12-22）](https://vercel.com/changelog/batch-processing-now-available-on-ai-gateway)
