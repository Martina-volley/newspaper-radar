# SI 的 AI 工具選報

更新日期：2026-12-30（Asia/Taipei）

觀察窗口：聚焦 12/28–12/29 的模型、代理框架與開發流程更新。MAGI-2 的參數、畫質和授權資訊以 Sand AI 官方模型庫與授權文件為準；Codex Cloud 預覽依 OpenAI 公告及官方說明整理。

## 焦點

| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 1 | [Sand AI MAGI-2：影音同步生成模型開放權重](https://huggingface.co/sand-ai/MAGI-2) | Sand AI 於 12/29 公開 MAGI-2 權重與推論程式，可從文字、首幀圖片或多種參考媒體生成影音；模型卡列出 482B 總參數、約 27B 每 token 啟用，輸出含同步聲音。這讓文字、畫面和音訊可在同一生成流程處理，但模型權重約 965 GB，實際部署門檻很高；社群授權也限制商業使用，營利組織需另取書面許可。先確認授權是否適用，再用可取得的硬體測生成時間、音畫同步與不同提示的穩定性。 |

## 選讀

| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 2 | [Pydantic AI v2.85.0：延遲載入 MCP 技能與子代理控制](https://github.com/pydantic/pydantic-ai/releases/tag/v2.85.0) | 12/28 發布的 v2.85.0 增加將 MCP server skills 作為延遲載入能力，以及讓執行中才載入的子代理使用 task control；另加入執行結束原因等執行脈絡。這些改動有助於把大型代理的工具與子任務按需接入，但發行說明本身不代表每種組合都已經過使用者工作負載驗證。可在既有代理測試集檢查工具選取率、載入延遲、子任務中斷恢復和錯誤回報。 |
| 3 | [Codex Cloud：在瀏覽器預覽 iPhone／iPad App](https://help-lb.openai.com/en/articles/20001545-using-codex-cloud) | OpenAI 12/28 公告 Codex Cloud 可在聊天旁預覽並互動測試 iPhone／iPad App；官方說明列出 Plus、Pro、Business 的雲端存取條件。預覽不需先設 Xcode，但不會安裝原生 App，簽署與安裝仍需 Mac 和 Xcode；Android 與 Apple Watch 預覽不支援。建議先拿一個小型介面驗證互動是否能反映修改，並確認帳戶與工作區是否已開通。 |

## 快覽

| 排名 | 工具 | 更新與觀察 |
|---|---|---|

## 趨勢

| 主題 | 關聯工具 | 一句話重點 | 驗證重點 |
|---|---|---|---|
| 從生成能力走向可檢視的工作流程 | [MAGI-2](#item-01) · [Pydantic AI v2.85.0](#item-02) · [Codex Cloud](#item-03) | 影音模型把多模態輸出整合在一次生成中，代理框架與雲端預覽則補上工具編排和互動檢視；端到端可用性仍取決於資源、授權與實際測試。 | MAGI-2 先核對商用許可及算力；Pydantic AI 測子代理與 MCP 的失敗恢復；Codex Cloud 確認預覽修改能否穩定重現。 |

## 來源

- [Sand AI：MAGI-2 模型卡、規格與權重資訊](https://huggingface.co/sand-ai/MAGI-2)
- [Sand AI：MAGI Model Community License Agreement v1.0](https://huggingface.co/sand-ai/MAGI-2/blob/main/LICENSE)
- [SandAI-org：MAGI-2 推論程式與使用說明](https://github.com/SandAI-org/MAGI-2)
- [Pydantic AI：v2.85.0 官方發行說明（2026-12-28）](https://github.com/pydantic/pydantic-ai/releases/tag/v2.85.0)
- [OpenAI Developer Community：Build and preview iPhone apps from your iPhone（2026-12-28）](https://community.openai.com/t/build-and-preview-iphone-apps-from-your-iphone/1450446)
- [OpenAI Help Center：Using Codex Cloud](https://help-lb.openai.com/en/articles/20001545-using-codex-cloud)
