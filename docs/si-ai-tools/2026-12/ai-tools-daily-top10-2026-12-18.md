# SI 的 AI 工具選報

更新日期：2026-12-18（Asia/Taipei）

觀察窗口：整理 2026-12-17 公開的研究工具與資源，並核對官方公告及專案文件。

## 焦點

| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 1 | [Claude Conjectures：附證據與後續方向的生物研究線索目錄](https://www.anthropic.com/conjectures) | Anthropic 於 12/17 開放數百項由 Claude 代理與分子生物團隊整理的研究線索，涵蓋基因、RNA 與蛋白質等主題。每項列出具體主張、支持證據、重要性與後續研究方向，並開放研究者申請資助，總額最高 1 億美元。Anthropic 明確稱這些是尚未經實驗確認的 conjectures，部分可能不成立或已為人所知；適合當作待驗證線索，不應直接引用為已證實的生物學結論。研究團隊可先挑熟悉領域的條目，核對原始文獻並設計能推翻主張的實驗。 |

## 選讀

| 排名 | 工具 | 更新與觀察 |
|---|---|---|
| 2 | [VIA-align：開源蛋白質結構搜尋與比對程式](https://github.com/anthropics/via-align) | Anthropic 於 12/17 釋出 VIA-align，可搜尋並排列蛋白質結構相似度，輸入支援 PDB 與 mmCIF。Anthropic 表示它兼具較慢工具的準確度與較快工具的速度；程式庫採 Apache 2.0，但 GitHub 將它標為研究成果，且沒有預編譯套件，需自行建置並準備 Linux 環境與 mkdssp。比對分數也會受同批搜尋的其他結構影響，弱命中可能只是偶然相似。採用前應以已知家族資料集重跑，檢查誤報、召回率、記憶體與建置成本。 |

## 快覽

| 排名 | 工具 | 更新與觀察 |
|---|---|---|

## 趨勢

| 主題 | 工具 | 關聯重點 | 驗證方向 |
|---|---|---|---|
| AI 科學研究開始交付可延伸的研究資產 | [Claude Conjectures](#item-01)、[VIA-align](#item-02) | Claude Conjectures 把代理發現的線索整理成可查證、可接續實驗的主張，VIA-align 則把蛋白質比對方法以程式形式交給研究者重用；價值取決於社群能否獨立驗證並延伸這些成果。 | 對目錄主張查原始文獻並以實驗驗證；對 VIA-align 用已知結構集重現結果，並量測誤報、資源需求及安裝限制。 |

## 來源

- [Anthropic：Introducing Claude Conjectures（2026-12-17）](https://www.anthropic.com/conjectures)
- [Claude Conjectures：開放研究線索目錄](https://conjectures.claude.com/)
- [Anthropic GitHub：VIA-align 程式、授權與限制](https://github.com/anthropics/via-align)
