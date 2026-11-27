# SI 的 AI 工具選報

更新日期：2026-11-26（Asia/Taipei）

觀察窗口：以 11/25 更新為主，並納入 11/23–24 的模型與 API 新功能；近期大型模型發布較少，因此聚焦可直接試用的模型能力、臨床 API 設定與企業用量政策。供應商自評數據不等同獨立測試。

## 焦點

| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 1 | [GitHub Copilot code review：預設改由組織付費](https://github.blog/changelog/2026-11-25-copilot-code-review-billing-will-default-to-the-organization/) | GitHub 於 11/25 公告，若組織尚未選擇 Copilot code review 的付款方式，12/30 起有付費 Copilot 授權的成員所觸發審查將預設由儲存庫所屬組織支付；已有設定者維持原選擇。組織付費須啟用 AI Credits 付費用量，可能增加支出。管理員應先檢查企業與組織層級設定、AI Credits 及預算告警，再決定維持 Member 或採用 Organization，並以審查量估算月成本。 | 

## 選讀

| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 2 | [GPT-6.2：進入 ChatGPT 對話分頁](https://help.openai.com/en/articles/6825453-chatgpt-release-notes) | OpenAI 於 11/23 開始向 Plus、Pro、Business、Enterprise 全球推出對話專用的 GPT-6.2；此更新只影響 Chat，Work 與 Codex 使用的模型不變，Enterprise 仍受管理員設定影響。OpenAI 公布的內部評測顯示影像理解與複雜指令遵循分數提升，屬供應商測試結果。可用多條件比較、圖表解讀和需追問的任務實測，並確認帳戶是否已收到分批更新。 |
| 3 | [GLM-5.4：ZCode 加入 Loop Transformer 編碼模型](https://z.ai/blog/glm-5.4) | Z.ai 於 11/23 發布 GLM-5.4，稱其以重複執行共享層的 Loop Transformer 架構增加推理計算，並把程式能力延伸到影片、遊戲、3D 與機械設計；官方也承認模型可能陷入過長的「馬拉松思考」。ZCode 4.0.0 已將它加入 Coding Plan，含視覺能力；API 尚未推出，權重則表示待安全強化後才會開放。適合用同一個跨程式與視覺任務測試結果、延遲與用量，不宜把官方「相當於更大模型」的說法當成獨立排名。 |

## 快覽

| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 4 | [OpenAI Responses API：Healthcare 模型設定](https://developers.openai.com/api/docs/changelog) | OpenAI 於 11/24 為 Responses API 推出臨床用途設定，涵蓋 GPT-6.2 Astra、GPT-6.2 Sol、GPT-6 Astra 與 GPT-6.1 Sol；搭配 web search 時會查詢專用醫療來源索引。這是 API harness 與檢索配置，不代表模型可取代臨床判斷，也不表示所有資料處理與合規要求自動完成。開發者應先確認符合資格的帳戶與資料處理條件，再用具來源標註的臨床問題測試檢索、引用和拒答表現。 |
| 5 | [GitHub Copilot：用 agent skill 規劃舊系統現代化](https://github.blog/ai-and-ml/github-copilot/how-to-choose-the-next-safe-step-in-application-modernization/) | GitHub 於 11/25 分享一套先盤點依賴、建置與測試基線，再選擇小範圍改造並設定驗收門檻的方法，並提供可放入 repository 的 `doc-and-modernize` agent skill。案例包含四個公開應用；其中大型 ERP 案例明確止於經驗證的概念驗證，並非整套系統完成現代化。可先在非生產環境試用 skill，核對它能否留下可重現證據、保留既有行為並清楚標出尚未驗證的部分。 |

## 趨勢

| 主題 | 關聯工具 | 一句話重點 | 驗證重點 |
|---|---|---|---|
| 代理程式工作流開始把費用與人為驗收納入設計 | [Copilot code review 付款設定](#item-01) · [Copilot 現代化 agent skill](#item-05) | AI 代理逐步承接程式審查與舊系統改造後，團隊除了衡量產出，也得先界定誰付費、哪些證據過關以及何時由人決策。 | 以小型試點記錄每次代理執行的 AI Credits、人工覆核時間、測試基線與未通過原因。 |
| 模型能力擴大，部署入口與適用範圍仍各有限制 | [GPT-6.2 Chat](#item-02) · [GLM-5.4](#item-03) · [Healthcare API 設定](#item-04) | GPT-6.2 對話版、GLM-5.4 視覺編碼與醫療 API 設定分別面向不同情境；名稱相近或能力增加，不代表可在所有產品、地區或資料條件下直接使用。 | 逐項核實方案、帳戶 rollout、API 可用性與資料處理條件，再以目標任務比較品質、延遲、費用及錯誤處理。 |

## 來源

- [GitHub Changelog：Copilot code review billing will default to the organization（2026-11-25）](https://github.blog/changelog/2026-11-25-copilot-code-review-billing-will-default-to-the-organization/)
- [OpenAI Help Center：ChatGPT release notes（2026-11-23）](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)
- [OpenAI Deployment Safety Hub：GPT-6.2 in ChatGPT System Card（2026-11-23）](https://deploymentsafety.openai.com/gpt-6-2-chatgpt/preparedness-assessment)
- [Z.ai：GLM-5.4: Toward Generalized Coding with Our First Loop Transformer（2026-11-23）](https://z.ai/blog/glm-5.4)
- [ZCode Releases & Updates：4.0.0（2026-11-23）](https://zcode.z.ai/en/changelog)
- [OpenAI API Changelog：Healthcare model configurations（2026-11-24）](https://developers.openai.com/api/docs/changelog)
- [GitHub Blog：How to choose the next safe step in application modernization（2026-11-25）](https://github.blog/ai-and-ml/github-copilot/how-to-choose-the-next-safe-step-in-application-modernization/)
