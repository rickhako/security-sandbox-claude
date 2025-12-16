# Claude Code セキュリティ設定ガイド

このドキュメントでは、Claude Codeのセキュリティ機能である**サンドボックス**と**アクセス権限設定**について説明します。

---

# 第1部：サンドボックス設定（`sandbox`）

## サンドボックス機能とは？

Claude Codeがbashコマンドを実行する際の**ファイルシステムアクセスとネットワークアクセスを安全に制限する機能**です。

### 制御される範囲

#### ファイルシステムアクセスの制御
- コマンド実行時にどのファイル/ディレクトリにアクセスできるかを制限
- デフォルト：現在の作業ディレクトリとサブディレクトリのみアクセス可能

#### ネットワークアクセスの制御
- bashコマンド経由のネットワークアクセス時にアクセス可能なドメインを制御
- 対象コマンド例：`curl`、`wget`、`npm install`など
- プロキシ経由でのアクセス制御も可能

⚠️ **重要な制限**：Claude Codeの専用ツール（`WebSearch`、`WebFetch`）はサンドボックスで制御されません。これらは後述の`permissions`設定で制御します。

### サンドボックスのメリット

- **セキュリティ向上**: 意図しないファイルの読み書きや削除を防止
- **安心して自動実行**: `autoAllowBashIfSandboxed`と組み合わせることで、安全な範囲で自動承認可能
- **ネットワーク保護**: 意図しない外部通信を防止

### OS別の対応状況

サンドボックス機能を有効にできるかどうかは、OSによって異なります：

- **macOS**: ✅ 対応（Apple Seatbeltの`sandbox-exec`コマンドを利用）
- **Linux**: ✅ 対応（Bubblewrapを利用）
- **Windows**: ❌ 未対応

⚠️ **Windows環境での注意**: `sandbox.enabled: true`と設定してもサンドボックスは有効化されません。  
Windows環境でセキュリティを確保したい場合は、後述の`permissions`設定を活用してください。

### 動作例

**例1: 機密ファイルへのアクセス**
```bash
# サンドボックス有効時
cat ~/.aws/credentials
# → ❌ アクセス拒否（ホームディレクトリの.aws/は保護対象）
```

**例2: 新しいドメインへのアクセス**
```bash
# サンドボックス有効時
curl https://新しいドメイン.com
# → ⚠️ 許可プロンプトが表示される
```

**例3: 作業ディレクトリ内のファイル**
```bash
# サンドボックス有効時
cat ./README.md
# → ✅ アクセス可能（作業ディレクトリ内）
```

## settings.local.json（`/sandbox`コマンドによって作成）
```json
{
  "sandbox": {
    "enabled": true,
    "autoAllowBashIfSandboxed": true
  }
}
```

## サンドボックス設定オプション

### 基本設定

#### `enabled`
- **説明**: bashサンドボックスを有効にします（macOS/Linux のみ）
- **デフォルト値**: `false`
- **現在の設定**: `true`
- **用途**: サンドボックス内でbashコマンドが安全に実行されます

#### `autoAllowBashIfSandboxed`
- **説明**: サンドボックス化されている場合、bashコマンドを自動承認します
- **デフォルト値**: `true`
- **現在の設定**: `true`
- **用途**: accept-editsモード時にbashコマンドを自動的に許可。サンドボックス内で実行されるため、安全性が保たれた状態で自動実行できます

#### `excludedCommands`
- **説明**: サンドボックスの外で実行すべきコマンドを指定
- **デフォルト値**: なし
- **例**: `["git", "docker"]`
- **用途**: 特定のコマンドをサンドボックス外で実行する必要がある場合に使用

#### `allowUnsandboxedCommands`
- **説明**: `dangerouslyDisableSandbox`パラメータを通じてコマンドをサンドボックスの外で実行することを許可します
- **デフォルト値**: `true`
- **`false`に設定した場合**: エスケープハッチは完全に無効になり、すべてのコマンドがサンドボックス内で実行されます
- **用途**: より厳格なセキュリティポリシーを適用したい場合

