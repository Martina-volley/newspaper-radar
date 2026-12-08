# SI 的 AI 工具選報

更新日期：2026-12-08（Asia/Taipei）

觀察窗口：本期聚焦 12/7 的 Cohere Transcribe 2 發布與 Meta Muse EU 上線；另追蹤 Google 12/3 開放預覽的 Gemini API 對話中系統指令／工具調整。Muse 官方公告目前只提 EU，未提供台灣開放時間。

## 焦點
| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 1 | [Cohere Transcribe 2 與 Transcribe 2 Nano：可自架的語音辨識模型](https://cohere.com/blog/transcribe-2) | Cohere 於 12/7 開放兩款 Apache 2.0 語音轉文字模型：Transcribe 2 為 2B 參數，Nano 為 450M；均支援中文（普通話）等 14 種語言、自動語言辨識、逐字時間戳，以及逐字或清理後的轉錄模式。Cohere 公布的準確率與吞吐量來自其測試和指定硬體，採用前應以台灣口音、多人交談和實際錄音環境驗證；若要本機或私有環境部署，也要先確認運算資源和推論框架支援。 |

## 選讀
| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 2 | [Meta Muse：個人 AI 代理開始在 EU 提供](https://about.fb.com/news/2026/12/meet-muse-your-personal-ai-agent-now-in-the-eu/) | Meta 於 12/7 宣布 Muse 開放給 EU 年滿 18 歲使用者，可從 iOS、Android、muse.ai 和 WhatsApp 使用；代理可跨連接的應用與網站持續處理任務，重要動作前會要求核准。這次是地區擴展，公告沒有列出台灣的開放時間；若追蹤台灣可用性，目前仍需等待 Meta 的本地公告。 |

## 快覽
| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 3 | [Gemini API：對話中途更新系統指令與工具](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/) | Google 於 12/3 在 Gemini Interactions API 提供公開預覽：長對話進行中可改系統指令、增刪函式工具，並保留先前回合的快取，降低重新處理歷史內容造成的延遲與費用。Google 明確提醒這些設定只負責引導代理，後端仍須逐次授權工具呼叫，也不能把不可信的使用者或外部內容放進 system_input。 |

## 趨勢

| 主題 | 關聯工具 | 一句話重點 | 驗證重點 |
|---|---|---|---|
| 代理能執行更多事，權限控制也得跟著進到流程裡 | [Meta Muse](#item-02) · [Gemini API 對話中途指令](#item-03) | Muse 在使用者核准後代辦跨服務任務，Gemini API 則讓開發者在長對話中動態調整可用工具與規則；控制權開始成為代理流程的一部分。 | 測試每次授權是否清楚、規則變更後舊權限是否確實撤回，以及後端是否獨立檢查每次工具呼叫。 |
| 語音辨識模型朝可部署、可接入代理流程發展 | [Cohere Transcribe 2](#item-01) · [Gemini API 對話中途指令](#item-03) | Cohere 把語音轉文字做成可自架的模型，Gemini API 則能在對話中調整代理指令與工具；開發者可分別選擇輸入辨識與後續代理控制元件。 | 用相同音檔比較繁中口音辨識、時間戳和轉錄修正率，再檢查下游代理是否只在授權後執行工具。 |

## 來源
- [Cohere：Transcribe 2 官方發布文章](https://cohere.com/blog/transcribe-2)
- [Cohere：Transcribe 2 技術規格、支援語言與取得方式](https://docs.cohere.com/v2/changelog)
- [Meta：Meet Muse: Your Personal AI Agent, Now in the EU（2026-12-07）](https://about.fb.com/news/2026/12/meet-muse-your-personal-ai-agent-now-in-the-eu/)
- [Google：Introducing mid-conversation instructions in the Gemini API（2026-12-03）](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)
