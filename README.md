# kodak-cursor-plugin

kodak が作成した Cursor 用プラグインです。

## インストール

このリポジトリを `~/.cursor/plugins/local/kodak-cursor-plugin/` に配置するだけで、Cursor からすぐに利用できます。

```bash
git clone <repository-url> ~/.cursor/plugins/local/kodak-cursor-plugin
```

配置後は、Cursorの再起動を行ってください。

## コンポーネント

### Skills

| パス | 概要 |
|------|------|
| `skills/github-commit-message/SKILL.md` | コミットメッセージを生成し、ユーザー承認を経てコミットする |
| `skills/github-pull-request/SKILL.md` | Pull Request の説明文を生成し、ユーザー承認を経て `gh pr create` で作成する |
| `skills/github-pull-request-review/SKILL.md` | PR の差分を分析し、品質・セキュリティ・設計の観点でレビューを行い `gh pr review` で投稿する |
| `skills/documentation-lookup/SKILL.md` | Context7 MCP を使って最新のライブラリ・フレームワークのドキュメントを取得する |

### Hooks

| フック | トリガー | 概要 |
|--------|----------|------|
| `preToolUse` | Bash ツール使用前 | `scripts/validate-bash.sh` でコマンドの安全性を検証する |
| `beforeSubmitPrompt` | プロンプト送信前 | APIキー・パスワード・マイナンバーなどの機密情報が含まれていないかを検査する |

## カスタマイズ

各スキルファイルを編集して、独自の機能を追加してください。
