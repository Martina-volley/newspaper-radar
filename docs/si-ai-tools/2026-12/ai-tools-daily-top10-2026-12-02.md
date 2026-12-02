# SI 的 AI 工具選報

更新日期：2026-12-02（Asia/Taipei）

觀察窗口：聚焦近期新模型與工作型 AI 產品。StepFun 的 Step 5 於 12/1 公布；AWS Quick Docs 在 11/29 宣布進入預覽，並表示 12 月起陸續開放，因此列入本期追蹤。兩項都仍需以實際工作流程驗證效果與可用範圍。

## 焦點

| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 1 | [StepFun Step 5：百萬上下文旗艦模型](https://platform.stepfun.ai/docs/en/guides/models/step-5) | StepFun 於 12/1 推出 Step 5 API 模型，官方文件列出 1M 上下文、文字／圖片／影片輸入、最多 64K 輸出，以及工具呼叫、結構化 JSON 和五段推理強度設定。這讓它可納入長文件、多模態和代理任務的測試候選；但功能規格不等於實際任務品質，長上下文也不代表所有內容都能穩定取用。建議以同一組長文件與工具任務，和現行模型比較完成率、延遲及總 token 費用。 |

## 選讀

| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 2 | [AWS Quick Docs：AI 代理協作編修文件預覽](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-quick-docs-preview/) | AWS 於 11/29 宣布 Quick Docs 預覽，將 Quick 與專家代理放進文件工作區，協助協作編寫、檢查事實並提出帶來源的修改；AWS 表示預覽自 12 月起逐步提供。這把代理放進共同編修流程，重點是建議能否追溯和由人員審核。公告列出的區域包括美東、美西、愛爾蘭、倫敦與雪梨，台灣目前不在清單內；還須管理員登記並等待授權。 |

## 快覽

本期可查核且具近期變化的工具更新共 2 則；其餘候選未找到足以支持產品狀態或功能細節的官方資料，因此不湊滿十則。

## 趨勢

| 主題 | 關聯工具 | 一句話重點 | 驗證重點 |
|---|---|---|---|
| 代理開始進入可持續工作的流程 | [StepFun Step 5](#item-01) · [AWS Quick Docs](#item-02) | Step 5 提供可呼叫工具的模型能力，Quick Docs 則把代理放進文件協作；產品競爭逐漸從「能回答」延伸到「能在工作流程中接續完成任務」。 | 用固定任務檢查工具呼叫成功率、人工審核點、引用來源是否能追溯，以及不同地區和帳號是否實際可用。 |
| 代理能力需要同時看品質與使用成本 | [StepFun Step 5](#item-01) · [AWS Quick Docs](#item-02) | 模型端的推理與長上下文會增加執行成本，工作區端則需要投入審核；只看模型規格或代理演示，都不足以判斷整體效益。 | Step 5 按官方計價資料估算輸入、快取與輸出 token；Quick Docs 則以修改準確度、引用完整性和人工修訂時間做小規模實測。 |

## 來源

- [StepFun 官方模型文件：Step 5 規格與 API 能力](https://platform.stepfun.ai/docs/en/guides/models/step-5)
- [StepFun 官方定價文件：模型 token 費率](https://platform.stepfun.ai/docs/en/guides/pricing/details)
- [StepFun：Step 5 官方發布頁](https://www.stepfun.com/step-5)
- [AWS What's New：Quick Docs 預覽、功能與開放區域（2026-11-29）](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-quick-docs-preview/)
