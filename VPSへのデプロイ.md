# VPS へのデプロイ

まっさらな VPS にバーチャルゲームセンターを置いて、`https://example.com/arcade/` で公開するまでの手順です。
例として **Ubuntu 24.04 + nginx** を使います。Caddy・Apache を使う場合の書き方は [5. リバースプロキシ](#5-リバースプロキシnginx) の後にあります。

以下の値は例です。自分の環境に合わせて読み替えてください。

| 例の値 | 意味 |
|---|---|
| `example.com` | 公開するドメイン（VPS の IP アドレスを指す A レコード（IPv6 なら AAAA）を DNS に作っておく） |
| `/arcade/` | 置くパス。ドメインの直下（`https://example.com/`）に置くこともできます（[ドメインの直下に置く](#ドメインの直下に置くとき)） |
| `8791` | アプリが待ち受けるポート（`127.0.0.1` だけ。外には開けない） |
| `0.7.0` | 版（リポジトリの `package.json` の `version`） |

## 0. 用意するもの

- VPS（Linux・メモリ 1 GB 以上・x86_64 か arm64）と、root になれるユーザー（`sudo`）
- ドメイン（Let's Encrypt で https にするため）
- 手元の PC（Windows / macOS / Linux）に **Node.js 22.13 以上**と git（tar を作るため。サーバで作ることもできます → [サーバで tar を作る](#サーバで-tar-を作るとき)）

## 1. 手元の PC で tar を作る

```bash
git clone https://github.com/kijitora-no-hito/virtual_arcade.git
cd virtual_arcade
npm ci
npm run package
```

- `release/virtual-arcade-0.7.0.tar.gz` と、その SHA-256 の値が書かれた `.sha256` ができます。
- tar の中身はそのまま動く形です（`server.js`・`lib/app.js`・`public/`・`tools/hash-admin.mjs`・`deploy/`）。**サーバで `npm install` は要りません。**
- 店内の BGM に自分の曲を足すときは、`npm run package` の前に `data/bgm/` に置きます（置き方と権利の注意は `data/bgm/README.md`）。置かなくても、ブラウザの中で合成するオリジナル曲が流れます。

## 2. サーバの準備

### 2-1. パッケージと、ファイアウォール

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y nginx certbot python3-certbot-nginx curl xz-utils
sudo ufw allow OpenSSH
sudo ufw allow 'Nginx Full'      # 80 と 443
sudo ufw enable
```

**8791 は開けません**（アプリは 127.0.0.1 だけで待ち受け、外からは nginx を通します）。

### 2-2. 専用の Node.js を置く

アプリ専用の Node を `/opt/virtual-arcade/node` に置きます（サーバの他のプログラムの Node と分けておくと、片方の更新がもう片方に響きません）。

```bash
# 版は Node 22 系の最新（https://nodejs.org/dist/latest-v22.x/ を見て決める）。arm64 の VPS なら NODE_ARCH=linux-arm64
NODE_VER=v22.20.0
NODE_ARCH=linux-x64
cd /tmp
curl -fsSLO https://nodejs.org/dist/${NODE_VER}/node-${NODE_VER}-${NODE_ARCH}.tar.xz
curl -fsSLO https://nodejs.org/dist/${NODE_VER}/SHASUMS256.txt
grep " node-${NODE_VER}-${NODE_ARCH}.tar.xz\$" SHASUMS256.txt | sha256sum -c -    # 「OK」と出ること
sudo mkdir -p /opt/virtual-arcade/node
sudo tar -xJf node-${NODE_VER}-${NODE_ARCH}.tar.xz -C /opt/virtual-arcade/node --strip-components=1 --no-same-owner
/opt/virtual-arcade/node/bin/node -v       # v22.20.0 など（22.13 以上）
rm -f node-${NODE_VER}-${NODE_ARCH}.tar.xz SHASUMS256.txt
```

### 2-3. 専用ユーザーと置き場所

```bash
sudo useradd --system --home-dir /opt/virtual-arcade --shell /usr/sbin/nologin virtual-arcade
sudo mkdir -p /opt/virtual-arcade/releases
```

| 場所 | 中身 |
|---|---|
| `/opt/virtual-arcade/node/` | 専用の Node |
| `/opt/virtual-arcade/releases/virtual-arcade-<版>/` | アプリ（版ごとにフォルダを分ける） |
| `/opt/virtual-arcade/current` | 使う版のフォルダへのリンク |
| `/var/lib/virtual-arcade/` | データベース（`virtual_arcade.db`。systemd が作る） |
| `/etc/virtual-arcade/admin.env` | 管理者の合言葉のハッシュ（root だけが読める） |

## 3. tar を送って置く

PC からサーバへ送ります（`scp`、Windows なら WinSCP など）。

```bash
# PC で
scp release/virtual-arcade-0.7.0.tar.gz you@example.com:~/
```

```bash
# サーバで
sha256sum ~/virtual-arcade-0.7.0.tar.gz          # PC の release/….sha256 と同じ値か確かめる
sudo tar -xzf ~/virtual-arcade-0.7.0.tar.gz -C /opt/virtual-arcade/releases --no-same-owner
sudo chown -R root:root /opt/virtual-arcade/releases/virtual-arcade-0.7.0
sudo ln -sfn /opt/virtual-arcade/releases/virtual-arcade-0.7.0 /opt/virtual-arcade/current
```

試しに起動して、答えが返るか確かめます（確かめたら Ctrl+C で止める）。

```bash
sudo -u virtual-arcade env HOST=127.0.0.1 PORT=8791 BASE_PATH=/arcade DB_PATH=/tmp/va-check.db \
  /opt/virtual-arcade/node/bin/node /opt/virtual-arcade/current/server.js
# 別の端末で： curl -s http://127.0.0.1:8791/arcade/api/meta   → {"version":"0.7.0", … と返る
sudo rm -f /tmp/va-check.db*
```

## 4. 管理者の合言葉と、systemd で常駐させる

### 4-1. 管理者の合言葉（置かなくても動きます）

管理者は、お知らせ・発言の削除・退室・ポスターの固定・予約の取り消しなどができる人です。合言葉は自分で決め（20 文字以上をすすめます）、**ハッシュだけ**をサーバに置きます。

```bash
/opt/virtual-arcade/node/bin/node /opt/virtual-arcade/current/tools/hash-admin.mjs
# 「管理者の合言葉:」に入力する（画面には出ない）→ scrypt:…:… の 1 行が出る
sudo install -d -m 0700 /etc/virtual-arcade
sudo install -m 0600 /dev/null /etc/virtual-arcade/admin.env
sudoedit /etc/virtual-arcade/admin.env
# 中身は 1 行：ADMIN_PASS_HASH=scrypt:…:…
```

合言葉そのものは、自分のパスワード管理ツールなどに保管してください（サーバには残りません）。

### 4-2. systemd のユニット

tar に入っているユニットをそのまま使えます（`/arcade`・`8791` 以外にするなら、入れた後に `PORT` / `BASE_PATH` を直す）。

```bash
sudo install -m 0644 /opt/virtual-arcade/current/deploy/virtual-arcade.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now virtual-arcade
systemctl status virtual-arcade --no-pager
journalctl -u virtual-arcade -n 20 --no-pager      # 「サーバ起動: http://127.0.0.1:8791/arcade/ …」
curl -s http://127.0.0.1:8791/arcade/api/meta; echo
```

ユニットには、専用ユーザーで動かす・書けるのは `/var/lib/virtual-arcade` だけ・メモリは 256 MB まで、などの守りが書いてあります。
人数・時間などを変えたいときは `Environment=` の行を足して `sudo systemctl daemon-reload && sudo systemctl restart virtual-arcade`（一覧は [[環境変数|環境変数]]）。

## 5. リバースプロキシ（nginx）

`/etc/nginx/sites-available/example.com` を作ります（すでにサイトがあるなら、その `server { … }` の中に 3 つの `location` だけを足す）。

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name example.com;

    # /arcade → /arcade/（ページの中の相対パスのため）
    location = /arcade { return 301 /arcade/; }

    # WebSocket（/arcade/ws ちょうど）
    location = /arcade/ws {
        proxy_pass http://127.0.0.1:8791;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_read_timeout 120s;
    }

    # ページ・API・ゲーム・BGM
    location /arcade/ {
        proxy_pass http://127.0.0.1:8791;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/example.com /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
sudo certbot --nginx -d example.com        # https にする（443 の設定と 80 → 443 の転送を certbot が足す）
```

- `proxy_pass http://127.0.0.1:8791;` の**末尾に `/` やパスを付けない**でください（パスをそのまま渡す必要があります）。
- `X-Forwarded-For` は必ず渡してください。アプリは回数制限（荒らし対策）を接続元の IP ごとに数えます（IP は保存しません）。渡さないと、全員が 1 人として数えられて、すぐ制限にかかります。
  アプリは「直前が 127.0.0.1 のときだけ、X-Forwarded-For の最後の 1 つ」を使います（`TRUST_PROXY=loopback`）。

### Caddy を使うとき

Caddy は https の証明書を自動で取り、WebSocket もそのまま通します。`/etc/caddy/Caddyfile`：

```caddy
example.com {
    redir /arcade /arcade/ 301
    reverse_proxy /arcade/* 127.0.0.1:8791
}
```

`sudo systemctl reload caddy`。

### Apache を使うとき

tar の `deploy/apache-arcade.inc` が使えます。https の `<VirtualHost *:443>` の中に `Include` してください（必要なモジュール：`proxy`・`proxy_http`・`proxy_wstunnel`・`alias`。Ubuntu は `sudo a2enmod proxy proxy_http proxy_wstunnel`）。
ファイルの先頭に注意書きがあります（WebSocket の行の行き先はホストまでにする、など）。

### ドメインの直下に置くとき

`BASE_PATH` を空にします（ユニットの `Environment=BASE_PATH=/arcade` の行を消す）。nginx は `location = /ws { … }`（WebSocket）と `location / { … }` に、Caddy は `reverse_proxy 127.0.0.1:8791` だけにします。

## 6. 確かめる

```bash
curl -s -o /dev/null -w '%{http_code}\n' https://example.com/arcade/          # 200
curl -s https://example.com/arcade/api/meta; echo                              # {"version":"0.7.0", …
curl -s -o /dev/null -w '%{http_code}\n' -m 3 --http1.1 -H 'Connection: Upgrade' -H 'Upgrade: websocket' \
     -H 'Sec-WebSocket-Version: 13' -H 'Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==' https://example.com/arcade/ws   # 101
```

ブラウザで `https://example.com/arcade/` を開き、名前と見た目を決めて入店します。床をクリックして歩けるか、別のブラウザ（シークレットウィンドウ）から入った人が見えるか、チャットが届くかを確かめます。
合言葉を置いたなら、右上の［管理者］から入って管理者になれるかも確かめます。

**接続元の IP が届いているかの確認**：管理者の窓で、間違った合言葉を 6 回続けて入れると 6 回目が「合言葉の入力が多すぎます」になります（10 分で戻る）。
その間に別の回線（スマホのモバイル回線など）から入力できれば、IP は正しく届いています（できなければ、全員が 1 人として数えられています → `X-Forwarded-For` の設定を見直す）。

これで公開できました。続きは [[更新と運用|更新と運用]] を見てください。

---

### サーバで tar を作るとき

PC で作れない場合は、サーバで作ることもできます（作るときだけメモリを 1 GB ほど使います）。

```bash
git clone https://github.com/kijitora-no-hito/virtual_arcade.git ~/virtual_arcade
cd ~/virtual_arcade
PATH=/opt/virtual-arcade/node/bin:$PATH npm ci
PATH=/opt/virtual-arcade/node/bin:$PATH npm run package
ls release/          # virtual-arcade-0.7.0.tar.gz → 手順 3 の「サーバで」から
```
