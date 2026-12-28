# SI 的 AI 工具選報

更新日期：2026-12-28（Asia/Taipei）

觀察窗口：聚焦 12/26–12/27 的官方模型與開源專案更新，並把 12/24 的 Hy4.1 flash 作為同類模型比較。兩款模型的評測數字均來自發布方，Hermes 新版則是 canary 預發布版。

## 焦點

| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 1 | [Ant Ling-3.3-flash：長上下文多模態開放權重模型](https://www.antgroup.com/en/news-media/press-releases/1798263000000) | Ant Group 12/26 發布 Ling-3.3-flash，採 MIT 授權，支援文字、圖片與影片，原生提供 100 萬 token 上下文，並可經 API 使用。Ant 稱同參數規模下，此版在代理任務和推論效率較 Ling-3.2-flash 提升，並引用 Artificial Analysis Intelligence Index 41 分；這些是廠商公告中的指標，實際結果受提示、硬體與評測條件影響。它值得關注的是長上下文多模態與代理流程同時開放給開發者。先核對模型卡和實際權重，再以自家跨工具任務比較成功率、延遲、VRAM、成本與授權適用範圍。 |

## 選讀

| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 2 | [Hermes Agent v1.1.1：加入排程工作的 canary 版本](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261227T064431Z-v1.1.1) | Nous Research 12/27 發布 Hermes Agent v1.1.1 的 canary，更新包含可把完成的工作設成定期重跑、改善 GPT 模型按要求實際修正而非只描述修正，以及記憶目錄與對話搜尋的改動。它擴大了個人代理的排程與持續工作能力，但此版標示為預發布，不能直接當成穩定版承諾。可在隔離設定檔先測排程重啟、重複執行是否產生副作用、權限確認和任務失敗時的通知。 |
| 3 | [Tencent Hy4.1 flash：支援圖片與長上下文的開放權重模型](https://github.com/Tencent-Hunyuan/Hy4.1-flash) | Tencent 12/24 更新 Hy4.1 flash 並釋出 BF16 與 INT4 權重；模型接受文字與圖片，支援 100 萬 token 上下文，官方列出的活躍參數約 12B，並支援 vLLM、SGLang 等部署路徑。Tencent 在模型庫公布的 OSWorld 2.1 電腦操作成功率為 74.9%，較 Hy4 flash 高 6.8 個百分點，這是發布方自測，且需要相同任務與環境才能比較。權重採 Tencent Hy License，不能只看「開放權重」就假設可無限制商用；部署前需核對授權、硬體需求、中文文件任務和工具呼叫穩定性。 |

## 快覽

| 排名 | 工具 | 更新與觀察 |
|---|---|---|

## 趨勢

| 主題 | 關聯工具 | 一句話重點 | 驗證重點 |
|---|---|---|---|
| 代理產品的能力分布在模型與執行框架兩端 | [Ling-3.3-flash](#item-01) · [Hermes Agent v1.1.1](#item-02) | Ling 提供多模態長上下文模型能力，Hermes 把代理工作接到記憶、工具和排程；單看模型分數無法代表整條工作流程能可靠完成。 | 用同一組任務測端到端完成率、工具錯誤、成本與恢復能力；canary 僅在隔離環境試跑。 |
| 開放權重不等於部署條件一致 | [Ling-3.3-flash](#item-01) · [Hy4.1 flash](#item-03) | 兩者都提供長上下文模型權重，但輸入模態、授權條款和模型規格不同，應按工作負載與使用權限選型。 | 比對 MIT 與 Tencent Hy License 條款、部署框架支援、顯存需求及圖片／影片任務品質。 |

## 來源

- [Ant Group：Open-Sources Ling-3.3-flash（2026-12-26）](https://www.antgroup.com/en/news-media/press-releases/1798263000000)
- [Ant Ling 官方文件：Ling-3.3-flash 發布紀錄](https://developer.ant-ling.com/en/docs/getting-started/changelog)
- [NousResearch：Hermes Agent v1.1.1 canary（2026-12-27）](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261227T064431Z-v1.1.1)
- [Tencent Hunyuan：Hy4.1 flash 模型庫、部署與授權資訊](https://github.com/Tencent-Hunyuan/Hy4.1-flash)
- [Tencent Hunyuan：Hy 模型更新頁（Hy4.1 flash，2026-12-24）](https://hunyuan.tencent.com/model/hy-model)
