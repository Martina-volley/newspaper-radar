# SI 的 AI 工具選報

更新日期：2026-12-09（Asia/Taipei）

觀察窗口：本期聚焦 Google 與 Meta 於 12/8 發布的圖像模型及小型代理模型更新；Cohere 12/7 的語音辨識模型列入選讀追蹤。廠商公布的效能與排行榜數據均標示為其自測結果，採用前宜以實際任務驗證。

## 焦點
| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 1 | [Nano Banana 3：可逐物件修改的圖像模型](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) | Google 於 12/8 發布 Nano Banana 3，新增物件選取與局部編修、分層、透明背景、字體與色彩控制，並強化多輪編輯中的主體一致性；同一模型已逐步進入 Gemini、AI Studio、Gemini API 等服務。對需要反覆修圖的流程，這比一次生成的畫質更值得測；實測時用同一張圖連續改文字、位置和顏色，檢查未選區域是否保持不變。 |

## 選讀
| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 2 | [Muse Ember 1.1：面向代理子任務的效率更新](https://research.meta.ai/blog/muse-ember-1-1) | Meta 於 12/8 發布 Muse Ember 1.1，定位為代理常用子任務、程式編寫與文件理解模型。Meta 表示 256K 上下文下的每 token 成本接近舊版 48K 情境，快取輸入降價 50%、新輸入與輸出降價 30%，且取消長上下文加價；這些效能與競品分數屬 Meta 測試，模型目前可在多個 API／平台使用，免費期間至 12/15。建議測試長上下文任務的實際延遲、快取命中率與總成本，再比較品質是否符合需求。 |

## 快覽
| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 3 | [Cohere Transcribe 2 與 Transcribe 2 Nano：開放權重語音辨識](https://cohere.com/blog/transcribe-2) | Cohere 於 12/7 發布 2B 與 450M 兩種語音轉文字模型，採 Apache 2.0，支援中文（普通話）等 14 種語言、自動辨識語言、逐字時間戳及逐字／清理兩種轉錄模式。Cohere 稱 Nano 僅為舊版四分之一大小，並在其測試的多項基準有競爭力；先用台灣口音、多人交談與背景噪音測試，並確認本機部署所需資源。 |

## 趨勢

| 主題 | 關聯工具 | 一句話重點 | 驗證重點 |
|---|---|---|---|
| 模型更新開始針對工作流程中的反覆步驟優化 | [Nano Banana 3](#item-01) · [Muse Ember 1.1](#item-02) · [Cohere Transcribe 2](#item-03) | Nano Banana 3 專注保留畫面其餘部分的局部修改，Muse Ember 1.1 著重代理的高頻子任務，Cohere Transcribe 則提供可部署的語音輸入；比較重點逐漸落在能否穩定完成流程中的特定環節。 | 以實際工作樣本測連續編修一致性、長上下文任務品質、辨識錯誤率與每項任務的總成本。 |

## 來源
- [Google：Nano Banana 3 brings precise creative control to your images（2026-12-08）](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)
- [Google：Nano Banana 3 在 Gemini App 的圖像編輯更新（2026-12-08）](https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/)
- [Meta：Muse Ember 1.1 官方發布與可用範圍（2026-12-08）](https://research.meta.ai/blog/muse-ember-1-1)
- [Cohere：Transcribe 2 官方發布文章](https://cohere.com/blog/transcribe-2)
- [Cohere：Transcribe 2 技術規格、語言與取得方式](https://docs.cohere.com/v2/changelog)
