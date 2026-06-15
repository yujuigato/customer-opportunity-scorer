# 高價值客戶商機推薦系統 — Opportunity Recommender

識別 CRM 中有互動但尚未建立商機的潛在客戶，整合三大訊號五維度加權評分，為每位業務員產出個人化推薦名單。

## 🔍 專案概述

CRM 中有大量企業已有業務互動，卻從未建立正式商機。本系統自動識別這些「沉睡潛力客戶」，以歷史成交資料校準評分權重，Lift 曲線驗證推薦成效。

## 📊 評分維度

| 維度 | 權重 | 說明 |
|---|---|---|
| 商機等級 | ×2 | 最直接的購買意願指標 |
| L 層峰值 | ×1.5 | 需求深度（L1–L7） |
| 跨來源一致 | ×1 | 日報與問卷描述吻合 |
| 近期活躍 | ×1 | 近半年互動頻率 |
| 近期性 | ×1 | 最近互動距今天數 |

## 🛠 技術棧

Python · Pandas · SQL Server · Scikit-learn · Matplotlib · openpyxl

## 🌐 作品集頁面

詳細說明請見：**[https://yujuigato.github.io/customer-opportunity-scorer/](https://yujuigato.github.io/customer-opportunity-scorer/)**

---

> 原始碼因含企業內部資料連線設定，不公開於此 repo。
