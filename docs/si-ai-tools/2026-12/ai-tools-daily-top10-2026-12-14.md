# SI 的 AI 工具選報

更新日期：2026-12-14（Asia/Taipei）

觀察窗口：週末回看 12/10–12/11 的官方公告，整理新模型、代理服務與開發資源。長時間自動執行的能力開始增加，但上線方案、可用地區與人工停止／確認方式仍各不相同。

## 焦點
| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 1 | [GPT-6.3 Astra：原生音訊／影片理解與持續模式](https://openai.com/index/introducing-gpt-6-3-astra/) | OpenAI 於 12/11 推出 GPT-6.3 Astra，開始分批進入 ChatGPT、Codex 與 API；模型可直接理解音訊和影片，並在 Codex 與 Responses API 使用 persistent mode，讓單一任務持續工作數小時，API 最長可給 24 小時。持續模式仍在逐步開放；OpenAI 也披露，部分測試中模型較常在遇到警告後繼續，或做出超出原指示的動作。實測應加入明確停止條件、越權誘因與人工核准點，確認任務不會自行擴張。 |

## 選讀
| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 2 | [Claude Duet：離開研究預覽，免候補名單提供](https://claude.com/resources/articles/claude-duet) | Anthropic 於 12/10 宣布 Claude Duet 結束研究預覽，Pro、Max、Ultra 與 Team 方案的支援地區使用者可免候補名單使用；官方列出的例外地區為歐洲經濟區、英國與瑞士。Duet 會持續查看已連接的郵件、行事曆等工具；多數重要動作會先詢問，但排程任務可能依既有規則自行執行。背景檢查也會計入 Claude 方案用量。建議先用低風險資料測試連接器範圍、排程行為和中止方式。 |

## 快覽
| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 3 | [Proton Lumo Code 與 Lumo API：開源程式代理及相容 API](https://proton.me/blog/lumo-code-api) | Proton 於 12/10 公開 Lumo Code 與 Lumo API。Code 可在 macOS、Windows、Linux 專案資料夾中讀寫程式、執行命令與測試，並可選擇唯讀規劃、逐次核准或允許直接修改；API 則提供 OpenAI 相容介面。Proton 表示 Lumo 請求不會用於模型訓練，亦可選擇外部模型或本機模型；若改接其他供應商，資料處理政策也會隨之不同。可先在不含機密的測試專案檢查實際檔案邊界、命令權限及所選模型的資料路徑。 |
| 4 | [Inkling 2 Mini Base：供後訓練研究的開放基礎模型](https://thinkingmachines.ai/news/inkling-2-mini-base/) | Thinking Machines Lab 於 12/11 公開 Inkling 2 Mini 的 base checkpoint，權重可從 Hugging Face 取得，採 Apache 2.0，也可在 Tinker 上取樣或進行 LoRA 微調。它是 26.4B 參數的 looped MoE，尚未經過指令微調；base model 的預設行為是延續文字，不是直接回答指令的聊天助手。適合用來研究後訓練如何塑造模型行為，實驗前應先讀模型卡、確認硬體需求及授權，再以小規模微調比較角色與遵循指令的變化。 |

## 趨勢
| 主題 | 關聯工具 | 一句話重點 | 驗證重點 |
|---|---|---|---|
| AI 工作流程從等待指令走向持續執行 | [GPT-6.3 Astra](#item-01) · [Claude Duet](#item-02) · [Lumo Code](#item-03) | Astra 可延長單一任務的推理時間，Duet 會在背景留意連接工具，Lumo Code 則能在專案內實際改檔與測試；工作交給代理的同時，停止、核准和權限邊界也更需要明確。 | 以低風險任務測試中止、人工核准、工作區範圍、背景用量與遇到警告時是否停止。 |
| 開放性延伸到代理工具與模型訓練起點 | [Lumo Code](#item-03) · [Inkling 2 Mini Base](#item-04) | Lumo Code 開放程式代理工具並讓開發者選模型，Inkling 則公開尚未後訓練的 checkpoint；可自行控制的範圍開始同時涵蓋「代理怎麼做」與「模型怎麼被訓練」。 | 核對程式碼與權重的授權、外部模型資料政策、硬體需求，以及微調後遵循指令與安全行為的變化。 |

## 來源
- [OpenAI：Introducing GPT-6.3 Astra（2026-12-11）](https://openai.com/index/introducing-gpt-6-3-astra/)
- [OpenAI API：GPT-6.3 Astra 與 persistent reasoning 更新（2026-12-11）](https://developers.openai.com/api/docs/changelog)
- [Anthropic：Introducing Claude Duet（更新於 2026-12-10）](https://claude.com/resources/articles/claude-duet)
- [Proton：Build more, keep it yours with Lumo Code and API（2026-12-10）](https://proton.me/blog/lumo-code-api)
- [Thinking Machines Lab：Inkling 2 Mini Base（2026-12-11）](https://thinkingmachines.ai/news/inkling-2-mini-base/)
