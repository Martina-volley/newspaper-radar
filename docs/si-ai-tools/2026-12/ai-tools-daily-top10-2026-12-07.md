# SI 的 AI 工具選報

更新日期：2026-12-07（Asia/Taipei）

觀察窗口：本期以 12/4 的開放模型與 Codex 功能更新為主，補入 12/3 的 ChatGPT 財務工具更新；Google 12/2 的即時語音模型列作延伸觀察。各項均按原公告日期標示。

## 焦點
| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 1 | [Qwen4-35B-A3B：支援百萬上下文的開放多模態模型](https://github.com/QwenLM/Qwen4) | Qwen 團隊於 12/4 開放 Qwen4-35B-A3B 權重，支援文字、圖片和影片輸入、1M token 上下文，採 Apache-2.0 授權，並已列入多個推論框架。要留意 35B 主模型之外還有約 20.5B 的逐層 n-gram embedding，總參數約 56B、每 token 啟用約 3.8B；「3.8B active」不代表硬體只需容納 3.8B。適合評估自架多模態或長文件流程，先確認量化版本的記憶體需求，再以自有影片和長上下文任務比較品質、速度及部署成本。 |

## 選讀
| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 2 | [Codex Composer predictions：回覆後提供下一步建議](https://help.openai.com/en/articles/6825453-chatgpt-release-notes) | OpenAI 於 12/4 宣布 Composer predictions 結束測試階段。Codex 桌面版的個人 Pro 使用者可在本機與 SSH 工作串看到下一步建議，點選後仍可編輯再送出；雲端工作串及 ChatGPT Work 則逐步開放。建議在重複操作和多步驟編輯任務中觀察建議是否貼合上下文，以及是否減少輸入但不增加誤送。 |

## 快覽
| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 3 | [ChatGPT Tax Checkup：協助整理報稅資料與估算](https://help.openai.com/en/articles/6825453-chatgpt-release-notes) | OpenAI 於 12/3 開始向美國符合資格的 Free、Go、Plus、Pro 使用者推出 Tax Checkup，可用已有資料整理報稅資訊並估算應繳或可退金額；不需先提供稅務文件或連結銀行帳戶。它不會代為申報或付款，估算需對照實際紀錄；涉及個人稅務決策時仍應向合格專業人士確認。 |
| 4 | [Gemini 4 Live 與 Live Translate：即時語音互動和翻譯](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/) | Google 於 12/2 發布兩款即時音訊模型：Gemini 4 Live 主打語音對話、即時視覺和工具任務；Live Translate 則支援 70 多種語言的即時語音翻譯。Google 表示 Translate Android／iOS 正全球推出，可搭配耳機使用；模型延遲與準確度數據來自 Google 自行評測，功能採分批推出。測試時應確認帳號是否已取得功能、目標語言組合的翻譯品質，以及多人或背景噪音情境下的等待時間。 |

## 趨勢

| 主題 | 關聯工具 | 一句話重點 | 驗證重點 |
|---|---|---|---|
| AI 逐步嵌入工作流程，保留人工確認 | [Codex Composer predictions](#item-02) · [ChatGPT Tax Checkup](#item-03) | Composer 先提出可編輯的下一步，Tax Checkup 協助彙整與估算但不代替申報；兩者都把 AI 放進既有工作流程，讓使用者保有最後確認權。 | 檢查建議是否可修改、估算依據是否清楚，並確認高影響操作前仍有人工覆核。 |
| 多模態能力同時走向可自架模型與即時雲端服務 | [Qwen4-35B-A3B](#item-01) · [Gemini 4 Live／Live Translate](#item-04) | Qwen4 提供可下載的文字、圖片與影片模型，Google 則把語音翻譯和即時視覺接入消費者產品與 API；選型開始取決於資料位置、延遲和硬體成本。 | 用相同語言、圖片或影片樣本檢查辨識品質、延遲、硬體需求、資料是否離開本機和帳號權限。 |

## 來源
- [Qwen 團隊：Qwen4 官方程式庫與 12/4 發布資訊](https://github.com/QwenLM/Qwen4)
- [Hugging Face × Qwen 團隊：Qwen4-35B-A3B 規格與推論支援](https://huggingface.co/blog/qwen4)
- [OpenAI Help Center：ChatGPT release notes（12/4 Composer predictions、12/3 Tax Checkup）](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)
- [Google：Gemini 4 Live 與 Gemini 4 Live Translate（2026-12-02）](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/)
