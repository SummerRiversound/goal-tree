# goal-tree

[English](README.md) | [한국어](README.ko.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | **繁體中文** | [Español](README.es.md) | [Português](README.pt-BR.md) | [Deutsch](README.de.md) | [Français](README.fr.md)

**程式設計代理接到大任務時，總是衝向眼前的第一件事。** 請它「把 App 上架」或「把 wiki 從 Notion 搬走」，它會在還沒人說清楚什麼算完成、哪些部分真正必要、先做什麼之前就開始寫程式。這個技能讓它停下來，*和你一起*擬定計畫：一個頂層目標、底下的各層目標，以及一串依序排列、可以核對的里程碑。

---

## 實際樣貌

你說：*「我想做一個習慣追蹤 App，並上架 Play 商店。」*

代理不會開始寫程式。它先讀儲存庫，判斷目標很清楚，接著提出一份草稿：

```
頂層目標：習慣 App 在 Play 商店上架 — 完成訊號：任何人都能從商店連結取得

- 為此需要：1. 使用者能完整記錄一個習慣
    - 為此需要：1.1 建立習慣並打勾      （推測：只存在本機）
    - 為此需要：1.2 查看最近 7 天的連續紀錄
- 為此需要：2. 建置通過 Play 商店審查
    - 為此需要：2.1 公開 URL 上有隱私權政策頁面
    - 為此需要：2.2 已簽署的正式版建置上傳到內部測試

里程碑（依序）：
- [ ] M1. 建立並勾選一個習慣 — 完成條件：流程在模擬器上跑通
- [ ] M2. ...
```

然後它只問自己推測的部分：*「第一版只存在本機可以嗎，還是需要同步？」* 你回答後樹會跟著調整，在你說開始之前什麼都不會做。

目標模糊時（*「我們應該在新手引導上做點什麼」*），它會先提問而不是先出草稿。有兩三個合理方向時，它會把它們列成選項，並附上建議。

## 如何決定哪些內容放進樹

代理從兩個方向檢查每個目標，並告訴你目前用的是哪一種檢查：

1. **由上而下，「為此需要」：** 要達到上層目標，*一定*要有這一項嗎？如果不是，就移到「之後」。這個檢查來自 Goldratt 限制理論（Theory of Constraints）中的中間目標圖（Intermediate Objectives map），由 H. William Dettmer 整理。
2. **由下而上，「所以」：** 如果所有子目標都完成了，上層目標真的完成了嗎？有缺口就代表少了一個目標。
3. **誰：** 當目標取決於人（使用者、團隊、核准者）改變做法時，它會先問這些人，再談功能。這來自 Gojko Adzic 的影響地圖（Impact Mapping）。

每個目標維持 3–5 個子目標，最多三層。最底層的每個目標都會變成一個里程碑，並附上一個能實際執行的檢查（指令、測試、截圖、線上 URL），而不只是「已實作」。里程碑一開始都未勾選，只有拿到證據才會勾上。Anthropic 關於長時間執行代理的文章也發現，這種做法能防止代理過早宣告完成。

結果會以 `goal-tree.md` 存在你其他規劃文件旁邊，下一次工作階段會從第一個未完成的里程碑接著做。

## 什麼時候會啟動

當請求指向一個需要多次工作階段、或三個以上有先後順序的交付物的**成果**時，代理會主動使用它，例如上架、遷移、替換系統或打造新產品。你詢問目標、里程碑、路線圖或「該從哪裡開始」時也會啟動。韓文說法（목표、마일스톤、로드맵、어디서부터）同樣會啟動。

對於一行修改、修 bug，或規格已經定好的工作，它不會插手。

## 參考資料

- H. William Dettmer，*The Logical Thinking Process*：中間目標（IO）圖，一種以「要有 A，就必須有 B」建立的目標樹。另見 [Thinking processes (theory of constraints)](https://en.wikipedia.org/wiki/Thinking_processes_(theory_of_constraints))。
- Gojko Adzic，[*Impact Mapping*](https://www.impactmapping.org/)：把目標和需要改變行為的人連在一起。
- Anthropic，[Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)：一份所有項目都從「未通過」開始的完整任務清單，一次處理一項，只有真正驗證後才勾選。
- Matt Pocock 的 [`grilling`](https://github.com/mattpocock/skills) 技能：替每個問題編號，並在下方附上建議答案的提問輪次。

## 參與貢獻

歡迎提交 issue 和 PR，特別歡迎這樣的請求範例：代理本該使用這個技能卻沒用（或不該用卻用了）。

## 支持

如果這個技能幫你省下時間，可以[請我喝杯咖啡](https://ko-fi.com/riversound)。謝謝！

## 授權

MIT，見 [`LICENSE`](./LICENSE)。
