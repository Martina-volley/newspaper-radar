# SI 的 AI 工具選報

更新日期：2026-12-01（Asia/Taipei）

觀察窗口：本期以 11/30 公布的 Claude Projects 與 GitHub Copilot for JetBrains 更新為主，另追蹤 Google 預先公告、於 12/1 生效的 Gemini API 模型路由變更。後者不是今天才發布的消息，但會直接改變既有 API 呼叫實際使用的模型與計價方式。

## 焦點

| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 1 | [Claude Projects：Team 與 Enterprise 開放平行工作 beta](https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise) | Anthropic 於 11/30 將新版 Projects beta 開放給 Team 與 Enterprise：在 coordinator 主對話描述工作後，Claude 會把子工作拆成平行 threads，並在專案中追蹤進度。這能把多項工作收在同一個專案脈絡裡，但仍會建立多條 thread，並非把所有內容塞進單一對話；雲端 thread 可在關閉電腦後繼續執行。需由組織管理員啟用，Team 預計 12/9 起逐步預設開啟；啟用 HIPAA、ZDR、CMEK 或特定資料保留設定的組織不適用，且多 thread 會較快消耗方案用量。先用低風險專案確認任務分流、進度追蹤與用量。 |

## 選讀

| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 2 | [Gemini API：2.5 Pro／Flash 端點自動改路由](https://ai.google.dev/gemini-api/docs/deprecations) | Google 預告的變更於 12/1 生效：呼叫 `gemini-2.5-pro` 會轉到 `gemini-3.8-flash`，`gemini-2.5-flash` 會轉到 `gemini-3.5-flash-lite`，並按替代模型費率計價。若仍沿用舊 ID，請求不一定失敗，卻可能在未改程式的情況下改用不同模型；新版 API 另有函式呼叫驗證、思考設定與取樣參數等相容性差異。維運者應明確更新模型 ID，再用真實提示、工具呼叫與帳單量測比對輸出，不要只確認請求仍成功。 |

## 快覽

| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 3 | [GitHub Copilot for JetBrains：排程自動化與更多模型](https://github.blog/changelog/2026-11-30-automation-and-more-in-github-copilot-for-jetbrains/) | GitHub 於 11/30 為 JetBrains 外掛加入排程任務預覽、Microsoft Foundry 與 Azure OpenAI 模型選項，並讓 Copilot App 工作階段可從 IntelliJ IDEA 接續；JetBrains 2026.1 以上版本內建 MCP 整合已一般提供。此次也停止支援 JetBrains IDE 2025.2，需升到 2025.3 或更新版本才能繼續取得 Copilot 更新。排程任務仍是 preview，應先用可檢查、可回復的例行工作試跑；同時確認模型偏好設定、排程是否按預期執行，以及外掛和 IDE 版本相容性。 |

## 趨勢

| 主題 | 關聯工具 | 一句話重點 | 驗證重點 |
|---|---|---|---|
| AI 助理從即時問答走向能持續安排工作的工作區 | [Claude Projects](#item-01) · [Copilot for JetBrains](#item-03) | Claude 用 coordinator 管理平行工作線，JetBrains 則加入定時任務；兩者都把使用者的工作重心從逐次下指令轉向分派與檢查進度。 | 以小型非敏感任務測試重複執行、失敗回報、人工介入點、結果可追溯性及方案用量。 |
| 模型路由與工作自動化需要一起納入版本管理 | [Gemini API 模型路由](#item-02) · [Copilot for JetBrains](#item-03) | 模型 ID 或偏好設定一旦改變，代理與排程工作的輸出也可能改變，因此功能上線不等於既有流程行為不變。 | 固定模型版本與代表性任務集，檢查工具呼叫、輸出品質、費用、外掛相容性和更新後的回歸結果。 |

## 來源

- [Anthropic：Claude Projects beta 開放給 Team 與 Enterprise（2026-11-30）](https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise)
- [Anthropic Help Center：管理 Team／Enterprise 新版 Projects](https://support.claude.com/en/articles/18672918-turn-on-the-new-version-of-projects-for-your-team-or-enterprise-organization)
- [Google AI for Developers：Gemini API 模型退役與自動路由時程](https://ai.google.dev/gemini-api/docs/deprecations)
- [GitHub Changelog：Copilot for JetBrains 自動化與其他更新（2026-11-30）](https://github.blog/changelog/2026-11-30-automation-and-more-in-github-copilot-for-jetbrains/)