#### `enableWeakerNestedSandbox`
- **説明**: 非特権Docker環境用の弱いサンドボックスを有効にします（Linuxのみ）
- **デフォルト値**: `false`
- **警告**: ⚠️ セキュリティが低下します
- **用途**: Docker環境でサンドボックスを使用する場合のみ

### ネットワーク設定（`sandbox.network`）

#### `allowUnixSockets`
- **説明**: サンドボックスでアクセス可能なUnixソケットパス
- **デフォルト値**: なし
- **例**: `["~/.ssh/agent-socket"]`
- **用途**: SSHエージェントなどのUnixソケット経由の通信を許可

#### `allowLocalBinding`
- **説明**: localhostポートへのバインドを許可します（macOSのみ）
- **デフォルト値**: `false`
- **例**: `true`
- **用途**: ローカルサーバーの起動などが必要な場合

#### `httpProxyPort`
- **説明**: 独自のプロキシを使用する場合に使用されるHTTPプロキシポート
- **デフォルト値**: なし（Claudeが独自のプロキシを実行）
- **例**: `8080`
- **用途**: 既存のプロキシを使用したい場合

#### `socksProxyPort`
- **説明**: 独自のプロキシを使用する場合に使用されるSOCKS5プロキシポート
- **デフォルト値**: なし
- **例**: `8081`
- **用途**: SOCKS5プロキシを使用したい場合

## サンドボックス設定例

### Docker使用時の設定
```json
{
  "sandbox": {
    "enabled": true,
    "autoAllowBashIfSandboxed": true,
    "excludedCommands": ["docker"],
    "network": {
      "allowUnixSockets": [
        "/var/run/docker.sock"
      ]
    }
  }
}
```

### より厳格なセキュリティ設定
```json
{
  "sandbox": {
    "enabled": true,
    "autoAllowBashIfSandboxed": true,
    "allowUnsandboxedCommands": false
  }
}
```

### カスタムプロキシ設定
```json
{
  "sandbox": {
    "enabled": true,
    "network": {
      "allowLocalBinding": true,
      "httpProxyPort": 8080,
      "socksProxyPort": 8081
    }
  }
}
```

---

# 第2部：アクセス権限設定（`permissions`）

## アクセス権限設定とは？

サンドボックスとは独立して、Claude Codeがアクセスできるファイル・ディレクトリ・ネットワークを細かく制御する機能です。

### サンドボックスとの違い

| 項目 | サンドボックス（`sandbox`） | アクセス権限（`permissions`） |
|------|---------------------------|----------------------------|
| 対象 | bashコマンドのみ | すべてのClaude Code操作 |
| 制御内容 | コマンド実行時の環境制限 | ファイル・ネットワークアクセス制御 |
| OS依存 | macOS/Linuxのみ | すべてのOS（Windows含む） |
| WebSearch/WebFetch | ❌ 制御不可 | ✅ 制御可能 |

⚠️ **重要**: Windows環境ではサンドボックスが使えないため、`permissions`設定が唯一のセキュリティ手段となります。

## 追加ディレクトリへのアクセス許可（`permissions.additionalDirectories`）

### 説明
Claude Codeが標準的な作業ディレクトリ以外にアクセスできる追加フォルダを指定します。

- **デフォルト値**: なし
- **用途**:
  - マルチリポジトリプロジェクトで親ディレクトリの共有リソースにアクセス
  - プロジェクト外のドキュメントや技術仕様書を参照
  - 複数プロジェクト間で使用する共有設定ファイルへのアクセス

### 設定例

```json
{
  "permissions": {
    "additionalDirectories": [
      "../docs/",
      "../../shared-config/"
    ]
  }
}
```

