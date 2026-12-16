# SI 的 AI 工具選報

更新日期：2026-12-16（Asia/Taipei）

觀察窗口：整理 12/15 的兩項 Google 官方模型發布。兩者都支援多模態輸入，但分別面向判讀評分與音樂創作，實際開放狀態依產品與帳號而異。

## 焦點
| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 1 | [Gemini Decision 2：多模態判讀與批次評分模型](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) | Google 於 12/15 發布 Decision 2，可對文字、圖片、音訊、影片與 PDF 回傳選項機率或量表分數，並在單次請求中提出多個判斷題；可透過 Gemini Decisions API 與 Google AI Studio 使用，Gemini for business 為公開預覽。官方列價為每百萬輸入 token 0.10 美元、輸出不另計費，並稱在 Artificial Analysis Decision Index 提升 13 分；效能數字仍應以自己的資料驗證。適合測分類、文件審核或檢索排序，先用有標準答案的樣本檢查準確率、信心分數和端到端延遲。 |

## 選讀
| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 2 | [Lyria 4：可逐段修改的音樂生成模型](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/) | Google DeepMind 於 12/15 發布 Lyria 4，能先建立含段落、速度與樂器安排的歌曲結構，再依文字或音訊參考生成及修改歌曲片段、歌詞或樂器聲部，單曲最長約 5 分鐘。Google Flow Music、Gemini API 與 AI Studio 正推出；Gemini app 先向符合資格的 AI Ultra 訂戶預覽，部分上傳與編輯能力仍分階段提供。官方模型卡指出細緻混音、密集編曲中的局部修改與部分語言發音仍有限制。可用自有短片段測試局部改編時其他段落是否維持，以及上傳內容和輸出是否符合使用條款。 |

## 快覽
| 排名 | 工具 | 更新與觀察 |
|---|---|---|

## 趨勢
| 主題 | 關聯工具 | 一句話重點 | 驗證重點 |
|---|---|---|---|
| 多模態模型分化出判讀與創作工作 | [Gemini Decision 2](#item-01) · [Lyria 4](#item-02) | Google 將多模態能力分別用於結構化判斷與音樂生成編修，模型不只接收不同媒體，也開始圍繞明確工作流程設計輸出。 | Decision 2 用標註資料檢查判斷品質與延遲；Lyria 4 用自有音訊檢查局部編修效果、可用功能及資料條款。 |

## 來源
- [Google：Gemini Decision 2（2026-12-15）](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)
- [Google：Lyria 4（2026-12-15）](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/)
- [Google DeepMind：Lyria 4 模型卡與限制](https://deepmind.google/models/model-cards/lyria-4/)
