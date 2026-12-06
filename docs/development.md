# 開発ガイド

## 技術スタック

- バックエンド: Rust (axum + tokio + rusqlite)
- フロントエンド: Svelte 5 + Vite + Sass

## 前提条件

- [Rust](https://rustup.rs/) (stable)
- [Node.js](https://nodejs.org/) 20.19以上または22.12以上とnpm (フロントエンドビルド用)
- Git、OpenSSL・SQLite向けのビルドツール（Debian/Ubuntuなら `build-essential pkg-config libssl-dev`）
- Python 3 (画面の試験のbrowserを取る `bin/browser` 用)

## セットアップ

```bash
git clone https://github.com/miyabisun/novel-server.git
cd novel-server

# フロントエンドの依存インストール + ビルド
cd client && npm install && npm run build && cd ..

# .env を作成
cp .env.example .env
```

## 起動

```bash
# 開発
cargo run

# 本番（リリースビルド）
cargo run --release

# または bin/dev で一括ビルド＆起動
bin/dev
```

`http://localhost:3000` にアクセスするとアプリケーションが表示されます。

フロントエンドの変更時は `cd client && npm run build` でリビルドしてください。

## コマンド一覧

commit 前に、次の順で手元で通します。GitHub Actions は tag の release ビルドだけを行います。

1. `cd client && npm test && npm run build && cd ..`: 画面の試験 (happy-dom) と、`cargo test` の画面の試験が開くbuild
2. `cargo fmt --check`・`cargo clippy --all-targets --all-features -- -D warnings`
3. `cargo test`: Rustの試験と、実binaryの画面を実際のbrowserで測る試験 (`tests/page.rs`)

画面の試験は2層です。配置・大きさ・実際の色・manifestとiconのように、browserのengineでしか確かめられない物だけを `tests/page.rs` に書き、ほかは `client/src/**/*.test.{js,ts}` (vitest + happy-dom) に書きます。
`tests/page.rs` は、Chrome for Testingの`chrome-headless-shell`を`bin/browser`で `${XDG_CACHE_HOME:-~/.cache}/chrome-for-testing/<バージョン>/` へ取り (初回だけnetworkへ出ます)、Chrome DevTools Protocol (CDP WebSocket) で直接操縦します。
browserは1つで、試験ごとに独立した `BrowserContext` を最大4並列で回します。環境変数 `CHROME_CDP_URL=ws://...` を指定すると、起動済みの `chrome-headless-shell` へ接続して再利用できます。serverはOSが選んだ空きportで起こし、DBは一時directoryに置きます。APIの応答はpageの中の偽物 (`tests/support/api.js`) が返し、小説サイトへは届きません。
`bin/browser` の試験は `python3 bin/test_browser.py` です。

| コマンド | 説明 |
|---------|------|
| `cd client && npm install && npm run build` | フロントエンドセットアップ + ビルド |
| `cd client && npm run fmt` | フロントエンドコードフォーマット (oxfmt) |
| `cd client && npm run lint` | フロントエンド lint (oxlint) |
| `cd client && npm test` | 画面の試験 (vitest + happy-dom) |
| `cargo run` | 開発サーバー起動 |
| `cargo run --release` | 本番サーバー起動 |
| `cargo build --release` | リリースビルド |
| `cargo test` | テスト実行 (`client/build` の画面を実際のbrowserで測る `tests/page.rs` を含む) |
| `cargo fmt --check` | Rust フォーマット検査 |
| `cargo clippy --all-targets --all-features -- -D warnings` | Rust lint |

## 環境変数

`.env.example` の内容:

```env
PORT=3000
DATABASE_PATH=./novel.db
# BASE_PATH=/novels
```

| 環境変数 | デフォルト | 説明 |
|---|---|---|
| `DATABASE_PATH` | `/data/novel.db` | SQLiteファイルのパス。上の`.env`例で`./novel.db`へ変更する |
| `PORT` | `3000` | サーバーのポート番号 |
| `BASE_PATH` | (なし) | リバースプロキシ配下で使う場合のパス |

親ディレクトリはアプリが作成しないため、書込み可能な場所を指定してください。
環境変数の全項目は[README](../README.md#environment-variables)を参照してください。

## Docker ビルド

RustはDockerfileの固定toolchainでビルドします。
release profileは`opt-level = 3`、`lto = false`です。
`codegen-units = 16`、`strip = true`も設定します。
小さなサイズ増を許容してビルド時間を抑えます。

cargo-chef が Rust の依存を、Bun の frozen lockfile が frontend の依存を分離します。
Cargoのversion更新だけなら、依存層とfrontendを再利用します。
アプリ本体は更新後のCargo.toml / Cargo.lockでビルドします。

公開ビルドは `v*.*.*` tag の push 時のみです。tag と Cargo version を照合し、
GHCR の `build-cache` tag に中間層を保存します (`mode=max`)。
製品の semver / `latest` tag とキャッシュは別です。

```bash
docker build -t novel-server .
docker run -p 127.0.0.1:3000:3000 -v novel-data:/data novel-server
```

## リバースプロキシ

### BASE_PATH なし（ルート配信）

```nginx
server {
    listen 80;
    server_name novels.example.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

### BASE_PATH あり（サブパス配信）

`.env` で `BASE_PATH=/novels` を設定した上で:

```nginx
location /novels {
    proxy_pass http://localhost:3000/novels;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
}
```

## マルチユーザー (Tailscale Serve)

Tailscale Serveは、tailnetの利用者の端末からの要求に`Tailscale-User-Login`ヘッダー (ログイン名) を付けて利用者を識別します。
クライアントが送った同名のヘッダーはServeが取り除きます。Serveを経ずにアプリへ届く経路を作らないでください。
このメールアドレスごとに、お気に入り・既読位置・RSSフィードを分離します。

- ヘッダーなしの場合はゲストユーザーとして動作
- 未知のメールアドレスは自動で `users` テーブルに登録される
- 追加の環境変数設定は不要
- ランキング・検索・小説本文など閲覧系 API はユーザー非依存（全ユーザー共通）

## SQLite 運用

### Volume マウントの注意点

SQLite は WAL モードで動作するため、DB ファイルと同じディレクトリに `*.db-wal` と `*.db-shm` が生成される。Volume マウントはファイル単位ではなくディレクトリ単位で行うこと。

```bash
# 正しい: ディレクトリをマウント
docker run -v novel-data:/data novel-server

# 誤り: ファイルだけマウントすると WAL/SHM が失われる
docker run -v ./novel.db:/data/novel.db novel-server
```

### バックアップ

稼働中のバックアップは SQLite の `.backup` コマンドを使う。ファイルコピーは WAL が未フラッシュの場合にデータ不整合を起こす可能性がある。

```bash
sqlite3 /data/novel.db ".backup /backup/novel-$(date +%Y%m%d).db"
```

### 旧 single-user バックアップの復元

現行版は旧 single-user DB の直接アップグレードを提供しない。`users` テーブルがなく、
`favorites` に `user_id` がない旧バックアップだけ、過去 tag `v0.2.12` の
`bin/migrate` を使ってから現行版へ戻す。現行 DB にはこのスクリプトを実行しない。

1. 整合性のあるバックアップ原本を保持し、稼働データとは別の作業ディレクトリへコピーする。
   WAL 未反映の DB ファイルだけをコピーしたものは使わない。
2. repository checkout から次を実行する（Bash・Git・sqlite3 CLI が必要）。
   パスと所有者メールアドレスは実際の値へ置き換える。旧スクリプトは SQL に値を埋め込むため、
   シングルクォートを含むパス・メールアドレスは使わない。

   ```bash
   restore_dir=$(mktemp -d)
   cp /backup/old-single-user.db "$restore_dir/novel.db"
   git show v0.2.12:bin/migrate > "$restore_dir/migrate"
   bash "$restore_dir/migrate" "$restore_dir/novel.db" 'owner@example.com'
   sqlite3 "$restore_dir/novel.db" 'PRAGMA integrity_check; PRAGMA foreign_key_check;'
   ```

3. 整合性検査が `ok`、外部キー違反が空であることと、お気に入り件数・指定所有者・
   タイトル・話数・既読位置が引き継がれたことを原本と照合する。整数以外の更新日時は
   `NULL` になり、現行版の同期で再取得される。失敗時は原本から新しいコピーでやり直す。
4. サービスを停止し、現在のデータディレクトリ全体を退避する。変換済み DB を配置し、
   以前の DB の WAL/SHM と混在させず、所有権・書込権限を合わせて現行版を起動する。
   お気に入り・既読位置を確認する。復旧が必要なら停止して退避したデータと対応版へ戻す。