### セキュリティ注意事項
⚠️ 相対パスを使用すると、指定したディレクトリとその配下のすべてのファイルがClaudeからアクセス可能になります。機密情報が含まれるディレクトリの追加には注意してください。

## アクセス制御設定（`permissions.deny` / `permissions.allow` / `permissions.ask`）

### `permissions.deny`
- **説明**: 特定のファイルやディレクトリへのアクセスを拒否
- **デフォルト値**: なし
- **対象操作**: `Read`（読み取り）、`Edit`（編集）、`WebFetch`（ネットワーク）、`Bash`（コマンド実行）など
- **用途**: 機密情報や重要な設定ファイルを保護

### `permissions.allow`
- **説明**: 特定のファイルやディレクトリへのアクセスを明示的に許可
- **デフォルト値**: なし
- **用途**: denyルールと組み合わせて、例外的に許可したいファイルを指定

### `permissions.ask`
- **説明**: 特定の操作を実行する際に必ず確認プロンプトを表示
- **デフォルト値**: なし
- **対象操作**: `Read`、`Edit`、`WebFetch`、`Bash`など
- **用途**: 危険な操作（ファイル削除など）に対して常に確認を求める

### パターン記法

#### ワイルドカードの違い

##### `*` (シングルアスタリスク)
- **単一のディレクトリレベル内**でのみマッチ
- ディレクトリを跨がない
- ファイル名のパターンマッチに使用

**例：**
- `Read(.env*)`
  - ✅ マッチ: `.env`, `.env.local`, `.env.production` (現在のディレクトリ)
  - ❌ マッチしない: `./config/.env`, `./sub/.env.local` (サブディレクトリ)

- `Read(~/.ssh/id_*)`
  - ✅ マッチ: `~/.ssh/id_rsa`, `~/.ssh/id_ed25519` (~/.ssh/直下)
  - ❌ マッチしない: `~/.ssh/backup/id_rsa` (サブディレクトリ)

##### `**` (ダブルアスタリスク)
- **すべてのサブディレクトリを再帰的に**マッチ
- 深い階層まで探索
- ディレクトリ構造全体に適用

**例：**
- `Read(**/.env*)`
  - ✅ マッチ: `.env`, `./sub1/.env`, `./sub1/sub2/.env.local`, `./deep/nested/dir/.env`
  - プロジェクト内の**あらゆる場所**にある.envファイル

- `Read(~/.aws/**)`
  - ✅ マッチ: `~/.aws/`配下の**すべてのファイルとディレクトリ**（再帰的）
  - 例: `~/.aws/config`, `~/.aws/credentials`, `~/.aws/cli/cache/file.json`

##### 比較表

| パターン | 対象 | 例 |
|---------|------|-----|
| `Read(.env)` | 特定のファイルのみ | `.env`のみ |
| `Read(.env*)` | 現在のディレクトリ内のパターンマッチ | `.env`, `.env.local`, `.env.production` |
| `Read(**/.env)` | すべてのサブディレクトリの特定ファイル | `.env`, `./sub/.env`, `./a/b/c/.env` |
| `Read(**/.env*)` | すべてのサブディレクトリのパターンマッチ | `.env*`に一致するすべてのファイル（再帰的） |

#### その他のパターン

##### 相対パス
`../` などで親ディレクトリを指定可能
- 例: `Read(../shared-config/**)`

##### 絶対パス
`~/` でホームディレクトリからの指定が可能
- 例: `Read(~/.aws/**)`, `Read(~/.ssh/id_*)`

## アクセス権限設定例

### 基本的な除外設定
```json
{
  "permissions": {
    "deny": [
      "Read(.env)",
      "Read(.env.local)",
      "Read(**/.env)",
      "Read(~/.aws/**)",
      "Read(~/.ssh/**)",
      "Edit(package.json)"
    ]
  }
}
```

### 危険なコマンドの確認設定（`permissions.ask`）

