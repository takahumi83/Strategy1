# Claude Code 習熟ステップガイド

## 概要

Claude Code はターミナルで動く AI コーディングアシスタントです。
このガイドでは **入門 → 基本 → 応用 → 上級** の 4 段階で習熟度を高めていきます。

---

## Stage 1 — 入門：Claude Code を動かしてみる

**目標**: Claude Code をインストールし、基本的な会話ができる状態にする

### チェックリスト

- [ ] `npm install -g @anthropic-ai/claude-code` でインストール
- [ ] `claude` コマンドで起動し、API キーを設定
- [ ] プロジェクトのディレクトリで `claude` を起動する習慣をつける
- [ ] シンプルな質問（「このファイルを説明して」）を投げて応答を確認
- [ ] `/help` コマンドで使えるスラッシュコマンドを一覧表示する

### 最初に試すこと

```bash
# プロジェクトディレクトリで起動
cd my-project
claude

# Claude への最初の指示例
> このディレクトリの構造を説明して
> README.md を読んで、このプロジェクトの目的を教えて
```

### 習得のポイント

- Claude Code はカレントディレクトリのファイルを自動的に読める
- 会話形式で指示を出せる（コマンド構文を覚える必要はない）
- ツール呼び出しの許可ダイアログに慣れる

---

## Stage 2 — 基本：コーディング作業に活用する

**目標**: 日常のコーディングタスクを Claude Code で加速できる状態にする

### チェックリスト

- [ ] ファイルの読み書き・編集を Claude に依頼できる
- [ ] バグの原因調査を Claude と一緒に行える
- [ ] テストを生成してもらえる
- [ ] `/clear` でコンテキストをリセットする使い方を理解する
- [ ] `--print` フラグで非対話モードを試す
- [ ] 承認モード（`--dangerously-skip-permissions` を**使わない**）の運用に慣れる

### 典型的なユースケース

```bash
# バグ修正
> src/auth.ts の login 関数でエラーが出る。スタックトレースを貼るから原因を調べて

# テスト生成
> utils/parser.js の全関数にユニットテストを追加して

# コードレビュー
> この PR の変更点をレビューして、問題があれば指摘して
```

### 習得のポイント

- **具体的に** 指示するほど精度が上がる（「直して」より「○○が原因でエラー、△△に修正して」）
- Claude がツールを呼ぶ前に表示される内容を確認する習慣をつける
- 変更後は必ず `git diff` で差分を確認する

---

## Stage 3 — 応用：Claude Code を開発フローに組み込む

**目標**: プロジェクト固有のルールを Claude に覚えさせ、チーム開発で活用できる状態にする

### チェックリスト

- [ ] `CLAUDE.md` をプロジェクトルートに作成し、コーディング規約を記載する
- [ ] カスタムスラッシュコマンド（`.claude/commands/`）を作成する
- [ ] MCP サーバーを 1 つ以上設定する（GitHub / DB / Slack など）
- [ ] `--model` フラグでモデルを切り替えて使い分ける
- [ ] CI/CD パイプラインで `claude --print` を活用する
- [ ] `/ultrareview` でブランチのコードレビューを実行する

### CLAUDE.md の効果的な書き方

```markdown
# CLAUDE.md

## コーディング規約
- インデント: スペース 2 つ
- 命名: キャメルケース（変数・関数）、パスカルケース（クラス）
- テスト: 新機能には必ず Jest でユニットテストを追加

## よく使うコマンド
- `npm test` — テスト実行
- `npm run lint` — ESLint チェック
- `npm run build` — ビルド

## 禁止事項
- `console.log` を本番コードに残さない
- `.env` をコミットしない
```

### カスタムスラッシュコマンドの例

```markdown
# .claude/commands/review.md
このブランチの変更をレビューして。
- バグや脆弱性がないか確認
- パフォーマンス上の問題を指摘
- CLAUDE.md のコーディング規約に違反していないか確認
```

```bash
# 使い方
/review
```

### 習得のポイント

- `CLAUDE.md` はプロジェクトの "AI への説明書" として育てていく
- MCP でコンテキストを広げると Claude の精度が大幅に上がる
- 繰り返し使う指示はスラッシュコマンドにまとめる

---

## Stage 4 — 上級：Claude Code を最大限に使いこなす

**目標**: Claude Code を自動化・マルチエージェント・SDK 活用まで発展させる

### チェックリスト

- [ ] Hooks（`PreToolUse` / `PostToolUse` / `Stop`）でカスタム動作を設定する
- [ ] `claude -p` でサブエージェントをスクリプトから呼び出す
- [ ] Claude Code SDK（`@anthropic-ai/claude-code`）でエージェントを自作する
- [ ] 並列エージェントパターン（複数の Claude を同時に走らせる）を実装する
- [ ] セッションの `--resume` / `--continue` を使いこなす
- [ ] `/security-review` でセキュリティ監査を自動化する

### Hooks の設定例（`settings.json`）

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "npm run lint --silent"
          }
        ]
      }
    ]
  }
}
```

### SDK を使ったエージェント例

```typescript
import { query } from "@anthropic-ai/claude-code";

// バッチ処理で複数ファイルを並列レビュー
const files = ["auth.ts", "api.ts", "utils.ts"];
const reviews = await Promise.all(
  files.map((file) =>
    query({
      prompt: `${file} をセキュリティ観点でレビューして`,
      options: { maxTurns: 5 },
    })
  )
);
```

### 習得のポイント

- Hooks はコード品質ゲートとして活用する（保存のたびに lint を走らせるなど）
- SDK はバッチ処理・自動化・CI 統合に強力
- マルチエージェントは大規模タスクの分割実行に有効

---

## 習熟度チェック表

| 項目 | Stage 1 | Stage 2 | Stage 3 | Stage 4 |
|------|---------|---------|---------|---------|
| 起動・基本操作 | ✅ | | | |
| ファイル編集依頼 | | ✅ | | |
| バグ調査・修正 | | ✅ | | |
| CLAUDE.md 運用 | | | ✅ | |
| MCP 連携 | | | ✅ | |
| カスタムコマンド | | | ✅ | |
| Hooks 設定 | | | | ✅ |
| SDK 活用 | | | | ✅ |
| マルチエージェント | | | | ✅ |

---

## 参考リソース

- [Claude Code 公式ドキュメント](https://docs.anthropic.com/claude-code)
- [Claude Code GitHub](https://github.com/anthropics/claude-code)
- フィードバック・バグ報告: `https://github.com/anthropics/claude-code/issues`

---

_最終更新: 2026-05-10_
