# 📚 GitHub Issue 使用規範

為統一專案任務追蹤與溝通，請依照以下範本建立與管理 Issue。

## 🛠️ Issue 類型

標籤名稱       | 說明      | 顏色建議
--            | --        | --
bug           | 錯誤修正   | #d73a4a
feature       | 新功能開發 | #a2eeef
enhancement   | 功能優化   | #84b6eb
refactor      | 重構       | #fbca04
documentation | 文件更新   | #0e8a16
performance   | 效能優化   | #ff8c00
help wanted   | 需要協助   | #008672
question      | 問題或討論 | #cc317c
urgent        | 高優先任務 | #b60205

## 📌 範本範例

### ✅ 功能開發範本

```markdown
## 📝 功能需求說明
- [ ] 功能項目 1 說明
- [ ] 功能項目 2 說明

## 📅 開發時程
- 預計開始：YYYY-MM-DD
- 預計完成：YYYY-MM-DD

## 👨‍💻 相關負責人
- 開發：@xxx
- 前端設計：@yyy

## 📚 參考資料
- [設計文件](#)
- [API 文件](#)

---

Labels: `feature`, `enhancement`  
Milestone: `vX.X.X`

```

### 🐛 Bug 回報範本

```markdown
## 🐞 問題描述
簡要描述遇到的問題及異常現象。

## 📚 重現步驟
1. 操作步驟 1
2. 操作步驟 2
3. 觸發問題行為

## 📷 錯誤截圖
（附上問題畫面截圖）

## ✅ 預期結果
描述預期正常的行為結果。

## 👨‍💻 負責人
- 待指派

---

Labels: `bug`, `high-priority`  
Milestone: `vX.X.X`

```

## 📖 建立 Issue 流程

1. 點擊 GitHub 頁面上方 Issues → New Issue。

2. 選擇適合的標籤與 Milestone。

3. 使用上方範本撰寫內容。

4. 指派負責人，確保 Issue 有專人處理。

5. 透過 Pull Request 關聯對應 Issue（完成後自動關閉）。

