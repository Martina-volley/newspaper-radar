# SI 的 AI 工具選報

更新日期：2026-12-17（Asia/Taipei）

觀察窗口：整理 12/16 的 Google 官方模型發布。兩項產品分別強化即時多模態互動與資安防禦，開放對象也不同：開發者可試用 Live 模型，Titanium 則限通過審核的資安夥伴。

## 焦點
| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 1 | [Gemini Live 1 與 Live Duplex 1：即時語音、影像與全雙工對話](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) | Google 於 12/16 發布兩款即時對話模型：Live 1 面向可大規模部署的語音代理，官方列出 70 多種語言與 2,000 多種聲線；Live Duplex 1 可同時聽、說、看，能在對話中接話或被使用者打斷，但目前主要針對英文最佳化。兩者已可在 Google AI Studio 與 Live Interactions API 試用，Live 1 也開始進入 Gemini 手機版。Google 稱快取輸入可享 95% 折扣；實際延遲、語言表現和費用仍應以自己的語音流程測量，尤其確認 Duplex 的中文互動品質與視訊權限。 |

## 選讀
| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 2 | [Gemini Titanium：限核准資安夥伴使用的防禦模型](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) | Google 於 12/16 公布 Titanium，定位於漏洞發現與驗證、修補、惡意程式分析及安全營運等防禦工作；目前只透過 Fairwind Beacon 提供給通過審核的關鍵基礎設施營運者、盟國政府及授權的紅隊與資安研究機構，不是一般帳號可自行啟用的模型。公告中的資安基準與效能比較由 Google 發布，外部採用前仍需獨立重現。若符合資格，可在隔離環境先評估漏洞回報的可重現性、修補品質與人工覆核流程。 |

## 快覽
| 排名 | 工具 | 更新與觀察 |
|---|---|---|

## 趨勢
| 主題 | 關聯工具 | 一句話重點 | 驗證重點 |
|---|---|---|---|
| 專用模型把能力與使用門檻一起設計 | [Gemini Live 1／Live Duplex 1](#item-01) · [Gemini Titanium](#item-02) | Google 一邊把即時多模態對話開給開發者測試，一邊將高階資安能力限於審核過的防禦組織，顯示模型用途愈專門，部署範圍與治理條件也愈需要一併評估。 | Live 模型測語言、打斷反應、媒體權限與費用；Titanium 核對資格、漏洞證據、修補可用性及人工覆核。 |

## 來源
- [Google：Gemini Live 1 與 Gemini Live Duplex 1（2026-12-16）](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/)
- [Google：Gemini Titanium 與 Fairwind Beacon（2026-12-16）](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)
