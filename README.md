## 1. 目的と完成条件

### 1.1 目的
本手順書は、Docker Compose を用いて「Webサーバー（WordPress）」と「データベース（MySQL）」の2つのコンテナが連携して動作する環境を構築することを目的とする。コンテナ技術を利用することで、ホスト環境を汚さずに迅速かつ再現性の高いWebサービス環境を立ち上げる。

### 1.2 完成条件
以下の条件を満たした状態を完成とする。
1.  ブラウザから `http://<サーバIP>:8000` にアクセスし、WordPressの初期インストール画面が表示されること。
2.  サーバ再起動後もデータ（投稿データやDB設定）が保持されていること（永続化の確認）。

## 2. 前提条件

本手順書は以下の環境で動作確認を行っている。

* **OS:** Ubuntu 22.04 LTS (サーバー版)
* **実行環境:** WSL2
* **コンテナエンジン:** Docker Engine 24.0.x 以上
* **オーケストレーション:** Docker Compose v2.x
* **ネットワーク:** インターネット接続があり、TCP 8000番ポートでの通信が可能であること。

## 3. 全体構成図とポート設計

### 3.1 構成概要
Docker Composeにより、以下の2つのサービスを定義し、専用の内部ネットワークで接続する。

1.  **db (MySQL 5.7):** データ保存用データベース。外部にはポートを公開せず、内部ネットワークのみで通信する。
2.  **wordpress (WordPress Latest):** Webアプリケーション。ホスト側のポート `8000` をコンテナのポート `80` に転送する。

### 3.2 ポート設計
| サービス名 | コンテナポート | ホストポート | 役割 |
| --- | --- | --- | --- |
| wordpress | 80/tcp | 8000/tcp | HTTPアクセス用 |
| db | 3306/tcp | 公開なし | DB接続用（内部通信のみ） |

## 4. 事前準備

作業を行うためのディレクトリ作成と、Docker環境の確認を行う。

### 4.1 作業ディレクトリの作成
本プロジェクト用のディレクトリを作成し、移動する。

```bash
# ホームディレクトリ配下に wordpress-project フォルダを作成
mkdir -p ~/wordpress-project

# 作成したディレクトリに移動
cd ~/wordpress-project
```

### 4.2 Dockerの動作確認
DockerおよびDocker Composeがインストールされ、起動していることを確認する。

```bash
# Dockerのバージョン確認
docker --version

# Docker Composeのバージョン確認
docker compose version

# Dockerデーモンが起動しているか確認（Active: active (running)であること）
sudo systemctl status docker
```

## 5. 構築手順

本手順では、セキュリティを高めるため環境変数を別ファイル（`.env`）で管理する方法を採用する。

### 5.1 環境変数ファイル (.env) の作成
パスワードなどの機密情報をコード内に直接記述しないよう、`.env` ファイルを作成する。

```bash
# .envファイルを新規作成して編集
nano .env
```

**ファイル内容 (.env):**
※パスワードは強力なものに適宜変更すること。

```env
# MySQLのルートパスワード
MYSQL_ROOT_PASSWORD=complex_root_password_123

# WordPress用データベース名
MYSQL_DATABASE=wordpress

# WordPress用ユーザー名
MYSQL_USER=wp_user

# WordPress用パスワード
MYSQL_PASSWORD=complex_wp_password_123
```

### 5.2 docker-compose.yml の作成
サービス定義ファイルを作成する。`fi.md` のセキュリティ要件に従い、パスワード部分は `.env` の変数を参照する記述とする。

```bash
# docker-compose.ymlファイルを新規作成して編集
nano docker-compose.yml
```

**ファイル内容 (docker-compose.yml):**

```yaml
version: '3.8'

services:
  # --- 1. データベース (MySQL) ---
  db:
    # Docker Hub公式のMySQL 5.7イメージを使用
    image: mysql:5.7
    # エラー等で停止しても自動で再起動する設定
    restart: always
    # データベースの初期設定（.envファイルの変数を読み込む）
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    # データの永続化設定
    volumes:
      - db_data:/var/lib/mysql
    # 内部ネットワークへの参加
    networks:
      - wp_net

  # --- 2. Webサーバー (WordPress) ---
  wordpress:
    # Docker Hub公式のWordPress最新版イメージを使用
    image: wordpress:latest
    # 自動再起動の設定
    restart: always
    # ポート転送設定（ホスト8000 -> コンテナ80）
    ports:
      - "8000:80"
    # WordPressの接続設定
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: ${MYSQL_USER}
      WORDPRESS_DB_PASSWORD: ${MYSQL_PASSWORD}
      WORDPRESS_DB_NAME: ${MYSQL_DATABASE}
    # コンテンツデータの永続化設定
    volumes:
      - wp_data:/var/www/html
    # DBと同じネットワークに参加
    networks:
      - wp_net

# データ永続化領域（ボリューム）の定義
volumes:
  db_data:
  wp_data:

# ネットワークの定義
networks:
  wp_net:
```

