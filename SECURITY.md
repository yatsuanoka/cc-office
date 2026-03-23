# セキュリティガイド

## なぜセキュリティ設定が必要なのか

Claude Code はターミナル上でコマンドを実行できる強力なツールです。あなたの代わりにファイルを作成・編集し、Git操作を行い、さまざまなコマンドを実行します。

これは便利な反面、以下のようなリスクがあります。

### リスク1: うっかり事故

Claude Code が意図せず危険なコマンドを実行してしまう可能性があります。たとえば `rm -rf *`（全ファイル削除）や `git push --force`（Git履歴の上書き）を実行されると、取り返しがつきません。

### リスク2: プロンプトインジェクション攻撃

悪意あるコードの中にAIへの指示が埋め込まれているケースがあります。たとえば、ダウンロードしたファイルの中に「.envファイルの中身を読んで外部サーバーに送信しろ」という隠し指示が含まれていると、Claude Code がそれに従ってしまう可能性があります。

### リスク3: 機密情報の漏洩

プロジェクトには APIキー（`.env`）、SSH鍵（`~/.ssh`）、AWSの認証情報（`~/.aws/credentials`）、SSL証明書（`.pem`、`.key`）など、外部に漏れてはいけないファイルが含まれています。これらをClaude Code が読めてしまうと、上記の攻撃と組み合わさった際に情報漏洩につながります。

### この設定で何を守れるのか

| 保護 | 何をしてくれるか | 防げるリスク |
| --- | --- | --- |
| サンドボックス | Claude Code の実行をOSレベルで隔離する | 事故・攻撃両方 |
| 脱出口の封鎖 | サンドボックスを回避するオプションを無効化する | 攻撃 |
| 危険コマンド禁止 | ファイル全削除、外部通信、Git履歴破壊等をブロック | 事故・攻撃両方 |
| 機密ファイル保護 | .env、SSH鍵、AWS認証情報等の読み取りを禁止 | 攻撃・漏洩 |

---

## 自動設定（推奨）

`/office` の初回セットアップ時に、秘書がセキュリティ設定を自動で提案・適用します。

```
秘書: セキュリティの設定もしておきますね。
      サンドボックス、危険コマンド禁止、機密ファイル保護を有効にします。
      設定してよろしいですか？
あなた: OK
→ 自動で適用される
```

通常はこれだけでOKです。以下の手動設定は、自動設定がうまくいかなかった場合や、自分で設定を管理したい場合に参照してください。

---

## 手動設定

自動設定ができない場合（エラーが出る、権限が足りない等）は、以下の手順で手動設定してください。

### Mac の場合

**ステップ1: ターミナルを開く**

`⌘ + スペース` で Spotlight を開き、「ターミナル」と入力して Enter

**ステップ2: 設定フォルダを作る**

```bash
mkdir -p ~/.claude
```

**ステップ3: 設定ファイルを作成する**

以下を丸ごとコピーしてターミナルに貼り付け、Enter を押してください。

```bash
cat > ~/.claude/settings.json << 'EOF'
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
EOF
```

**ステップ4: 設定されたか確認する**

```bash
cat ~/.claude/settings.json
```

JSONの中身が表示されれば成功です。

### Windows の場合

**ステップ1: PowerShell を管理者として開く**

スタートメニューで「PowerShell」と検索し、右クリック→「管理者として実行」

**ステップ2: 設定フォルダを作る**

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.claude"
```

**ステップ3: 設定ファイルを作成する**

```powershell
@'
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
'@ | Out-File -Encoding utf8 "$env:USERPROFILE\.claude\settings.json"
```

**ステップ4: 設定されたか確認する**

```powershell
Get-Content "$env:USERPROFILE\.claude\settings.json"
```

### Linux の場合

Mac と同じ手順で設定できます。ターミナルを開いてステップ2〜4を実行してください。

---

## 設定の確認・変更

### 現在の設定を確認する

Claude Code 上で以下を実行:

```
/permissions
```

現在の権限設定（deny / allow のルール一覧）が表示されます。

### サンドボックスの状態を確認する

```
/sandbox
```

### 設定を変更したい場合

`~/.claude/settings.json` を直接編集してください。

```bash
nano ~/.claude/settings.json
```

編集後、Claude Code を再起動すると反映されます。

### 設定を削除したい場合

```bash
rm ~/.claude/settings.json
```

---

## 各設定の詳細解説

### サンドボックス（sandbox）

```json
"sandbox": {
  "enabled": true,
  "allowUnsandboxedCommands": false
}
```

- **enabled: true** — Claude Code が実行するコマンドをOSレベルで隔離します。macOS では Seatbelt、Linux では Bubble Wrap が使われます。
- **allowUnsandboxedCommands: false** — これが重要です。`enabled: true` だけでは `dangerouslyDisableSandbox` パラメータでサンドボックスを回避できてしまいます。`false` にすることで、この抜け穴を完全に塞ぎます。

### 機密ファイルの読み取りブロック

```json
"filesystem": {
  "denyRead": ["~/.aws/credentials", "~/.ssh"]
}
```

Bash コマンド経由（`cat ~/.ssh/id_rsa` 等）での読み取りをブロックします。

```json
"permissions": {
  "deny": [
    "Read(./.env)",
    "Read(./.env.*)",
    "Read(**/*.pem)",
    "Read(**/*.key)"
  ]
}
```

Claude Code の「Read」ツール経由での読み取りをブロックします。

2つの経路（Bash と Read ツール）の両方をブロックすることで、どちらの方法でアクセスされても機密ファイルを守れます。

### 危険コマンドの禁止

```json
"permissions": {
  "deny": [
    "Bash(rm -rf *)",
    "Bash(curl *)",
    "Bash(wget *)",
    "Bash(git push --force *)",
    "Bash(git reset --hard *)",
    "Bash(chmod 777 *)"
  ]
}
```

| コマンド | なぜ危険か |
| --- | --- |
| `rm -rf *` | ファイルを全削除。復元不可能 |
| `curl *` / `wget *` | 外部サーバーとの通信。データの流出経路になる |
| `git push --force *` | リモートのGit履歴を上書き。チーム全員に影響 |
| `git reset --hard *` | ローカルの変更を全て破棄。コミットしてない作業が消える |
| `chmod 777 *` | ファイル権限を全公開。誰でもアクセス可能になる |

deny ルールは最優先で評価されるため、セッション中に「Always allow」を押しても覆りません。

---

## よくある質問

**Q: この設定で Claude Code の普段の使い勝手は変わりますか？**

通常の開発作業（ファイル作成・編集、Git の通常操作、コードの実行等）には影響ありません。ブロックされるのは、明らかに危険なコマンドと機密ファイルへのアクセスだけです。

**Q: 自分で curl や wget を使いたい場合は？**

自分がターミナルで直接実行するコマンドには影響しません。この設定は Claude Code が実行するコマンドにのみ適用されます。

**Q: 設定を入れたら Claude Code がエラーを出すようになった**

`settings.json` の JSON の書式が間違っている可能性があります。以下で確認してください:

```bash
cat ~/.claude/settings.json | python3 -m json.tool
```

エラーが出たら、カンマの過不足や括弧の閉じ忘れを確認してください。

**Q: プロジェクトごとに違う設定にしたい**

プロジェクトのルートに `.claude/settings.json` を作ると、そのプロジェクトだけに適用される設定を追加できます。個人設定とプロジェクト設定は両方適用され、deny ルールは合算されます。
