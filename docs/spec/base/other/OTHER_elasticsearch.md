# elasticsearch

【v2.2.0以降】検索エンジンは OpenSearch 2.19.6（`opensearch/Dockerfile`）。docker compose のサービス名は `opensearch`。接続は https で、利用者とパスワード（`INVENIO_OPENSEARCH_USER`・`INVENIO_OPENSEARCH_PASS`）による Basic 認証が要る。自己署名の証明書のため、curl では `-k` を付ける。以下の例では、パスワードは opensearch コンテナの環境変数から渡す（コマンドにパスワードを直接書かない）。

indices

```
$ docker-compose exec opensearch bash -c 'curl -sku ${INVENIO_OPENSEARCH_USER}:${INVENIO_OPENSEARCH_PASS} "https://localhost:9200/_cat/indices?h=i"' | sort
~snip~
tenant1-authors-author-v1.0.0
tenant1-events-stats-index-000001
tenant1-stats-bookmarks
tenant1-stats-index-000001
tenant1-weko-item-v1.0.0
```

- 【v2.2.0以降】統計のインデックスは、イベントごと（events-stats-file-download など 7 種類）に分けず、次の 2 本にまとめた。イベントの種類は各ドキュメントの `event_type`（`celery-task`・`file-download`・`file-preview`・`item-create`・`record-view`・`search`・`top-view`）で見分ける（`invenio_stats/aggregations.py`）。
  - `{prefix}-events-stats-index`（イベント。書き込み用のエイリアス。実体は `{prefix}-events-stats-index-000001` から）
  - `{prefix}-stats-index`（集計結果。同上 `{prefix}-stats-index-000001` から）
  - 2 本とも ISM のポリシー `weko_stats_policy`（50GB でロールオーバー）で管理する（`scripts/populate-instance.sh`）。
- 【v2.2.0以降】`deposits-deposit`・`marc21-*` のインデックスは作られない（OpenSearch 用のマッピング（os-v2）が無い）。

template

```
$ docker-compose exec opensearch bash -c 'curl -sku ${INVENIO_OPENSEARCH_USER}:${INVENIO_OPENSEARCH_PASS} "https://localhost:9200/_cat/templates?h=n,t"' | grep tenant1 | sort
```

- 統計のテンプレートは、イベント用（対象 `{prefix}-events-stats-index-*`）と集計用（対象 `{prefix}-stats-index-*`）の 2 つ。

- マッピング
  - item（`modules/weko-schema-ui/weko_schema_ui/mappings/os-v2/weko/item-v1.0.0.json`）
  - author（`modules/weko-authors/weko_authors/mappings/os-v2/authors/author-v1.0.0.json`）
  - events（統計のイベント。全イベント共通）（`modules/invenio-stats/invenio_stats/contrib/events/os-v2/events-v1.json`）
  - aggregation（統計の集計結果。全イベント共通）（`modules/invenio-stats/invenio_stats/contrib/aggregations/os-v2/aggregation-v1.json`）

Invenio index コマンドによる再インデクシング

- reindexの処理概要

```
Usage: invenio index reindex [OPTIONS]

Reindex all records.

:param pid_type: Pid type.

Options:
  --yes-i-know
  -t, --pid-type TEXT  [required]
  --include-delete
  --skip-exists
  --size INTEGER
  --help
```

```
invenio index reindex -t recid --yes-i-know
```

- `select * from pidstore_pid where object_type='rec' and status='R' and pid_type='recid';`
  - の、条件にあたるアイテム分のbulk indexing タスクがqueue に登録されます。
  - 親情報はpid_type='parent' のためこの対象になりません。
- `invenio index run --skip-errors`
  - queueに登録されたタスクが実行されます。
  - 既にアイテムのデータがあれば上書き、無ければ新規登録。
  - エラーが発生しても他のタスクは処理を続けます。エラーだったものは上書き/新規登録されません。

- 使い方

1) インデックス削除

```
$ docker-compose exec web invenio index destroy --yes-i-know
```

2) インデックス初期化

```
$ docker-compose exec web invenio index init
```

3) インデックスキュー初期化

```
$ docker-compose exec web invenio index queue init
```

4) パイプライン設定　v1.0.4より不要となりました。

```
$ curl -ku ${INVENIO_OPENSEARCH_USER}:${INVENIO_OPENSEARCH_PASS} -XPUT 'https://localhost:9200/_ingest/pipeline/item-file-pipeline' -H 'Content-Type: application/json' -d '{
  "description" : "Index contents of each file.",
  "processors" : [
    {
      "foreach": {
        "field": "content",
        "processor": {
          "attachment": {
            "indexed_chars" : -1,
            "target_field": "_ingest._value.attachment",
            "field": "_ingest._value.file",
            "properties": [
              "content"
            ]
          }
        }
      }
    }
  ]
}'
```

