# SI 的 AI 工具選報

更新日期：2026-12-03（Asia/Taipei）

觀察窗口：以 12/2 Ai2 新發布的 MolmoWeb 2 為主，並追蹤 AWS 於 12/1 公布的 Amazon Ergo 與 Greenlight。後兩項屬前一日發布的模型與代理治理工具，本期首次整理；廠商效能數據仍須以自有工作負載驗證。

## 焦點

| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 1 | [Ai2 MolmoWeb 2：開放訓練流程的網頁操作代理](https://huggingface.co/blog/allenai/molmoweb2) | Ai2 於 12/2 發布 4B、9B、27B 三種視覺網頁代理，並公開模型權重、訓練資料、程式碼與評測工具；訓練流程先做監督微調，再以真實網站任務進行強化學習。Ai2 報告稱，27B 在 Online-Mind2Web 的成功率從微調後 64.8% 提升至強化學習後 75.3%，這是發布方自己的評測，網站變動和評分方式也會影響結果。適合想自行檢查或調整瀏覽代理的團隊；先用不含登入、付款或敏感資料的網站任務，測試是否能在非美國網站與自家流程穩定完成。 |

## 選讀

| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 2 | [Amazon Ergo 1.0：開放權重程式與代理模型](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html) | AWS 於 12/1 將 Ergo 1.0 上架 Bedrock，定位為程式工程與代理任務模型；官方規格為 1M 上下文、最多 128K 輸出，權重可下載自架。Bedrock 全球跨區推論的牌價為每百萬輸入 token 1 美元、輸出 3 美元；台灣 ap-east-2 列在 Global 可用區域，但不支援單一區域推論，須先確認資料路由是否符合要求。這些規格和 AWS 自行公布的速度、效能數據不能代替實測；建議拿固定程式修正任務比較成功率、延遲、token 費用及部署成本。 |

## 快覽

| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 3 | [AWS Greenlight：代理行動前的政策檢查預覽](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview/) | AWS 於 12/1 開放 Greenlight 預覽，先從文件和代理執行紀錄草擬規則，讓管理者審核，再在代理外部以確定性檢查逐次攔截不符政策的工具呼叫；可作為 Kiro 功能或 Claude Code、Codex 外掛使用。它不能取代權限設計和實際風險審查，且目前只在公告列出的 AWS 區域提供，當中包括雪梨、沒有台灣。試用時應先確認政策是否完整、合法任務是否被誤擋，以及被拒絕的操作是否有可查紀錄。 |

## 趨勢

| 主題 | 關聯工具 | 一句話重點 | 驗證重點 |
|---|---|---|---|
| 開放代理逐步從模型延伸到可檢查的訓練方式 | [MolmoWeb 2](#item-01) · [Amazon Ergo](#item-02) | MolmoWeb 2 公開網頁代理的權重與訓練流程，Ergo 則提供可自架的程式代理模型；選擇開始包含能否依自己的資料與流程調整。 | 檢查模型授權、硬體需求、網站／程式任務成功率，以及更換模型後的人工修正時間。 |
| 代理自主度提高，也需要在執行時設好邊界 | [MolmoWeb 2](#item-01) · [AWS Greenlight](#item-03) | MolmoWeb 2 透過訓練改善長流程瀏覽與拒絕表現，Greenlight 則在每次工具呼叫前依核准規則檢查；模型行為與外部政策控制解決的是不同風險。 | 用無害與越權測例檢查代理是否誤做、漏做或被錯誤攔截，並確認規則來源、審核紀錄和部署區域。 |

## 來源

- [Hugging Face / Ai2：Introducing MolmoWeb 2（2026-12-02）](https://huggingface.co/blog/allenai/molmoweb2)
- [Ai2：MolmoWeb 2 技術報告](https://allenai.org/papers/molmoweb2)
- [AWS Bedrock：Amazon Ergo 1.0 模型卡、規格、區域與功能](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html)
- [AWS：Amazon Ergo 發布公告（2026-12-01）](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/)
- [AWS：Amazon Ergo 定價](https://aws.amazon.com/products/ergo/pricing/)
- [AWS：Greenlight 預覽公告與支援區域（2026-12-01）](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview/)
