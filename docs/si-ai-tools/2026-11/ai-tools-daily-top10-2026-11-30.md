# SI 的 AI 工具選報

更新日期：2026-11-30（Asia/Taipei）

觀察窗口：11/29 大型模型新發布消息較少，本期回看 11/26–27 有官方資料的三項更新。供應商公告與模型卡可確認發布資訊、功能和規格；文中涉及榜單排名的內容會標明是模型卡引用的廠商資料，仍需自行測試驗證。

## 焦點

| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 1 | [GigaChat 4：708B 與 37B 開放權重模型](https://huggingface.co/collections/ai-sage/gigachat-4) | Sber 於 11/26 發表 GigaChat 4，並公開 708B（每 token 啟用 41B）與 37B（啟用 4B）兩種 MoE 權重，模型卡列 MIT 授權；功能涵蓋多語對話、長文件、工具呼叫與多步代理任務。要留意「開放權重」不等於容易本機部署：708B BF16 權重需要極高記憶體與多卡配置，試用可先從較小的 37B 版本或量化版本開始。模型卡中的效能描述仍應以自有語言、工具呼叫與長文任務集測試，並確認實際部署所需的程式相容性。 |

## 選讀

| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 2 | [混元 Hy3D 3.6：圖像生成 3D 模型](https://cloud.tencent.com/document/product/1823/141364) | 騰訊雲於 11/27 公布 Hy3D 3.6，TokenHub API 已列出 `hy-3d-3.6`，可由文字或圖片生成 3D，支援 PBR 材質與最高 8K 貼圖；官方開發者文章稱目標面數最高 200 萬。這是雲端 API 工作流，請先核對計費、資料上傳與商用條款；宣稱的規格不代表每次輸出都能直接生產使用。建議用自有參考圖測網格完整度、貼圖接縫、面數控制，以及匯入 Blender、遊戲引擎或切片軟體後的可編輯性。 |

## 快覽

| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 3 | [Ming Image 0.2 Design：開放權重視覺設計模型](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design) | inclusionAI 的模型卡近期上架 6B 設計圖像生成模型，主打複雜構圖、光線與文字呈現，列出電商主視覺、UI 草稿和空間設計等用途，採 MIT 授權。模型卡引用 Artificial Analysis 截至 11/25 的榜單，稱其為整體文字生圖開放權重模型第一；這是模型發布方引用的初步評測，並非本期獨立重測。模型卡列出的驗證硬體為單張 80 GiB CUDA GPU；自行部署前先確認顯存與中文文字、版面準確度。可編輯圖層是舊版 0.1 Design-Layer 功能，不應與本次 0.2 Design 混為一談。 |

## 趨勢

| 主題 | 關聯工具 | 一句話重點 | 驗證重點 |
|---|---|---|---|
| 開放權重從通用模型延伸到創作工具 | [GigaChat 4](#item-01) · [Ming Image 0.2 Design](#item-03) | 文字模型與視覺設計模型都更容易取得權重，但實際部署門檻仍由模型規模、GPU 記憶體和工具鏈相容性決定。 | 依工作負載測試量化後的品質、延遲和記憶體；另確認模型授權、相依程式及輸出商用條件。 |
| 生成式 AI 正把靜態概念稿推向可編修的數位素材 | [Ming Image 0.2 Design](#item-03) · [混元 Hy3D 3.6](#item-02) | 圖像設計與圖像轉 3D 開始銜接創作流程，真正的效率差異要看產物能否進入後續設計或製作軟體。 | 用同一批需求檢查文字正確性、版面可控性、網格與貼圖品質、匯出格式及人工修整時間。 |

## 來源

- [Sber：發布 GigaChat 4（2026-11-26，俄文）](https://www.sberbank.com/ru/news-and-media/press-releases/article?blockID=7&lang=ru&newsID=64476fc5-50de-4287-b772-bc5e9276a1b5&regionID=77&type=NEWS)
- [Sber：發布 GigaChat 4 37B（2026-11-26，俄文）](https://www.sberbank.com/ru/news-and-media/press-releases/article?blockID=7&lang=ru&newsID=c2fa347a-81d3-4f70-a7f4-96d52478a7e8&regionID=77&type=NEWS)
- [Hugging Face：GigaChat 4 模型系列與規格](https://huggingface.co/collections/ai-sage/gigachat-4)
- [騰訊雲：Hy3D 3.6 開發者介紹（2026-11-27）](https://developer.cloud.tencent.com/article/2795594)
- [騰訊雲 TokenHub：HY-3D-3.6 API 指南](https://cloud.tencent.com/document/product/1823/141364)
- [inclusionAI：Ming Image 0.2 Design 模型卡與榜單說明](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design/blob/main/README.md)
