# 最終課題：Docker Compose による Web＋DB サーバ構築手順書

---

## 1. 目的と完成条件の定義

### ■ 目的
WSL2（Ubuntu）環境において、Docker Compose を活用し、Webサーバ（Apache/PHP）とデータベースサーバ（MariaDB）が連携する「2コンテナ構成」の環境を迅速かつ確実に再構築することを目的とする。
</br>

### ■ 完成条件

 - docker compose up -d コマンドにより、Web・DB両方のコンテナが正常に起動（Status: Up）していること。
 - Windows 側のブラウザから http://localhost:8080 にアクセスした際、PHP経由でデータベースへの接続テストが行われ、「データベース接続成功！」 という旨のメッセージが表示されること。
 - DBコンテナを停止・削除した後も、ボリューム機能によりデータが永続化されていること。

</br>

---

## 2. 全体構成図とポート設計

  本構成では、外部（ホストOS）から Web コンテナへアクセスし、Web コンテナが Docker 内部ネットワークを通じて DB コンテナと通信します。
</br>

### ■ 全体構成図

```bash
[ Windows Host (Browser) ]
       |
       | Port: 8080 (HTTP)
       v
+---------------------------+
| WSL2 (Ubuntu)             |
|  +---------------------+  |
|  | Docker Network      |  |
|  | (backend-net)       |  |
|  |                     |  |
|  |  [ Web Container ]  |  |
|  |  (PHP 8.2-Apache)  |  |
|  |          |          |  |
|  |          | Port: 3306 (Internal)
|  |          v          |  |
|  |  [ DB Container ]   |  |
|  |  (MariaDB 10.11)    |  |
|  |          |          |  |
|  +----------|----------+  |
|             |             |
|       [ DB Volume ]       |
+---------------------------+
```

### ■ ポート設計
| コンポーネント | コンテナ内ポート | ホスト公開ポート | 用途 |
| :--- | :---: |  :---: | ---: |
| Web Container | 80 | 8080 | HTTPリクエスト受付 |
| DB Container | 3306 | なし（内部のみ | WebコンテナからのDB接続 |
</br>
---

## 3. 前提条件

手順書を遂行するにあたり、以下の環境を前提とする。

### ■ 対象OS
- Ubuntu 24.04.4 LTS（WSL2 環境）

### ■ 実行環境
- ローカル PC  
  - Windows 11  
  - WSL2

### ■ 利用ツール
- Docker Desktop または Docker Engine（v29.x 以降推奨）
- Docker Compose  
  - Docker Desktop 同梱版、またはプラグイン版
- パッケージ管理：apt

### ■ ネットワーク条件
- インターネット接続が必要  
  - Docker イメージのプル  
  - パッケージ更新のため
- ポート 8080 がホスト側（Windows）で使用可能であること
</br>
</br>
---

## 4. 事前準備

OS の初期設定および Docker 環境の整備手順を以下に示す。
</br>


### ⓪ WSL のインストール

本手順は、Windows 11 のターミナル（PowerShell または コマンドプロンプト）を**管理者権限**で実行して行う。

#### 実行コマンド（PowerShell / 管理者）

```powershell
# WSLの有効化および、既定のUbuntuディストリビューションをインストールする
wsl --install

# WSLのカーネルを最新版に更新する（すでに導入済みの場合は最新化を行う）
wsl --update

# Ubuntu 24.04 を指定してインストールする
wsl --install -d Ubuntu-24.04
```


### 注意事項

1. `wsl --install` の実行後、**システムの再起動が必要な場合がある**。

2. インストール完了後、Ubuntu のターミナルが自動的に起動する。

3. 初回起動時に以下の設定を求められる。
   - Linux ユーザー名
   - パスワード

   任意の値を入力し、初期設定を完了させること。


### 確認方法

以下のコマンドでインストール状況を確認できる。

```powershell
wsl -l -v
```

`Ubuntu-24.04` が表示され、バージョンが `2` となっていれば WSL2 環境の構築は完了している。


---


### ① パッケージ情報の更新

システムのパッケージリストを最新にし、既存のパッケージをアップグレードする。

```bash
# リポジトリ情報の更新と、インストール済みパッケージの最新化
sudo apt update && sudo apt upgrade -y
```

