# SI 的 AI 工具選報

更新日期：2026-11-27（Asia/Taipei）

觀察窗口：以 Anthropic 於 11/24–25 公布的 Claude 桌面應用與 MCP 更新為主，並納入 11/23 推出的 Claude Ship。近期值得追蹤的新工具集中在 Anthropic；其中多項仍為 beta 或分批開放，實際方案資格與管理員設定需個別確認。

## 焦點

| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 1 | [Claude Artifacts：安裝成 Mac／Windows 桌面應用](https://claude.com/resources/articles/install-as-app) | Anthropic 於 11/24 開始 beta rollout，Artifacts 可安裝為有獨立圖示與視窗的桌面應用，並可使用 Claude 與連接器；編輯原始 Artifact 後，安裝版也會更新。功能目前限 Claude Mac／Windows 桌面程式，需保持登入與連線；Docs、Slides、Sheets 等 Artifact 不支援安裝。應先用低敏感資料試做，留意每版都要重新授權，以及「完整電腦存取」可能執行程式或讀寫檔案；Anthropic 不會預先審查使用者安裝的應用。 |

## 選讀

| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 2 | [Claude 的 MCP：Skills、Tasks 與 Elicitation](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more) | Anthropic 於 11/24 將 Skills over MCP 推出公開 beta，讓 MCP 伺服器把領域操作指引和工具一起提供；Tasks 與 Elicitation 已正式推出，可交辦長時間工作，或在花費、刪除等動作前暫停向使用者確認。Pro、Max、Ultra 可使用；Team 需管理員開啟，Enterprise 尚待推出。File Uploads 仍是即將推出，尚不能當作現有功能。開發者可先測試耗時任務是否能回傳結果、敏感操作是否確實停下等待確認，並核對伺服器權限。 |

## 快覽

| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 3 | [Claude Ship：自動處理 PR 審查與修正](https://claude.com/resources/articles/introducing-claude-ship) | Anthropic 於 11/23 推出 Claude Ship beta，整合既有 Code Review 與兩個 beta 代理 PR Steward、Claude Approvals：前者處理 CI 失敗、衝突和審查意見，後者依團隊政策判斷哪些變更可核准。僅 Claude Team／Enterprise 的 GitHub 儲存庫可用，按 token 計費；組織可設支出上限，且不支援 Zero Data Retention、HIPAA 設定或客戶管理金鑰。官方建議先以 observe-only 模式觀察，不要直接讓 AI 決策成為合併門檻；試點時應抽查漏報、誤報、修正品質和每次 PR 費用。 |

## 趨勢

| 主題 | 關聯工具 | 一句話重點 | 驗證重點 |
|---|---|---|---|
| Claude 從對話產物走向可持續使用的應用與服務 | [Artifacts 桌面應用](#item-01) · [MCP Skills 與 Tasks](#item-02) | 桌面 Artifact 讓自製工具離開單次對話，MCP 則把操作知識、長任務與中途確認接入服務，兩者共同把 Claude 產物推向日常工作流程。 | 用非敏感任務檢查應用更新、權限提示與連接器存取範圍；確認長任務可中止、需確認的操作會等待使用者。 |
| 代理自動化增加後，審核政策與成本控制同步變重要 | [MCP Elicitation](#item-02) · [Claude Ship](#item-03) | MCP 可在高影響操作前要求確認，Claude Ship 則依 repository 政策決定 PR 是否可核准；自動化邊界需要在權限、人工覆核與用量之間明確設定。 | 從單一 repository 和 observe-only 開始，測試確認流程、分支規則、誤判案例與 token 支出上限。 |

## 來源

- [Anthropic：Turn artifacts into Mac and Windows apps（2026-11-24）](https://claude.com/resources/articles/install-as-app)
- [Anthropic：MCP servers can now ship skills, run tasks, and more with Claude（2026-11-24）](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more)
- [Anthropic：Introducing Claude Ship（2026-11-23）](https://claude.com/resources/articles/introducing-claude-ship)
- [Anthropic Help Center：Install an artifact as an app](https://support.claude.com/en/articles/18516354-install-an-artifact-as-an-app)