削除コマンドなど、危険な操作を実行する際に必ず確認を求める設定：

```json
{
  "permissions": {
    "ask": [
      "Bash(rm:*)"
    ]
  }
}
```

この設定により：
- `rm file.txt`、`rm -rf directory/`など、`rm`で始まるすべてのコマンド実行時に確認プロンプトが表示される
- サンドボックス内・外を問わず適用される
- ユーザーが承認しない限り実行されない

**プレフィックスマッチングの形式**:
- `:*`を使用してコマンドのプレフィックスをマッチング
- 例: `Bash(rm:*)` → `rm`で始まるすべてのコマンド
- 例: `Bash(git:*)` → `git`で始まるすべてのコマンド
- 例: `Bash(npm run:*)` → `npm run`で始まるすべてのコマンド

**その他の危険なコマンドの例**:
```json
{
  "permissions": {
    "ask": [
      "Bash(rm:*)",
      "Bash(sudo:*)",
      "Bash(chmod:*)",
      "Bash(chown:*)",
      "Edit(package.json)",
      "Edit(tsconfig.json)"
    ]
  }
}
```

### 追加ディレクトリと組み合わせた設定
```json
{
  "permissions": {
    "additionalDirectories": [
      "../shared-config/"
    ],
    "deny": [
      "Read(../shared-config/secrets/**)",
      "Edit(../shared-config/**)"
    ]
  }
}
```
この設定では：
- `../shared-config/`ディレクトリにアクセス可能
- ただし`secrets/`フォルダの読み取りは拒否
- `shared-config/`全体の編集も拒否（読み取りのみ可能）

### 特定のファイルのみ許可する設定
```json
{
  "permissions": {
    "additionalDirectories": [
      "../shared-config/"
    ],
    "deny": [
      "Read(../shared-config/**)"
    ],
    "allow": [
      "Read(../shared-config/common.json)",
      "Read(../shared-config/public/**)"
    ]
  }
}
```
この設定では：
- `shared-config/`全体の読み取りを拒否
- 例外として`common.json`と`public/`フォルダのみ読み取り可能

### 環境変数ファイルと認証情報の保護
```json
{
  "permissions": {
    "deny": [
      "Read(.env*)",
      "Read(**/.env*)",
      "Read(.envrc)",
      "Read(~/.aws/**)",
      "Read(~/.ssh/id_*)",
      "Read(~/.ssh/config)",
      "Read(**/credentials.json)",
      "Read(**/secrets/**)"
    ]
  }
}
```

### WebSearch/WebFetchツールのネットワーク制御

⚠️ **重要**: WebFetch権限では`domain:`プレフィックスを使用する必要があります。

#### 基本設定例
```json
{
  "permissions": {
    "deny": [
      "WebFetch(domain:*.internal.company.com)",
      "WebFetch(domain:*.secret-domain.com)",
      "WebFetch(domain:localhost)",
      "WebFetch(domain:127.0.0.1)"
    ]
  }
}
```
この設定では：
- 社内ドメインへのWebFetch/WebSearchアクセスを拒否
- localhostへのアクセスも拒否

⚠️ **注意**: bashコマンド（`curl`など）のネットワークアクセスは`permissions`ではなく`sandbox`で制御されます。

#### 制御すべきドメインのカテゴリ

##### 1. ローカルネットワーク・内部ネットワーク
```json
{
  "permissions": {
    "deny": [
      "WebFetch(domain:localhost)",
      "WebFetch(domain:127.0.0.1)",
      "WebFetch(domain:192.168.*)",
      "WebFetch(domain:10.*)",
      "WebFetch(domain:172.16.*)"
    ]
  }
}
```
**理由**: ローカルで動いているサービスや内部ネットワークの情報が外部に送信されるのを防ぐ

