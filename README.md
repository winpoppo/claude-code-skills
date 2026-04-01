# Claude Code Skills

Claude Code で使えるカスタムスキル集です。

## セットアップ

プロジェクトの `.claude/commands/` にファイルをコピーしてください：

```bash
# リポジトリをclone
git clone https://github.com/winpoppo/claude-code-skills.git

# 自分のプロジェクトにコピー
cp -r claude-code-skills/commands/ your-project/.claude/commands/
```

## スキル一覧

### Roles（役割エージェント）
| スキル | コマンド | 概要 |
|--------|---------|------|
| エンジニア | `/roles:engineer` | 技術実装・プロトタイピング |
| リサーチャー | `/roles:researcher` | 市場調査・競合分析・トレンド分析 |
| ライター | `/roles:writer` | ドキュメント・コンテンツ作成 |
| QA | `/roles:qa` | 品質保証・テスト |

### Communication（コミュニケーション）
| スキル | コマンド | 概要 | 必要MCP |
|--------|---------|------|----------|
| Gmail Checker | `/communication:gmail-checker` | 受信トレイ整理（アーカイブ/確認/下書き） | Claude AI Gmail, Google Workspace |
| Email Triage | `/communication:email-triage` | メール重要度判定・優先順位レポート | Claude AI Gmail |
| Slack Mentions | `/communication:slack-mentions` | Slackメンション集約・対応整理 | Slack |

### Workflow（ワークフロー）
| スキル | コマンド | 概要 | 必要MCP |
|--------|---------|------|----------|
| Calendar Tasks | `/workflow:calendar-tasks` | カレンダーベースのタスク・スケジュール管理 | Google Calendar |
| Team | `/workflow:team` | CEO統括モード。他スキルを組み合わせてタスク遂行 | 全MCP |

## 必要なMCP設定

| MCP | 用途 | 認証 |
|-----|------|------|
| Claude AI Gmail | メール読み取り・下書き作成 | Googleアカウント |
| Google Workspace | メールラベル操作・カレンダー・ドライブ | Googleアカウント |
| Slack | チャンネル読み取り・メッセージ送信 | Slackワークスペース |
| GitHub | リポジトリ操作・PR・Issue | GitHubアカウント |
