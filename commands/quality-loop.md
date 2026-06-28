# /quality-loop

品質改善を並列マルチエージェントで自走させる。
判断→並列実装→並列検証→ドキュメント同期 の順で動き、即対応がゼロになるか30分経過で報告する。

## 実行方法

以下の Workflow スクリプトを **Workflow ツール** で実行する（Agent ツールではなく Workflow ツールを使うこと）。

```javascript
export const meta = {
  name: 'quality-loop',
  description: '判断→並列実装→検証→ドキュメント同期の品質改善ループ',
  phases: [
    { title: '判断', detail: 'コードベース全体を調査して即対応リストを作成' },
    { title: '実装', detail: '即対応を並列エージェントで同時修正' },
    { title: '検証', detail: '変更を並列エージェントで多角的に検証' },
    { title: 'ドキュメント同期', detail: 'docs/ を実装に合わせて更新' },
  ],
};

// ── フェーズ1: 判断 ──────────────────────────────────────────────────────
phase('判断');
const JUDGE_SCHEMA = {
  type: 'object',
  properties: {
    immediate: {
      type: 'array',
      items: {
        type: 'object',
        properties: {
          file:    { type: 'string' },
          line:    { type: 'string' },
          problem: { type: 'string' },
          fix:     { type: 'string' },
        },
        required: ['file', 'problem', 'fix'],
      },
    },
    nextSprint: { type: 'array', items: { type: 'string' } },
  },
  required: ['immediate', 'nextSprint'],
};

const ROOT = process.cwd(); // プロジェクトルート

const judgment = await agent(
  `このプロジェクト (${ROOT}) のコードを調査して品質問題を分類してください。

調査手順:
1. git log --oneline -10 で直近変更を把握
2. ソースコードのメインディレクトリ（src/、app/、pages/ など）を調査
3. docs/ や README と実装の乖離を確認

即対応の基準（どちらかに該当）:
- ユーザーが数字を誤認する
- 画面が壊れる・データが消える

それ以外は nextSprint に入れる。設計上意図的な動作はバグと判定しない。`,
  { schema: JUDGE_SCHEMA, phase: '判断' }
);

if (!judgment || judgment.immediate.length === 0) {
  log('即対応なし。品質良好です。');
  return { fixed: [], nextSprint: judgment?.nextSprint ?? [] };
}

log(`即対応 ${judgment.immediate.length} 件を並列修正します`);

// ── フェーズ2: 並列実装 ──────────────────────────────────────────────────
phase('実装');
const fixResults = await parallel(
  judgment.immediate.map((issue) => async () => {
    const result = await agent(
      `${ROOT} の以下の問題を修正してください。

ファイル: ${issue.file}
行: ${issue.line ?? '不明'}
問題: ${issue.problem}
修正方針: ${issue.fix}

ルール:
- 最小差分で修正する。関係ない箇所を触らない
- 修正後に型チェック（npx tsc --noEmit など）でエラー0を確認
- git commit -m "fix: ${issue.problem.slice(0, 60)}" でコミット（push はしない）
- エラーが出た場合は修正してから再コミット

完了したら "OK: [コミットハッシュ]" または "SKIP: [理由]" を返す`,
      { label: `fix: ${issue.file}`, phase: '実装' }
    );
    return { issue, result: String(result ?? '') };
  })
);

const fixed = fixResults.filter(Boolean).filter((r) => r?.result.startsWith('OK'));
log(`実装完了 ${fixed.length}/${judgment.immediate.length} 件`);

// ── フェーズ3: 並列検証 ──────────────────────────────────────────────────
phase('検証');
const VERIFY_SCHEMA = {
  type: 'object',
  properties: {
    passed: { type: 'boolean' },
    issues: { type: 'array', items: { type: 'string' } },
  },
  required: ['passed', 'issues'],
};

const verifyResults = await parallel([
  async () => agent(
    `${ROOT} の直近コミット（git diff HEAD~${fixed.length}..HEAD）を検証してください。

チェック観点: 型エラー・null未処理・ゼロ除算・依存配列の過不足
型チェックコマンドを実行して確認する。

問題があれば issues に列挙、なければ passed: true`,
    { schema: VERIFY_SCHEMA, label: '検証: 型・ロジック', phase: '検証' }
  ),
  async () => agent(
    `${ROOT} の直近コミット（git diff HEAD~${fixed.length}..HEAD）を検証してください。

チェック観点: 変更ファイルを参照する他モジュールへの影響・ラベルと計算値の一致・条件分岐の漏れ

問題があれば issues に列挙、なければ passed: true`,
    { schema: VERIFY_SCHEMA, label: '検証: 影響範囲', phase: '検証' }
  ),
]);

const verifyIssues = verifyResults.filter(Boolean).flatMap((v) => v?.issues ?? []);
log(verifyIssues.length > 0 ? `検証で問題 ${verifyIssues.length} 件` : '検証クリア');

// ── フェーズ4: push + ドキュメント同期 ──────────────────────────────────
phase('ドキュメント同期');
await agent(
  `${ROOT} で以下を順番に実行してください。

1. git push でコミットをリモートに送る
2. docs/ や README を読み、直近コード変更（git log --oneline -5）と乖離している箇所を更新
3. 変更したファイルを git commit -m "docs: 実装変更を反映" して push

ドキュメントがない・乖離がない場合は push のみで完了`,
  { phase: 'ドキュメント同期' }
);

return {
  fixed: fixed.map((r) => r.issue.problem),
  nextSprint: judgment.nextSprint,
  verifyIssues,
};
```

## 完了後の報告フォーマット

Workflow の結果を受けて以下を報告する:

```
## 完了した修正（N件）
- fix: [内容]

## 検証結果
- [問題あり / クリア]

## 残タスク（次スプリント）
- [内容]
```
