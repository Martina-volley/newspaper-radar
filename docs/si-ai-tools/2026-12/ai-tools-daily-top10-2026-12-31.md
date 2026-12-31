# SI 的 AI 工具選報

更新日期：2026-12-31（Asia/Taipei）

觀察窗口：聚焦 12/30 的圖像生成編輯、即時語音辨識與本機部署更新。Qwen-Image-3.5 的「百輪編輯」與一致性描述屬官方宣稱；MiniCPM-o 5.5 權重於 12/29 開源，本期追蹤其 12/30 桌面執行方式更新。

## 焦點

| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 1 | [Qwen-Image-3.5：把多輪圖像編輯放進同一模型](https://qwen.ai/blog?id=qwen-image-3.5) | Qwen 於 12/30 發布 Qwen-Image-3.5，支援文字生圖、圖片編輯、最多 10 張參考圖與原生透明 RGBA 輸出。官方稱能在超過 100 輪修改中保留未指定區域的一致性；這是發布方描述，還需要用長編修任務驗證文字、人物與細節是否穩定。模型已列入 Alibaba Cloud Model Studio，但文件列出的部署區域和服務範圍不同；先確認帳戶所在區域能否呼叫，再用同一組海報或商品圖逐輪測試改動範圍、中文字與透明背景。 |

## 選讀

| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 2 | [Qwen-Audio-4-ASR-Streaming：加入即時說話者辨識](https://www.alibabacloud.com/help/en/model-studio/newly-released-models) | 阿里雲 12/30 更新串流語音辨識服務，新增可選的即時說話者標記；官方文件也列出增量轉錄、重疊語音、多語與中文方言、熱詞等能力。會議或客服流程可邊收音邊分段整理，但多人插話、專有名詞和方言混說仍需用真實錄音核對。建議先比較開啟與關閉說話者標記時的延遲、錯字和分段一致性，並確認服務區域。 |
| 3 | [MiniCPM-o 5.5／CPM-o Desktop：Apple Silicon 一鍵本機執行](https://github.com/OpenBMB/CPM-o-Desktop) | OpenBMB 於 12/30 更新 CPM-o Desktop，提供 Apple Silicon 上一鍵執行 MiniCPM-o 5.5 Q4_K_M 的路徑，建議 32 GB 統一記憶體；下載約 23 GiB，另需預留轉換空間。模型權重在 12/29 才開源，這次更新把完整部署流程往桌面實用化推進。它支援即時音視訊互動與工具呼叫，但「可啟動」不等於本機長時間穩定；先以短會議和單一工具任務檢查記憶體、延遲、打斷回應和工具結果。 |

## 快覽

| 排名 | 工具 | 更新與觀察 |
|---|---|---|

## 趨勢

| 主題 | 關聯工具 | 一句話重點 | 驗證重點 |
|---|---|---|---|
| 多模態能力開始接上可操作的內容流程 | [Qwen-Image-3.5](#item-01) · [Qwen-Audio-4-ASR-Streaming](#item-02) · [MiniCPM-o 5.5／CPM-o Desktop](#item-03) | 圖像編修、即時語音整理與本機影音代理分別處理內容流程的不同環節，選型時要看連續修改、說話者辨識與端側執行是否真能接進既有工作。 | 同一批素材測長輪編修與文字保留；用會議錄音核對分段和方言；在目標 Mac 上量測記憶體、回應時間及工具任務完成率。 |

## 來源

- [Qwen：Qwen-Image-3.5: From Generation to the 100th Edit（2026-12-30）](https://qwen.ai/blog?id=qwen-image-3.5)
- [Alibaba Cloud Model Studio：Qwen-Image-3.5 模型文件與部署區域](https://www.alibabacloud.com/help/en/model-studio/qwen-image-3-5)
- [Alibaba Cloud Model Studio：模型上架與更新（Qwen-Audio-4-ASR-Streaming，2026-12-30）](https://www.alibabacloud.com/help/en/model-studio/newly-released-models)
- [OpenBMB：MiniCPM-o 官方模型文件與 12/29 開源公告](https://github.com/OpenBMB/MiniCPM-o/blob/main/README_zh.md)
- [OpenBMB：CPM-o Desktop 更新、硬體建議與本機執行方式](https://github.com/OpenBMB/CPM-o-Desktop)