</br>

---

### ② Docker のインストールと権限設定

標準リポジトリではなく、最新版を利用するために Docker 公式リポジトリからインストールを行う。

※ すでに完了している場合も、手順書の再現性を担保するために記載する。


```bash
# 必要な依存パッケージ（HTTPS経由の通信用など）をインストールする
sudo apt update && sudo apt install -y ca-certificates curl gnupg

# Docker公式のGPG鍵を保存するためのディレクトリを作成する
sudo install -m 0755 -d /etc/apt/keyrings

# Docker公式のGPG鍵をダウンロードし、信頼できる鍵として登録する
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# 公開鍵の読み取り権限を全てのユーザーに付与する
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Dockerリポジトリをaptのソースリストに追加する
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 新しく追加したリポジトリのパッケージ情報を取得する
sudo apt update

# Docker本体、CLI、Composeプラグインなどを一括インストールする
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# 現在のユーザーをdockerグループに追加し、sudoなしでの実行を許可する
sudo usermod -aG docker $USER
```

**注意:**  
グループ設定を反映させるため、設定後は一度ログアウトするか、以下のコマンドを実行すること。

```bash
# ログアウトせずにグループ設定の変更を現在のシェルに反映させる
newgrp docker
```

</br>

---

### ③ ファイアウォール（UFW）の設定

サーバの基本的な保護として、必要なポートのみを許可する。

```bash
# パッケージリストの再更新
sudo apt update 

# ファイアウォール管理ツール「ufw」をインストールする
sudo apt install ufw -y

# Web アクセス用のポート 8080 を許可
sudo ufw allow 8080/tcp

# SSH 接続（必要に応じて）を許可
sudo ufw allow 22/tcp

# ファイアウォールを有効化
sudo ufw enable

```
**注意:** <br>
Command may disrupt existing ssh connections. Proceed with operation (y|n)? と聞かれる時があります。<br>聞かれたら y を入力して Enter を押してください。（WSL2 の場合は SSH 接続が切れる心配はありません）

**補足:**  
WSL2 の場合、Windows 側のファイアウォールも影響するため、接続できない場合は Windows 側の設定も確認すること。

</br>

---

### ④ 作業用ディレクトリ構造の作成

プロジェクトを管理するためのディレクトリ構成を定義する。

```bash
# プロジェクトのルートディレクトリと、Web 公開用ディレクトリを一括作成
mkdir -p ~/my-web-app/html

# 作業ディレクトリへ移動
cd ~/my-web-app
```
</br>

これで事前準備は終わり。
</br>

---
## 5. 構築手順
ここから構築に入っていく。</br>
本手順では、セキュリティに配慮し、データベースのパスワードなどの機密情報を `docker-compose.yml` に直接記載せず、`.env` ファイルで管理する手法を採用する。</br>
以下のコマンドはそのままコピペすることでよいものにしている。

---

### ① 環境変数ファイル（.env）の作成

機密情報を一括管理するためのファイルを作成する。  
このファイルは通常、Git 等の共有対象から除外する。

- **保存パス:** `~/my-web-app/.env`  
- **権限:** `600 (-rw-------)`

```bash
cat <<'EOF' > ~/my-web-app/.env
# Database Settings
MYSQL_ROOT_PASSWORD=top_secret_root_pass
MYSQL_DATABASE=webapp_db
MYSQL_USER=app_user
MYSQL_PASSWORD=app_user_pass
EOF

chmod 600 ~/my-web-app/.env
```

</br>

---

### ② Docker Compose 設定ファイル（docker-compose.yml）の作成

2 つのコンテナの連携を定義する。  
`.env` で定義した変数を `${変数名}` の形式で呼び出す。

- **保存パス:** `~/my-web-app/docker-compose.yml`

