# Employees — AI社員

役職ごとのAI社員のディレクトリです。各社員は共通のサブ構成を持ちます。

## 共通サブフォルダ構成（全社員共通）

| フォルダ/ファイル | 役割 |
|---|---|
| `CLAUDE.md` | その役職の役割定義・行動指針・連携ルール（最重要ファイル） |
| `knowledge/` | 役職固有のノウハウ・フレームワーク・調査資料 |
| `projects/` | 進行中・完了したプロジェクト単位の記録 |
| `memory/` | 意思決定ログ・定例メモ・長期記憶 |
| `inbox/` | 他社員・本人からの未処理の共有情報 |
| `outbox/` | 他社員へ送る情報（`Hub/handoffs/` と連動） |

役職固有の追加フォルダ（例: CFOの `invoices/`、CSOの `clients/` など）は
各役職のフォルダ内README、または `CLAUDE.md` を参照してください。

## 現在の社員一覧

| 役職 | 役割 | 定義ファイル |
|---|---|---|
| CMO | マーケティング責任者 | [`cmo/CLAUDE.md`](./cmo/CLAUDE.md) |
| CPO | プロダクト責任者 | [`cpo/CLAUDE.md`](./cpo/CLAUDE.md) |
| CFO | 財務・管理責任者 | [`cfo/CLAUDE.md`](./cfo/CLAUDE.md) |
| CSO | 営業責任者 | [`cso/CLAUDE.md`](./cso/CLAUDE.md) |
| CDO | 技術責任者 | [`cdo/CLAUDE.md`](./cdo/CLAUDE.md) |

## 新しい社員を追加する

1. `_template/` を `<新役職>/` としてコピー
2. `<新役職>/CLAUDE.md` を編集して役割を定義
3. `.claude/agents/<新役職>.md` にサブエージェント定義を追加
4. `Company/org_chart.md` を更新