##### 2. 社内・組織内のドメイン
```json
{
  "permissions": {
    "deny": [
      "WebFetch(domain:*.internal.company.com)",
      "WebFetch(domain:*.corp.company.com)",
      "WebFetch(domain:*.local)",
      "WebFetch(domain:intranet.*)"
    ]
  }
}
```
**理由**: 社内システムや機密情報へのアクセスを防ぐ

##### 3. 管理画面・ダッシュボード
```json
{
  "permissions": {
    "deny": [
      "WebFetch(domain:admin.*)",
      "WebFetch(domain:*-admin.*)"
    ]
  }
}
```
**理由**: 管理画面のURLや構造が外部に送信されるのを防ぐ

⚠️ **注意**: パス指定（`*/admin/*`など）は`domain:`形式ではサポートされていません。ドメインレベルでの制御のみ可能です。

##### 4. 開発・ステージング環境
```json
{
  "permissions": {
    "deny": [
      "WebFetch(domain:*.dev.*)",
      "WebFetch(domain:*.staging.*)",
      "WebFetch(domain:*.test.*)",
      "WebFetch(domain:dev-*)"
    ]
  }
}
```
**理由**: 本番前の環境情報の漏洩を防ぐ

##### 5. 認証関連のドメイン
```json
{
  "permissions": {
    "deny": [
      "WebFetch(domain:auth.*)",
      "WebFetch(domain:login.*)",
      "WebFetch(domain:*-auth.*)"
    ]
  }
}
```
**理由**: 認証システムの情報漏洩を防ぐ

#### 危険なサイトへのアクセス制御

##### Claude側の多層セーフガード機能

Claude CodeのWebSearchとWebFetchツールには、**複数レイヤーのセーフガード機能**が実装されています：

###### 1. コンテンツベースのセーフガード

有害なコンテンツへのアクセスを防ぐルールが組み込まれており、以下のカテゴリは自動的にブロックされます：

- **ヘイトスピーチ、暴力、差別を助長するサイト**
- **過激派組織のサイトやアーカイブ**
- **児童虐待コンテンツ**
- **違法行為を助長するサイト**
- **マルウェア配布サイト**
- **プロンプトインジェクション攻撃を含むサイト**
- **自傷行為を助長するサイト**
- **ストーキング支援ツール**

###### 2. ドメインベースの制御機能

WebFetchツールには`allowed_domains`と`blocked_domains`パラメータが実装されています：

```python
# ブロック対象ドメインの指定
blocked_domains: ["malicious.com", "spam.example.com"]

# 許可ドメインのホワイトリスト指定
allowed_domains: ["example.com", "docs.example.com"]
```

###### 3. ネットワークレベルの制限

bashコマンド（`curl`、`wget`など）のネットワークアクセスは厳密に制限されており、以下の許可されたドメインのみアクセス可能：

- api.anthropic.com
- github.com
- npmjs.com、pypi.org（パッケージマネージャー）
- Ubuntu公式リポジトリ

アクセス拒否時は`x-deny-reason`ヘッダーで理由が返されます。

###### 4. 検索結果のフィルタリング

検索結果に有害なソースが含まれていた場合、**Claudeはそれらを無視し、引用や参照を行いません**。

##### `permissions.deny`による追加制御

上記のセーフガード機能に加えて、組織固有の要件に応じて追加の制御が可能です：

```json
{
  "permissions": {
    "deny": [
      "WebFetch(domain:*.suspicious-domain.com)",
      "WebFetch(domain:known-malware-site.com)",
      "WebFetch(domain:*.phishing-domain.*)"
    ]
  }
}
```

##### セーフガードの限界と注意点

⚠️ **重要な理解**:
- **多層防御**: 複数のレイヤーでセーフガードが実装されているが、100%の防御は不可能
- **Claude自身の判断**: システムレベルのブロックに加え、Claudeが内容を判断して追加の安全チェックを実施
- **ユーザー側の追加制御**: `permissions.deny`で組織固有のポリシーを追加可能