```bash
cat <<'EOF' > ~/my-web-app/docker-compose.yml
services:
  # Webサーバ (Apache + PHP 8.2)
  web:
    image: php:8.2-apache
    container_name: web-server
    ports:
      - "8080:80"
    volumes:
      - ./html:/var/www/html
    depends_on:
      - db
    networks:
      - backend-net
    environment:
      MARIADB_DATABASE: ${MYSQL_DATABASE}
      MARIADB_USER: ${MYSQL_USER}
      MARIADB_PASSWORD: ${MYSQL_PASSWORD}
    command: >
      sh -c "docker-php-ext-install pdo_mysql && apache2-foreground"

  # データベースサーバ (MariaDB 10.11)
  db:
    image: mariadb:10.11
    container_name: db-server
    restart: always
    environment:
      MARIADB_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MARIADB_DATABASE: ${MYSQL_DATABASE}
      MARIADB_USER: ${MYSQL_USER}
      MARIADB_PASSWORD: ${MYSQL_PASSWORD}
    networks:
      - backend-net
    volumes:
      - db-data:/var/lib/mysql

networks:
  backend-net:
    driver: bridge

volumes:
  db-data:
EOF
```

</br>

---

### ③ 接続テスト用プログラム（index.php）の作成

環境変数を使用して DB 接続を確認するコードを作成する。

- **保存パス:** `~/my-web-app/html/index.php`

```bash
cat <<'EOF' > ~/my-web-app/html/index.php
<?php
// .envの内容はコンテナ内の環境変数として反映される
$host = 'db';
$db   = getenv('MARIADB_DATABASE');
$user = getenv('MARIADB_USER');
$pass = getenv('MARIADB_PASSWORD');

try {
    $dsn = "mysql:host=$host;dbname=$db;charset=utf8mb4";
    $pdo = new PDO($dsn, $user, $pass);
    echo "<h1>データベース接続成功！</h1>";
    echo "<p>環境変数 (.env) を利用した Web + DB 連携が正常に動作しています。</p>";
} catch (PDOException $e) {
    echo "<h1>接続失敗...</h1>";
    echo "エラー内容: " . $e->getMessage();
}
?>
EOF
```
</br>
これで構築は終わり。

</br>

---
## 6. 動作確認と検証

作成した設定ファイルに基づき、コンテナを起動して環境の動作確認を行う。

---

### ① サービスの起動

まずは作業ディレクトリに移動し、Docker Compose を使用してコンテナ群をバックグラウンドで起動する。
</br>

#### 実行コマンド

```bash
# 作業ディレクトリへ移動する
cd ~/my-web-app   

# 設定ファイルを読み込み、コンテナの構築・起動をバックグラウンドで実行する
docker compose up -d   
```
</br>

**【実行結果スクリーンショット】**

![コンテナ起動のコマンド結果](./images/docker_ps.png)

</br>

---

### ② コンテナの起動状態確認

すべてのサービスが正常に起動し、待機状態にあることを確認する。

#### 実行コマンド

```bash
# 稼働中のコンテナ一覧とそのステータスを表示する
docker compose ps
```

#### 判定基準

- `web-server` および `db-server` の **STATUS** が `Up` または `running` であること
- `web-server` のポートが`0.0.0.0:8080->80/tcp`と表示されていること

</br>

**【実行結果スクリーンショット】**

![コンテナ起動状態の確認結果](./images/docker_ps_result.png)

</br>

---

### ③ ブラウザによるアプリケーション動作確認（疎通検証）

Web サーバが起動し、かつ内部ネットワーク経由でデータベースと連携できているかを確認する。

#### 確認手順

1. ホスト OS（Windows）のブラウザを起動する  
2. アドレスバーに以下を入力しアクセスする  

```
http://localhost:8080
```

#### 判定基準

画面に以下のメッセージが表示されること。

- 「データベース接続成功！」
- 「環境変数 (.env) を利用した Web + DB 連携が正常に動作しています。」

</br>

**【実行結果スクリーンショット】**

![ブラウザでの接続成功画面](./images/browser_success.png)

</br>

---

### ④ コンテナ間ネットワークの疎通確認

Web コンテナから DB コンテナへ、Docker 内部ネットワークの名前解決（DNS）が機能しているかを確認する。

#### 実行コマンド

```bash
# Web コンテナ内から DB コンテナに対して疎通確認パケットを 3 回送信
docker compose exec web ping -c 3 db
```

#### 判定基準

- `64 bytes from db...` のように応答があること
- パケットロスが `0%` であること

</br>

**【実行結果スクリーンショット】**

![コンテナ間ping疎通確認結果](./images/ping_success.png)