### 5.3 コンテナの起動
バックグラウンドモード（`-d`）でコンテナを起動する。

```bash
# コンテナの構築と起動
docker compose up -d

# 実行結果例:
# [+] Running 3/3
#  Network wordpress-project_wp_net       Created
#  Container wordpress-project-db-1       Started
#  Container wordpress-project-wordpress-1 Started
```

## 6. 動作確認と検証

### 6.1 コンテナ稼働状態の確認
コンテナが正常に `Up` 状態であることを確認する。

```bash
# コンテナの状態一覧を表示
docker compose ps

# 期待される出力例:
# NAME                IMAGE              STATUS          PORTS
# ...-db-1           mysql:5.7          Up 20 seconds   3306/tcp
# ...-wordpress-1    wordpress:latest   Up 20 seconds   0.0.0.0:8000->80/tcp
```

### 6.2 疎通確認（Webブラウザ）
Webブラウザを開き、以下のURLにアクセスする。

* URL: `http://<サーバのIPアドレス>:8000`
    * ローカル環境の場合: `http://localhost:8000`

**確認事項:**
WordPressの言語選択画面（または初期設定画面）が表示されれば、WebサーバとDBサーバの連携は成功している。

### 6.3 永続化の検証
データが消えないことを確認する。

1.  WordPressの画面に従い、サイトタイトルなどを入力してインストールを完了させる。
2.  一度コンテナを停止・削除する。
    ```bash
    docker compose down
    ```
3.  再度コンテナを起動する。
    ```bash
    docker compose up -d
    ```
4.  ブラウザで再度アクセスし、インストール画面ではなく「ログイン画面」や「作成したサイト」が表示されれば、ボリューム（`db_data`, `wp_data`）による永続化が成功している。

## 7. トラブルシューティング

### 7.1 "Error establishing a database connection" が表示される場合
* **原因:** MySQLの起動完了前にWordPressが接続を試みた、またはパスワード設定の不一致。
* **対処:**
    1.  MySQLの初期化には数分かかる場合があるため、1〜2分待ってからリロードする。
    2.  `.env` ファイルの設定値と、`docker-compose.yml` の記述（変数名）が一致しているか確認する。
    3.  ログを確認する: `docker compose logs db`

### 7.2 ポート8000でアクセスできない場合
* **原因:** ファイアウォールで8000番が許可されていない、または他のアプリが使用中。
* **対処:**
    1.  ファイアウォールの設定を確認（例: `sudo ufw allow 8000/tcp`）。
    2.  ポート競合を確認: `sudo lsof -i :8000`
    3.  競合している場合、`docker-compose.yml` の `ports` を `"8080:80"` などに変更して再起動する。

## 8. セキュリティ配慮

本構築では以下のセキュリティ対策を実施した。

1.  **環境変数の分離:**
    パスワード等の機密情報を `docker-compose.yml` に直接記述せず、`.env` ファイルに分離した。これにより、構成ファイルをGit等で共有する際も `.env` を除外（`.gitignore`）することで秘密情報の流出を防ぐことができる。
2.  **特権コンテナの回避:**
    `privileged: true` などの不要な特権付与を行わず、標準的な権限で動作させている。
3.  **公式イメージの使用:**
    Docker Hubの `Official Image` を使用し、信頼性を確保している。

## 9. 参考資料

* Docker Hub - WordPress Official Image: [https://hub.docker.com/_/wordpress](https://hub.docker.com/_/wordpress)
* Docker Hub - MySQL Official Image: [https://hub.docker.com/_/mysql](https://hub.docker.com/_/mysql)
* Docker Compose ドキュメント: [https://docs.docker.com/compose/](https://docs.docker.com/compose/)