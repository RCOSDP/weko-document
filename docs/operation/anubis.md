# Anubis によるボット対策（nginx auth_request 方式）

## 概要

分散 IP（住宅用プロキシ等）から来るクローラーにより、`/records/<id>/file_details/` などの
重い HTML ページへのアクセスが集中し、uWSGI ワーカーが枯渇する事象への対策として
[Anubis](https://github.com/TecharoHQ/anubis)（TecharoHQ, MIT License）を導入する。

Anubis は「ブラウザを名乗るクライアント」に JavaScript による Proof-of-Work（PoW）を課し、
通過したクライアントに署名付き Cookie を発行する。PoW を実行しない／できない
スクレイパーはページ本体に到達できなくなる。

per-IP のレート制限（`limit_req`）は分散クローラーには効かないため、
既存のグローバルレート制限（`file_details` 2r/s）と併用する。

- 対象リポジトリ: meral_weko（ブランチ `feature/nii_MERALPortal_pre`）
- Anubis バージョン: `ghcr.io/techarohq/anubis:v1.29.0`
- 作成日: 2026-12-11

## 方式の選択

Anubis には 2 つの動作モードがある。

| 方式 | 構成 | 採否 |
|---|---|---|
| A. サブリクエスト認証（auth_request） | nginx が `auth_request` で Anubis に可否を問い合わせ、許可されれば従来どおり `uwsgi_pass` | **採用** |
| B. リバースプロキシ | nginx → Anubis → (nginx 内部 listener) → uWSGI | 不採用 |

方式 A を採用した理由:

- Anubis は HTTP でしかバックエンドに転送できず、WEKO の `uwsgi_pass` を直接置き換えられない。
  方式 B では nginx に内部 listener を追加する必要があり構成が複雑になる。
- 方式 A は既存の location（Shibboleth、`/api/deposits` の auth_request、レート制限等）に
  手を入れず、**保護したい location に 2 行追加するだけ**で済む。
- location 単位で適用／除外を切り替えられ、切り戻しも容易。

## 構成

```
Client ──TLS──> nginx(443)
                  │
                  ├─ location / , ~ ^/records/[0-9]+/file_details/
                  │     auth_request ──> Anubis(:8923) /.within.website/x/cmd/anubis/api/check
                  │        200 → uwsgi_pass web:5000
                  │        401 → 307 /.within.website/?redir=...（チャレンジページ）
                  │        403 → 拒否（DENY ルール該当）
                  │
                  ├─ location ^~ /.within.website/  ──> Anubis（チャレンジページ・JS・pass-challenge）
                  │
                  └─ その他の location（/oai, /api/files, /static ...）── Anubis を経由しない
```

### リクエストの流れ（ブラウザ初回アクセス）

1. ブラウザが `/records/1` にアクセス
2. nginx が内部サブリクエストで Anubis の `api/check` を呼ぶ（元 URI は `X-Original-URI` で渡す）
3. Cookie がないため Anubis は 401 を返す
4. nginx は `error_page 401 = @redirectToAnubis` により
   `307 /.within.website/?redir=https://meral.edu.mm/records/1` を返す
5. ブラウザがチャレンジページで PoW を解き、`/.within.website/x/cmd/anubis/api/pass-challenge` に送信
6. Anubis が検証し、Cookie（`anubis-auth-*`、既定 7 日間有効）を発行して元 URL へ 302
7. 以降のリクエストは Cookie により `api/check` が 200 を返し、そのまま uWSGI へ

## 変更ファイル（meral_weko）

| ファイル | 内容 |
|---|---|
| `docker-compose.yml` | `anubis` サービス追加、`nginx` の `links` に `anubis` を追加 |
| `nginx/weko.conf` | `upstream anubis_server`、`/.within.website/` 関連 location、保護 location への `auth_request` 追加 |
| `anubis/botPolicy.yaml` | Anubis のボットポリシー（新規） |

### docker-compose.yml（anubis サービス）

```yaml
  anubis:
    image: ghcr.io/techarohq/anubis:v1.29.0
    restart: "always"
    environment:
      BIND: ":8923"
      METRICS_BIND: ":9090"
      TARGET: " "                 # 半角スペース 1 個 = サブリクエスト認証モード
      POLICY_FNAME: "/data/cfg/botPolicy.yaml"
      COOKIE_DOMAIN: "meral.edu.mm"
      REDIRECT_DOMAINS: "meral.edu.mm"
      ED25519_PRIVATE_KEY_HEX: "${ANUBIS_ED25519_PRIVATE_KEY_HEX:-}"
      SLOG_LEVEL: "INFO"
    volumes:
      - ./anubis/botPolicy.yaml:/data/cfg/botPolicy.yaml:ro
    deploy:
      resources:
        limits:
          memory: 128m
```

主な環境変数:

| 変数 | 値 | 説明 |
|---|---|---|
| `TARGET` | `" "` | 半角スペースでサブリクエスト認証モードになる（転送先なし） |
| `BIND` | `:8923` | 待受ポート（nginx からのみ到達、ホストには公開しない） |
| `POLICY_FNAME` | `/data/cfg/botPolicy.yaml` | ボットポリシー |
| `COOKIE_DOMAIN` | `meral.edu.mm` | 通過 Cookie のドメイン |
| `REDIRECT_DOMAINS` | `meral.edu.mm` | チャレンジ通過後のリダイレクト先として許可するドメイン（オープンリダイレクト防止） |
| `ED25519_PRIVATE_KEY_HEX` | `.env` で設定 | Cookie(JWT) 署名鍵。未設定だと起動ごとに生成され、**再起動で全利用者が再チャレンジ**になる |

### nginx/weko.conf

443 の server ブロックに以下を追加。

```nginx
upstream anubis_server {
    server anubis:8923;
}

# サブリクエスト先（外部から直接は叩けない）
location = /.within.website/x/cmd/anubis/api/check {
    internal;
    proxy_pass http://anubis_server;
    proxy_pass_request_body off;
    proxy_set_header Content-Length "";
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Host $host;
    proxy_set_header X-Original-URI $request_uri;   # path_regex 判定用の元 URI
}

# チャレンジページ・静的アセット・pass-challenge
location ^~ /.within.website/ {
    proxy_pass http://anubis_server;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Host $host;
}

location @redirectToAnubis {
    return 307 /.within.website/?redir=$scheme://$host$request_uri;
}
```

保護対象 location に追加する 2 行:

```nginx
auth_request /.within.website/x/cmd/anubis/api/check;
error_page 401 = @redirectToAnubis;
```

## 適用範囲

### Anubis を適用する location

| location | 理由 |
|---|---|
| `~ ^/records/[0-9]+/file_details/` | 負荷集中の主因。既存のグローバルレート制限と併用 |
| `/`（キャッチオール） | トップ、検索、レコード詳細、インデックス一覧などの HTML ページ |

### nginx レベルで除外（別 location のため Anubis を経由しない）

| location | 理由 |
|---|---|
| `/oai` | OAI-PMH ハーベスタ（IRDB 等）は JavaScript を実行できない |
| `/api/records`, `/api/files`, `/api/deposits/` | API クライアント・直接ダウンロード |
| `/Shibboleth.sso`, `/shibauthorizer`, `/secure`, `/weko/shib` | 学認ログインフロー |
| `/static`, `/data` | 静的ファイル（チャレンジページ通過前にも CSS/JS が必要） |
| `/record/<id>/file_preview/` | ファイルプレビュー |
| `/.well-known/acme-challenge/` | Let's Encrypt 証明書更新 |
| `/ping`, `/handle` | ヘルスチェック、Handle |

### ポリシーで除外（`location /` 配下だが Anubis が ALLOW を返す）

`anubis/botPolicy.yaml` の先頭ルール `weko-machine-endpoints`:

```yaml
- name: weko-machine-endpoints
  path_regex: ^/(api/|sword/|oauth/|rss/|resync/|weko/sitemaps/|sitemap|record/[0-9]+/files/)
  action: ALLOW
```

| パス | 用途 |
|---|---|
| `/api/` | 上記以外の REST API（画面の XHR も含む） |
| `/sword/` | SWORD 登録 |
| `/oauth/` | OAuth トークン発行 |
| `/rss/` | RSS フィード |
| `/resync/` | ResourceSync |
| `/weko/sitemaps/`, `/sitemap*` | サイトマップ |
| `/record/<id>/files/` | ファイルの直接ダウンロード（論文・DOI からのリンク、wget 等） |

加えて、上流のデフォルトルール `keep-internet-working` により
`/robots.txt`、`/favicon.*`、`/.well-known/`、`/sitemap.xml` も ALLOW される。

> 注: サブリクエスト認証モードでは、`path_regex` は nginx が送る `X-Original-URI` ヘッダ
> （元リクエストのパス）に対して評価される。

## ボットポリシー（anubis/botPolicy.yaml）

上流のデフォルトポリシー（`data/meta/default-config.yaml`）をベースに、
GeoIP/ASN 系ルール（GeoIP DB 未設定のため無効）を除いたもの。

ルールは上から評価され、最初に ALLOW / DENY / CHALLENGE に一致したもので確定する。
WEIGH ルールは重みを加算し、最後に閾値（thresholds）で判定する。

| 順 | ルール | 動作 |
|---|---|---|
| 1 | `weko-machine-endpoints` | 機械向けエンドポイントを ALLOW |
| 2 | `_deny-pathological`, `aggressive-brazilian-scrapers`, `domain-fronting` | 明らかな悪性ボット・UA なし等を DENY |
| 3 | `ai-block-aggressive` | AI 学習／検索クローラー（GPTBot 等）を DENY |
| 4 | `_allow-good` | Googlebot（Google Scholar 含む）、Bingbot、Applebot、DuckDuckBot、Internet Archive、Common Crawl 等を **IP 検証付きで** ALLOW |
| 5 | `x-firefox-ai`, `xai` | Firefox AI プレビュー、xAI クローラー |
| 6 | `keep-internet-working` | robots.txt 等を ALLOW |
| 7 | `generic-browser` | UA に `Mozilla` / `Opera` を含むものに重み +10 |

閾値は Anubis 組み込みのデフォルト:

| 重み | 動作 |
|---|---|
| `< 0` | ALLOW |
| `0 〜 9` | CHALLENGE（metarefresh、難易度 1） |
| `10 〜 19` | CHALLENGE（PoW、難易度 2） |
| `>= 20` | CHALLENGE（PoW、難易度 4） |

`status_codes` は auth_request 用に以下へ変更している（nginx は 2xx を「許可」とみなすため、
DENY が既定の 200 のままだと拒否が素通りになる）。

```yaml
status_codes:
  CHALLENGE: 200
  DENY: 403
```

### 既定の許可動作（重要）

Anubis は **どのルールにも一致しないリクエストは許可する**（implicit allow）。
したがって `curl/8.0` のようにブラウザを名乗らない UA は、上記 DENY ルールに該当しない限り
チャレンジされずに通過する。Anubis の対象は「ブラウザを装うスクレイパー」であり、
正直に UA を名乗る非ブラウザクライアントは既存のレート制限や robots.txt で扱う、という設計。

全面的に拒否寄りにしたい場合は、ポリシー末尾に catch-all の CHALLENGE / DENY ルールを追加する
（その場合、ハーベスタ等の除外漏れに注意）。

## 検証結果（2026-12-11）

素の nginx 1.20（Shibboleth 等の独自モジュール行を除外）＋ Anubis v1.29.0 の
一時コンテナで `weko.conf` を読み込み、以下を確認した（バックエンドはダミー）。

| リクエスト | UA | 結果 |
|---|---|---|
| `/search?q=test` | ブラウザ | 307 → チャレンジページ |
| `/records/1` | ブラウザ | 307 → チャレンジページ |
| `/records/1/file_details/a.pdf` | ブラウザ | 307 → チャレンジページ |
| PoW を解いて pass-challenge | ブラウザ | 302 → 元 URL、Cookie 発行 |
| Cookie 付き `/records/1`, `/search` | ブラウザ | 200（バックエンド到達） |
| `/api/items/foo`, `/sword/...`, `/record/1/files/a.pdf`, `/weko/sitemaps/...`, `/robots.txt` | curl | 200（ポリシー ALLOW） |
| `/oai?verb=Identify`, `/api/files/x` | curl | 200（nginx で対象外） |
| `/records/1` | curl | 200（implicit allow） |
| `/records/1` | GPTBot | 403 |
| `/records/1` | UA なし | 403 |
| `/records/1` | Googlebot を偽装（Google 以外の IP） | 307 → チャレンジ |
| `/.within.website/x/cmd/anubis/api/check` を直接 | ブラウザ | 404（internal） |

`nginx -t` は成功（既存の `ssl on` 非推奨警告のみ）。

## 導入手順

1. 署名鍵を生成し、`docker-compose.yml` と同じディレクトリの `.env` に設定する。

   ```bash
   echo "ANUBIS_ED25519_PRIVATE_KEY_HEX=$(openssl rand -hex 32)" >> .env
   chmod 600 .env
   ```

2. ポリシーファイルのパーミッションを確認する（コンテナは非 root で動くため読み取り可能であること）。

   ```bash
   chmod 644 anubis/botPolicy.yaml
   ```

3. Anubis を起動し、ログでポリシー読込を確認する。

   ```bash
   docker compose up -d anubis
   docker compose logs anubis | grep -E "loading policy file|listening"
   ```

4. nginx を再ビルド・再起動する（`weko.conf` は Dockerfile で COPY されているため）。

   ```bash
   docker compose up -d --build nginx
   docker compose exec nginx nginx -t
   ```

5. 動作確認。

   ```bash
   # ブラウザ UA → 307 でチャレンジへ
   curl -sk -o /dev/null -w '%{http_code} %{redirect_url}\n' -A 'Mozilla/5.0' https://meral.edu.mm/records/1
   # OAI-PMH → 200
   curl -sk -o /dev/null -w '%{http_code}\n' 'https://meral.edu.mm/oai?verb=Identify'
   ```

   ブラウザでトップページを開き、チャレンジページ（"Making sure you're not a bot!"）が
   数秒表示された後に通常画面へ遷移すること、ログイン（学認含む）・検索・ファイル
   ダウンロードが行えることを確認する。

## 切り戻し

保護 location の 2 行（`auth_request` / `error_page 401`）をコメントアウトして nginx を reload する。
Anubis コンテナを止める必要はない。

```bash
docker compose exec nginx nginx -s reload
```

## 運用上の注意・リスク

- **Anubis 停止時はサイト全体が 500 になる。** auth_request の問い合わせ先が応答しないと
  nginx は 500 を返す。`restart: always` を設定しているが、長時間停止する場合は上記の切り戻しを行う。
- **JavaScript を無効にした利用者・一部支援技術**はチャレンジを通過できない。
  問い合わせがあれば `WEBMASTER_EMAIL` の設定や除外パスの追加で対応する。
- **Cookie は IP に紐づく**（`JWT_RESTRICTION_HEADER` 既定 `X-Real-IP`）。
  モバイル回線などで IP が変わると再チャレンジになる。
- **署名鍵**（`ANUBIS_ED25519_PRIVATE_KEY_HEX`）を変更すると全 Cookie が無効になる。
- **検索エンジン**: Googlebot 等は IP 検証付きで許可される。Google Scholar のインデックス状況は
  導入後に Search Console 等で確認する。IP 検証のない学術系クローラーで許可が必要なものが
  あれば、`botPolicy.yaml` に `user_agent_regex` + `remote_addresses` の ALLOW ルールを追加する。
- **DOI 登録機関・リンクチェッカー**（JaLC、DataCite、CrossRef 等）がランディングページ
  （`/records/<id>`）をブラウザ UA で確認する場合はチャレンジされる。問題があれば個別に許可する。
- **新しい機械向けエンドポイント**を `location /` 配下に追加した場合は、
  `weko-machine-endpoints` の `path_regex` に追加すること。
- **バージョン更新**: イメージタグを固定（`v1.29.0`）しているので、更新時は
  [リリースノート](https://github.com/TecharoHQ/anubis/releases) を確認のうえタグを変更する。
  ポリシーの `(data)/...` import は Anubis イメージ同梱のルールを参照するため、
  更新によりルール内容が変わりうる。
- **ログ**: 判定結果は `docker compose logs anubis` で確認できる。詳細を見る場合は
  `SLOG_LEVEL=DEBUG` にする。Prometheus メトリクスは `:9090`（コンテナ内部のみ）。

## 参考

- Anubis: https://github.com/TecharoHQ/anubis
- Subrequest Authentication（ソース内 `docs/docs/admin/configuration/subrequest-auth.mdx`）
- 環境変数一覧（同 `docs/docs/admin/installation.mdx`）
- 既定の許可動作（同 `docs/docs/admin/default-allow-behavior.mdx`）