</br>
※ 初回実行時に `ping: command not found` と表示された場合は、以下を実行後に再試行する。

```bash
# コンテナとネットワークを停止・削除する（ボリュームは維持）
docker compose exec web apt-get update

# コンテナを再構築して起動し、データが引き継がれるか確認する
docker compose exec web apt-get install -y iputils-ping
```

</br>

---

### ⑤ データベースの永続化確認

コンテナを破棄してもデータが保持される「永続化」が機能しているかを確認する。

#### 確認手順

```bash
# 稼働中のコンテナとネットワークを停止・削除する
docker compose down

# コンテナを再構築して起動し、以前のデータが維持されているか確認する
docker compose up -d
```

再度ブラウザで `http://localhost:8080` にアクセスし、エラーなく接続できることを確認する。

#### 判定基準

- コンテナの再作成後も、`.env` で指定した DB 設定に基づき正常に接続が維持されていること
- ボリューム `db-data` によりデータが保持されていること

</br>

---
## 7. トラブルシューティング

本環境の構築において発生しうる代表的な問題と、その解決策を以下にまとめる。

| 事象 | 原因 | 解決策 |
|------|------|--------|
| YAML インデントエラー | `docker-compose.yml` 内のスペース不足やタブ文字の混入 | `docker compose config` で構文を確認し、**半角スペース2つ**で階層を整える（タブは使用しない） |
| Access denied (user '') | Web コンテナ側に環境変数が渡っておらず、接続情報が空になっている | `docker-compose.yml` の `web` サービス配下に `environment` 項目を正しく記述する |
| Access denied（パスワード不一致） | 過去の構築時のボリューム残存により、新しい `.env` の値が反映されていない | `docker compose down -v` でボリュームを完全削除してから再起動（初期化）する |
| ping: command not found | ベースイメージ（PHP）に診断用ツールが含まれていない | `apt-get update && apt-get install -y iputils-ping` をコンテナ内で実行する |
| ufw: command not found | OS（Ubuntu）にファイアウォール管理ツールが未導入 | `sudo apt install ufw` を実行してインストールする |

</br>

データベースコンテナは「初回起動時のみ」初期化スクリプトが実行される仕様である。  
そのため、パスワードなどの設定変更時には既存ボリュームを削除しない限り変更が反映されない。

</br>

---
## 8. セキュリティ配慮

本構成では、発展的要素として以下のセキュリティ施策を講じている。
</br>

---

### ① 秘密情報の分離（.env の活用）

データベースのルートパスワードや接続ユーザー情報を  
`docker-compose.yml` にハードコードせず、外部ファイル `.env` に分離した。

**メリット**

- 設定ファイル（YAML）を GitHub 等で共有しても機密情報が漏洩しない

**運用上の配慮**

- 手順書にはダミー値を記載
- 実環境では `chmod 600 .env` により所有者以外からの読み取りを制限

</br>

---

### ② 最小権限の原則に基づくポート開放

ホスト側（Windows / Ubuntu）に対して公開するポートを  
Web サービスの **8080 番のみ**に限定している。

#### MariaDB（3306番）の隔離

- DB コンテナのポートはホスト側にマッピングしない
- Docker 内部ネットワーク（`backend-net`）内でのみ Web コンテナと通信可能

これにより、外部からの直接的な DB 攻撃を防止している。

</br>

---

### ③ ファイアウォール（UFW）によるアクセス制御

OS レベルで `ufw` を有効化し、意図しないポートへの接続を遮断している。

**許可設定**

- `8080/tcp`（Web）
- `22/tcp`（SSH）

</br>

---

### ④ コンテナ実行権限の管理

`sudo` なしで Docker コマンドを実行できるよう、ユーザーを `docker` グループに所属させている。

これは利便性向上と同時に、不要な `sudo` 実行を減らすことで操作ミスによるシステム全体への影響を抑制する配慮である。

</br>

---
## 参考資料

- [Docker Compose 概要（公式ドキュメント）](https://docs.docker.com/compose/)
- [MariaDB Official Image（Docker Hub）](https://hub.docker.com/_/mariadb)
- [PHP Official Image（Docker Hub）](https://hub.docker.com/_/php)
