# セキュリティ設定

## 概要

`/office` 初回セットアップ時に、秘書がセキュリティ設定も自動で行う。
ユーザーの `~/.claude/settings.json` が未設定の場合、推奨設定を提案する。

## 推奨設定（~/.claude/settings.json）

```json
{
  "sandbox": {
    "enabled": true,
    "allowUnsandboxedCommands": false,
    "filesystem": {
      "denyRead": ["~/.aws/credentials", "~/.ssh"]
    }
  },
  "permissions": {
    "deny": [
      "Bash(rm -rf *)",
      "Bash(curl *)",
      "Bash(wget *)",
      "Bash(git push --force *)",
      "Bash(git reset --hard *)",
      "Bash(chmod 777 *)",
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(**/*.pem)",
      "Read(**/*.key)"
    ]
  }
}
```

## 各設定の目的

### サンドボックス（sandbox）
- `enabled: true` → Claude Codeの実行をOSレベルで隔離
- `allowUnsandboxedCommands: false` → サンドボックスの回避を禁止
- `filesystem.denyRead` → Bashコマンド経由での機密ファイル読み取りをブロック

### 危険コマンドの禁止（permissions.deny）
- `rm -rf *` → 全ファイル削除の防止
- `curl *` / `wget *` → 外部通信によるデータ流出の防止
- `git push --force *` → Git履歴破壊の防止
- `git reset --hard *` → 作業内容の不可逆な消失の防止
- `chmod 777 *` → ファイル権限の全公開の防止

### 機密ファイル読み取り禁止（Read）
- `.env` / `.env.*` → APIキー、パスワード等の漏洩防止
- `*.pem` / `*.key` → SSL証明書、秘密鍵の漏洩防止
- `~/.ssh` → SSH鍵の漏洩防止
- `~/.aws/credentials` → AWSクレデンシャルの漏洩防止

## セットアップ時の秘書の振る舞い

1. `~/.claude/settings.json` の存在を確認
2. 未設定 or 不足がある場合、推奨設定を提案
3. ユーザーの承認を得てから設定を適用
4. 既に設定済みの場合はスキップ
