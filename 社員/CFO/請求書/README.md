# 請求書/ — CFO

発行した請求書を管理します。`YYYY-MM_取引先名_請求書.md`（またはPDF等）のように命名することを推奨します。

## 請求書フォーマット

| 種別 | 場所 |
|------|------|
| 原本（Google スプレッドシート） | [請求書テンプレート](https://docs.google.com/spreadsheets/d/1VgmJSzr5c9Qnyi5aosb1bPlRsixK1vtvNhtGryTw2e8/edit?usp=sharing) |
| ローカル参照用 | `_テンプレート_請求書.md` |

発行時はスプレッドシートを複製し、取引先名・件名・明細・金額・支払期限を入力する。  
自社情報（住所・登録番号・振込先等）はテンプレートに設定済み。

## 取り扱い方針

このリポジトリは **GitHub公開（public）** のため、請求書の実データは
**Git管理外（`.gitignore`）・ローカルのみ**。`README.md` だけをGitに残す。
