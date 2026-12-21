# SI 的 AI 工具選報

更新日期：2026-12-21（Asia/Taipei）

觀察窗口：週末回看 12/18 的官方發布，整理三種不同部署取向的模型：本機開放權重、即時影音互動與高量雲端工作流。

## 焦點

| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 1 | [Muse Glimmer 1.5：面向本機代理與程式工作的多模態開放權重模型](https://research.meta.ai/blog/muse-glimmer-1-5) | Meta 於 12/18 發布 300 億參數的 Muse Glimmer 1.5，主打代理與程式工作，提供完整權重與 INT4、NVFP4 量化版本，採 Apache 2.0，另釋出本機推論套件。Meta 稱它可在單張消費級 GPU 或相容 Mac 上執行；這是發布方描述，實際需求會隨精度、上下文長度與執行環境改變。官方表列量化權重加 100 萬 token KV cache 約需 22 GiB，尚未包含額外運算緩衝區。先用自己的硬體與程式任務試跑，量測記憶體、速度、工具呼叫成功率與量化後品質，再決定部署規格。 |

## 選讀

| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 2 | [GPT-Live-1.2：可同步聽、說與觀看即時影像的語音模型](https://openai.com/index/introducing-gpt-live-1-2/) | OpenAI 於 12/18 發布 GPT-Live-1.2，讓模型在語音對話中持續處理手機相機畫面或螢幕分享；API 也支援全雙工影音。Plus、Pro、Business、Enterprise 可在 iOS／Android 使用即時影像與螢幕分享；Free 與 Go 的語音則使用不含即時影像的 GPT-Live-1.2 Quip。官方提到新增 15 種聲線，並公布自家基準結果；這些數字不是獨立評測。若用於現場指引，應先測中文口音、打斷與延遲，並確認影像分享的權限及帳號方案。 |
| 3 | [Gemini Helium：面向高量工作與多步驟任務的模型](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) | Google 於 12/18 推出 Gemini Helium，提供 100 萬 token 上下文，面向高量工作、程式開發及平行子代理流程；官方列價為每百萬輸入 token 1.50 美元、輸出 7.50 美元，並稱預設思考設定下較 Gemini Hydrogen 少用逾 40% 輸出 token。API、AI Studio、Antigravity、Gemini app 等入口開始推出，部分產品依帳號逐步開放。 token 節省與內部程式測試結果均為 Google 公布，不能直接視為個別工作負載的成本或品質保證；建議以相同任務比較輸出品質、延遲、token 使用量及實際帳單。 |

## 快覽

| 排名 | 工具 | 更新與觀察 |
|---|---|---|

## 趨勢

| 主題 | 關聯工具 | 一句話重點 | 驗證重點 |
|---|---|---|---|
| 模型部署開始依工作場景分流 | [Muse Glimmer 1.5](#item-01) · [GPT-Live-1.2](#item-02) · [Gemini Helium](#item-03) | 三項更新分別押注本機代理、即時影音互動與高量雲端工作流，模型選擇正從單看能力轉向同時衡量部署位置、互動型態與單位成本。 | 在同一組代表性任務上測品質、延遲、記憶體與費用；另核對本機硬體／量化限制、即時影像方案資格和各產品的實際開放狀態。 |

## 來源

- [Meta：Muse Glimmer 1.5 發布公告與本機部署規格（2026-12-18）](https://research.meta.ai/blog/muse-glimmer-1-5)
- [Meta：Muse Glimmer 1.5 模型頁](https://dev.meta.ai/models/muse-glimmer)
- [OpenAI：Introducing GPT-Live-1.2 with full-duplex video（2026-12-18）](https://openai.com/index/introducing-gpt-live-1-2/)
- [OpenAI：GPT-Live-1.2 system card](https://deploymentsafety.openai.com/gpt-live-1-2/alignment)
- [Google：Introducing Gemini Helium（2026-12-18）](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
- [Google DeepMind：Gemini Helium model card](https://deepmind.google/models/model-cards/gemini-helium/)
