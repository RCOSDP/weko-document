# その他

特定の画面・APIに紐づかない横断的な仕様（基盤・連携・ログ・スキーマ等）をまとめる。

| ドキュメント | 内容 |
| --- | --- |
| [CELERY](./CELERY_01.md) | Celery タスク / ビートスケジュール |
| [CONFIG](./CONFIG_01.md) | コンフィグ（`instance.cfg` と上書き） |
| [ID体系](./ID_01.md) | ID の体系・採番 |
| [モジュール](./MODULE_01.md) | モジュール／ライブラリ構成 |
| [DB](./DB_01.md) | DB（テーブル定義書へのポインタ、invenio-db + Alembic） |
| [ログ](./LOG.md) | ログ方針 |
| [セッション管理](./SESSION_01.md) | セッション（Redis） |
| [登録完了・承認通知（INBOX/LDN）](./INBOX_01.md) | COAR Notify / weko-notifications |
| [ワークフロー連携](./WORKFLOW_01.md) | GakuNinRDM 連携（depositactivity API） |
| [OAアシスト ステータス連携](./OA-ASSIST_STATUS_LINKING.md) | 外部システムへの公開ステータス連携 |
| [Signposting](./SIGNPOSTING_01.md) | FAIR Signposting（アイテム詳細の `Link` ヘッダによる関連リソース提示） |
| [researchmap連携（レコード追加）](./RESEARCHMAP_LINKAGE.md) | researchmap API への業績情報の一括登録（Celery バッチ） |
| 【v2.2.0以降】[JSONLDインポート文字列置換](./JSONLD_IMPORT_REPLACE.md) | JSON-LD インポート時の文字列置換ルール（`WEKO_SEARCH_UI_IMPORT_REPLACE_RULES`） |
| [解析基盤連携](./KAISEKI_01.md) | オンライン分析（Binder 誘導） |
| [Shibboleth対応](./SHIBBOLETH_01.md) | 学認／Shibboleth ログイン・ロール付与 |
| [mAPグループ連携](./GAKUNIN_MAP_GROUP_CACHE_01.md) | Groups Manager / weko-group-cache-db / WEKO3 の構成と Redis キャッシュ形式 |
| [ゲストトークンの発行・受付設定](./GUEST_TOKEN_01.md) | ゲストトークンの発行・受付の有効・無効（`WEKO_WORKFLOW_GUEST_TOKEN_ISSUE_ENABLED` / `WEKO_WORKFLOW_GUEST_TOKEN_ACCEPT_ENABLED`） |
| [elasticsearch](./OTHER_elasticsearch.md) | 検索基盤（【v2.2.0以降】OpenSearch 2.19.6。v2.0.6 までは Elasticsearch 6.8）・インデックス・OpenSearch の運用（接続・利用者・ISM ポリシー） |
| [利用統計ログ](./USAGE_LOG.md) | invenio-stats のイベント／集計 |
| [基本監査ログ](./USER_ACTIVITY_LOG.md) | weko-logging の操作ログ |
| [Render](./SCHEMA_1_1.md) / [Schema](./SCHEMA_1_2.md) / [Form](./SCHEMA_1_3.md) | アイテムタイプの render / schema / form 定義のサンプルダンプ |
