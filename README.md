# claude-skills

Claude Code 用の汎用スラッシュコマンド集。どのプロジェクトでも使えます。

## セットアップ

```bash
git clone git@github.com:xerographix/claude-skills.git
cp commands/* ~/.claude/commands/
```

Claude Code を再起動すると `/judge` などが使えるようになります。

## コマンド一覧

| コマンド | 役割 |
|---|---|
| `/judge` | コードを読んで「即対応 / 次スプリント / 対応不要」に分類。実装しない |
| `/verify` | 直近の変更を精査して問題を見つける。実装しない |
| `/quality-loop` | 判断→実行→検証→ドキュメント同期 を自走。即対応ゼロか30分で報告 |
| `/docsync` | 実装変更をドキュメントに反映してコミット |

## 典型的な使い方

```
「判断して」           → /judge が問題リストを出す
「対応して」           → 実装（または /quality-loop に任せる）
「検証して」           → /verify が壊れていないか確認
「ドキュメント同期して」→ /docsync が仕様書を更新
```

一気に任せたいときは「自走して」と言うと `/quality-loop` が全部やります。

## アップデート

```bash
cd claude-skills && git pull && cp commands/* ~/.claude/commands/
```