5) 再インデクシング

```
$ docker-compose exec web invenio index reindex -t recid --yes-i-know
```

6) インデックス登録

```
$ docker-compose exec web invenio index run --skip-errors
```

| オプション | 引数 | 説明 |
| ---- | ---- | ---- |
| --yes-i-know | | |
| -t, --pid-type | TEXT [required] | |
| --include-delete | | 削除済みアイテムをreindexする |
| --skip-exists | | |
| --size | INTEGER | |
| --help | | |

reindex時、ボディサイズがINDEXER_MAX_BODY_SIZEを超える場合は、BASE64 fileを削除(v1.0.7では意味のない処理)。

```
INDEXER_MAX_BODY_SIZE = 62914560
```

## OpenSearch の運用（v2.2.0）

### 接続の設定

WEKO（web・worker）から OpenSearch への接続は、`scripts/instance.cfg` の次の設定で決まる。値は環境変数から入れる（`docker-compose2.yml` の web・worker の `environment`）。

| 設定 | instance.cfg の値 | 内容 |
| --- | --- | --- |
| `SEARCH_HOSTS` | 環境変数 `INVENIO_OPENSEARCH_HOST` | 接続先のホスト（docker compose では `opensearch`） |
| `SEARCH_INDEX_PREFIX` | 環境変数 `SEARCH_INDEX_PREFIX` に `-` を付けたもの | インデックスの接頭辞（例：環境変数が `tenant1` なら `tenant1-`） |
| `SEARCH_CLIENT_CONFIG` | `http_auth`（環境変数 `INVENIO_OPENSEARCH_USER`・`INVENIO_OPENSEARCH_PASS`）、`use_ssl: True`、`verify_certs: False`、`timeout: 60`、`max_retries: 5` | https で接続し、Basic 認証を使う。証明書は検証しない |

- `instance.cfg` には `SEARCH_OPENSEARCH_HOSTS`（環境変数 `INVENIO_ELASTICSEARCH_HOST`）も書かれているが、接続先を変えるときは `SEARCH_HOSTS` と環境変数 `INVENIO_OPENSEARCH_HOST` を合わせて変える。
- OpenSearch のコンテナには、管理者（`admin`）の初めのパスワードを環境変数 `OPENSEARCH_INITIAL_ADMIN_PASSWORD` で渡す。compose ファイルの値は例なので、運用する環境では必ず変える。
- OpenSearch を見るための画面として、opensearch-dashboards（ポート 5601。任意）を compose に含めている。WEKO の動作には要らない。

### WEKO が使う利用者の作成

WEKO は `admin` ではなく、専用の利用者（環境変数 `INVENIO_OPENSEARCH_USER`。既定の名前は `invenio`）で接続する。新しく構築するときは `scripts/populate-instance.sh` が、OpenSearch のセキュリティの API で作る（`backend_roles` は `admin`）。

```
curl -ku admin:<admin のパスワード> -XPUT "https://opensearch:9200/_plugins/_security/api/user/invenio" \
  -H 'Content-Type:application/json' -d '{"password": "<invenio のパスワード>", "backend_roles": ["admin"]}'
```

パスワードは `INVENIO_OPENSEARCH_PASS` と同じにする。

### 統計のインデックスの ISM ポリシー

統計の 2 本のインデックス（`{prefix}-events-stats-index`・`{prefix}-stats-index`）は、ISM のポリシー `weko_stats_policy` でロールオーバーする。

- 状態は `hot` の 1 つだけで、大きさが 50GB を超えたらロールオーバーする（`rollover.min_size: 50gb`）。
- `ism_template` の対象は `*-events-stats-index-*` と `*-stats-index-*`。ポリシーは同じクラスタのすべての接頭辞（テナント）に効く。
- `ism_template` はポリシーより後に作ったインデックスにだけ効くため、最初のインデックス（`{prefix}-stats-index-000001`・`{prefix}-events-stats-index-000001`。書き込み用のエイリアスを付けて作る）には、ポリシーを明示して付ける（`_plugins/_ism/add`）。
- 新しく構築するときは `scripts/populate-instance.sh` が、ポリシー・最初のインデックス・ポリシーの付与を行う。v2.0.6 から更新するときは `update/v2.2.0/elasticsearch/update_template_and_policies.py` が、統計のテンプレート（`{prefix}-events-v1`・`{prefix}-aggregation-v1`）とポリシーの登録、書き込み用のインデックスへの付与を行う（運用手順の `docs/operation/v2.0.6_v2.2.0.md` を参照）。