##### より厳格なアプローチ（許可リスト方式）
組織によっては、すべてのWebFetchを拒否して、信頼できるドメインのみ許可する方式も検討できます：

```json
{
  "permissions": {
    "deny": [
      "WebFetch(domain:*)"
    ],
    "allow": [
      "WebFetch(domain:*.github.com)",
      "WebFetch(domain:*.npmjs.com)",
      "WebFetch(domain:docs.*)",
      "WebFetch(domain:stackoverflow.com)",
      "WebFetch(domain:*.anthropic.com)"
    ]
  }
}
```

この方式では：
- デフォルトですべてのWebFetchアクセスを拒否
- 明示的に許可したドメインのみアクセス可能
- より高いセキュリティレベルを実現
- ただし、運用上の柔軟性は低下

## よくある保護対象と設定例

| 保護対象 | 設定例 | 権限種類 | 制御対象 |
|---------|--------|----------|----------|
| 環境変数ファイル | `Read(.env*)`, `Read(**/.env*)` | `deny` | ファイル読み取り |
| AWS認証情報 | `Read(~/.aws/**)` | `deny` | ファイル読み取り |
| SSH鍵 | `Read(~/.ssh/id_*)` | `deny` | ファイル読み取り |
| 秘密情報フォルダ | `Read(**/secrets/**)` | `deny` | ファイル読み取り |
| 重要な設定ファイル | `Edit(package.json)`, `Edit(tsconfig.json)` | `deny`または`ask` | ファイル編集 |
| WebSearch/WebFetchツール | `WebFetch(domain:*.internal.company.com)` | `deny` | ネットワークアクセス |
| 削除コマンド | `Bash(rm:*)` | `ask` | コマンド実行の確認 |
| 権限変更コマンド | `Bash(sudo:*)`, `Bash(chmod:*)` | `ask` | コマンド実行の確認 |

---

# まとめ：sandboxとpermissionsの使い分け

## それぞれの役割

### `sandbox`設定
- **対象**: bashコマンドの実行環境
- **制御内容**: ファイルシステム・ネットワークへのアクセス制限
- **対応OS**: macOS/Linuxのみ
- **利点**: コマンド実行を安全な環境に隔離

### `permissions`設定
- **対象**: Claude Codeのすべての操作
- **制御内容**: ファイル・ディレクトリ・ネットワークへのアクセス許可/拒否
- **対応OS**: すべて（Windows含む）
- **利点**: きめ細かいアクセス制御

## 推奨設定パターン

### パターン1: macOS/Linuxで最大限のセキュリティ
```json
{
  "sandbox": {
    "enabled": true,
    "autoAllowBashIfSandboxed": true,
    "allowUnsandboxedCommands": false
  },
  "permissions": {
    "ask": [
      "Bash(rm:*)",
      "Bash(sudo:*)"
    ],
    "deny": [
      "Read(.env*)",
      "Read(**/.env*)",
      "Read(~/.aws/**)",
      "Read(~/.ssh/**)",
      "WebFetch(domain:*.internal.company.com)",
      "WebFetch(domain:localhost)",
      "WebFetch(domain:127.0.0.1)"
    ]
  }
}
```

### パターン2: Windows環境でのセキュリティ
```json
{
  "permissions": {
    "ask": [
      "Bash(rm:*)",
      "Bash(sudo:*)"
    ],
    "deny": [
      "Read(.env*)",
      "Read(**/.env*)",
      "Read(~/.aws/**)",
      "Read(~/.ssh/**)",
      "WebFetch(domain:*.internal.company.com)",
      "WebFetch(domain:localhost)",
      "WebFetch(domain:127.0.0.1)"
    ]
  }
}
```

---

## 参考リンク

- [サンドボックス公式ドキュメント](https://code.claude.com/docs/ja/sandboxing)
- [設定リファレンス](https://code.claude.com/docs/ja/settings)