## クエリ例

以下は opensearch コンテナの中（`docker-compose exec opensearch bash`）で実行する例。`PREFIX` はインデックスの接頭辞（`SEARCH_INDEX_PREFIX`）。

```
PREFIX=tenant1
AUTH="${INVENIO_OPENSEARCH_USER}:${INVENIO_OPENSEARCH_PASS}"
```

### root_file_idの値がない(null,"")ドキュメントを検索

```
# 集計結果（stats-index）のファイルダウンロード
curl -sku "${AUTH}" "https://localhost:9200/${PREFIX}-stats-index/_search?pretty" -d '{"query":{"bool":{"filter":[{"term":{"event_type":"file-download"}}],"should":[{"bool":{"must_not":{"exists":{"field":"root_file_id"}}}},{"term":{"root_file_id":""}}],"minimum_should_match":1}},"_source":["file_id","root_file_id","bucket_id","file_key"]}' -H 'Content-type: application/json'

# イベント（events-stats-index）のファイルダウンロード
curl -sku "${AUTH}" "https://localhost:9200/${PREFIX}-events-stats-index/_search?pretty" -d '{"query":{"bool":{"filter":[{"term":{"event_type":"file-download"}}],"should":[{"bool":{"must_not":{"exists":{"field":"root_file_id"}}}},{"term":{"root_file_id":""}}],"minimum_should_match":1}},"_source":["file_id","root_file_id","bucket_id","file_key"]}' -H 'Content-type: application/json'

# 件数だけ
curl -sku "${AUTH}" "https://localhost:9200/${PREFIX}-events-stats-index/_search?pretty" -d '{"query":{"bool":{"filter":[{"term":{"event_type":"file-download"}}],"must_not":{"exists":{"field":"root_file_id"}}}},"size":0}' -H 'Content-type: application/json'
```

### ドキュメントを ID で取得・更新・スナップショットから戻す

OpenSearch 2 にはドキュメントの型が無いので、URL に型名（stats-file-download など）を入れず `_doc` を使う。

```
curl -sku "${AUTH}" "https://localhost:9200/${PREFIX}-events-stats-index-000001/_doc/2021-10-01T10:00:00-6406d627e650ab25cd2bc0b46b07e866d5f09887?pretty"

curl -sku "${AUTH}" "https://localhost:9200/${PREFIX}-stats-index-000001/_doc/420494d5-6a5d-328d-b553-2dd7f3398952?pretty"

curl -sku "${AUTH}" -X POST "https://localhost:9200/${PREFIX}-events-stats-index-000001/_update/2024-05-02T15:40:30-9262f1675b96f8481cc7c924d4c88a4ebf816649" -d '{"doc":{"file_id":"","root_file_id":""}}' -H 'Content-type: application/json'

curl -sku "${AUTH}" -X POST "https://localhost:9200/_snapshot/<リポジトリ名>/<スナップショット名>/_restore?wait_for_completion=true" -H 'Content-Type: application/json' -d '{"indices": "'${PREFIX}'*","ignore_unavailable": true,"include_global_state": true}'

curl -sku "${AUTH}" -X DELETE "https://localhost:9200/${PREFIX}*"
```

## 実装補足（v2.0.2 実装との突き合わせ）

- 実装補足：検索バックエンドは Elasticsearch 6.8.23（【v2.2.0以降】OpenSearch 2.19.6 に変わった。本文の冒頭を参照）。インデックス接頭辞は `SEARCH_INDEX_PREFIX`（環境変数）。アイテム索引 `{prefix}-weko-item-v1.0.0`（`INDEXER_DEFAULT_INDEX`）、検索索引 `{prefix}-weko`（`SEARCH_UI_SEARCH_INDEX`）。`INDEXER_MAX_BODY_SIZE=62914560`。
- `invenio index reindex` には未記載の新オプション `--item-type-id <INTEGER>` と `-f, --file <TEXT>` が追加されている（`--size` 既定 6000）。

## 更新履歴

| 日付 | GitHubコミットID | 更新内容 |
| ---- | ---- | ---- |
| 2023/08/31 | 353ba1deb094af5056a58bb40f07596b8e95a562 | 初版作成 |
| 2024/07/1 | 7733de131da9ad59ab591b2df1c70ddefcfcad98 | v1.0.7対応 |
