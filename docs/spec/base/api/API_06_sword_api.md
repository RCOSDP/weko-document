# SWORD API

## 目的・用途

クライアントからSWORD v3プロトコルに従いリポジトリ上のアイテム操作を実現する。  
アイテム登録には、TSV/CSV、XML、あるいはJSON-LD形式のメタデータを含むZIPファイルを用いる。

## 利用方法

APIの認証にはOAuth2を利用する。  
アクセストークンの発行は[API-1:OAuth2](./API_01_Oauth2.md#oauth2)を参照。

### Scope：
アイテムをアップロードし、直接登録するためには以下のスコープが必要となる。
- deposit:write
- deposit:actions
- item:create

既存のアイテムを更新するためには以下のスコープが必要となる。
- deposit:write
- deposit:actions
- item:update

アイテムを削除するためには以下のスコープが必要となる。
- deposit:write
- deposit:actions
- item:delete

アイテムをワークフローを経由して登録・更新・削除するためには、さらに以下のスコープが必要となる。
- user:activity

### エンドポイント：

| 項番 | HTTP request                   | 内容                                                                                     |
| :--: | ------------------------------ | ---------------------------------------------------------------------------------------- |
|  1   | GET /sword/service-document    | リポジトリのサービスドキュメントを取得する。                                             |
|  2   | POST /sword/service-document   | WEKO3の一括登録フォーマットを用いて、アイテムを登録する。                                |
|  3   | GET /sword/deposit/&lt;recid>    | recidを指定してリポジトリ上に存在するアイテムのステータスドキュメントを取得する。        |
|  4   | PUT /sword/deposit/&lt;recid>    | recidを指定してリポジトリ上に存在するアイテムに対して、メタデータやファイルを置換する。  |
|  5   | DELETE /sword/deposit/&lt;recid> | recidを指定してアイテムを削除する。                                                      |


### CURLでのリクエスト実行例：

各APIのリクエスト仕様の詳細は後述。

#### GET /sword/service-document
##### リクエスト

```shell
$ curl -X GET https://192.168.56.101/sword/service-document \
    -H "Authorization:Bearer Dp85qdLJefoKZ9AuUeIVCqL0Zj9lHxulU1ZSqWGZKI0xJUfxA4wKFnWgztEo"
```

  - -H オプション

    - リクエストにカスタムヘッダーを追加する
    - Authorization は "Bearer" + " (半角スペース)" + "アクセストークン"の形式で指定する

##### レスポンス

```json
{
  "@context": "https://swordapp.github.io/swordv3/swordv3.jsonld",
  "@id": "https://192.168.56.101/sword/service-document",
  "@type": "ServiceDocument",
  "accept": [
    "*/*"
  ],
  "acceptArchiveFormat": [
    "application/zip",
    "multipart/form-data"
  ],
  "acceptDeposits": true,
  "acceptMetadata": [
    "https://github.com/JPCOAR/schema/blob/master/2.0/jpcoar_scm.xsd",
    "https://w3id.org/ro/crate/1.1/"
  ],
  "acceptPackaging": [
    "http://purl.org/net/sword/3.0/package/SimpleZip",
    "http://purl.org/net/sword/3.0/package/SWORDBagIt"
  ],
  "authentication": [
    "OAuth"
  ],
  "byReferenceDeposit": false,
  "collectionPolicy": {},
  "dc:title": "WEKO3",
  "dcterms:abstract": "",
  "digest": [
    "SHA-256",
    "SHA",
    "MD5"
  ],
  "maxAssembledSize": 30000000000000,
  "maxByReferenceSize": 30000000000000000,
  "maxSegments": 1000,
  "maxUploadSize": 16777216000,
  "onBehalfOf": true,
  "root": "https://192.168.56.101/sword/service-document",
  "staging": "",
  "stagingMaxIdle": 3600,
  "treatment": {},
  "version": "http://purl.org/net/sword/3.0"
}
```

#### POST /sword/service-document
##### リクエスト

```shell
$ curl -X POST -s -k https://192.168.56.101/sword/service-document -F "file=@import.zip;type=application/zip" \
    -H "Authorization:Bearer Dp85qdLJefoKZ9AuUeIVCqL0Zj9lHxulU1ZSqWGZKI0xJUfxA4wKFnWgztEo" \
    -H "Content-Disposition:attachment; filename=import.zip" -H "Packaging:http://purl.org/net/sword/3.0/package/SimpleZip"
```

##### レスポンス（直接登録の場合）

ワークフローを経由して登録する設定の場合はレスポンスが異なる。
[ワークフロー有無によるレスポンスの違い](#ワークフロー有無によるレスポンスの違い) を参照。

```json
{
  "@context": "https://swordapp.github.io/swordv3/swordv3.jsonld",
  "@id": "https://192.168.56.101/sword/deposit/96568",
  "@type": "Status",
  "actions": {
    "appendFiles": false,
    "appendMetadata": false,
    "deleteFiles": false,
    "deleteMetadata": false,
    "deleteObject": true,
    "getFiles": false,
    "getMetadata": false,
    "replaceFiles": false,
    "replaceMetadata": false
  },
  "eTag": "5",
  "fileSet": {},
  "links": [
    {
      "@id": "https://weko3.ir.rcos.nii.ac.jp/records/96568",
      "contentType": "text/html",
      "rel": [
        "alternate"
      ]
    },
    {
      "@id": "http://hdl.handle.net/20.500.12465/0000096568",
      "contentType": "text/html",
      "rel": [
        "alternate"
      ]
    }
  ],
  "metadata": {},
  "service": "/sword/service-document",
  "state": [
    {
      "@id": "http://purl.org/net/sword/3.0/state/ingested",
      "description": ""
    }
  ]
}
```

  - -F オプション
      - POSTするファイルを指定する。自動的にContent-Typeは"multipart/form-data"となる
      - boundaryやContent-Lengthは自動で付加されるため自前で指定しなくてもよい
      - ファイル名の先頭には@を付加すること
      - ファイルのContent-Typeを"application/zip"とするため、ここでtypeを指定する（指定しないと application/octet-stream となってしまう）

  - -H オプション
      - Authorization は "Bearer" + " (半角スペース)" + "アクセストークン"の形式で指定する
      - Content-Disposition の filename は -Fオプションで指定したファイルのファイル名と一致させる
      - Packaging は "http://purl.org/net/sword/3.0/package/SimpleZip" を指定
      - 必須の Content-Length および Content-Type については前述の通り、-Fオプションにて自動付加されるため-Hオプションでの指定は不要


#### GET `/sword/deposit/<recid>`

```shell
curl -X GET https://192.168.56.101/sword/deposit/1 -H "Authorization:Bearer Dp85qdLJefoKZ9AuUeIVCqL0Zj9lHxulU1ZSqWGZKI0xJUfxA4wKFnWgztEo"
```

  - recid
      - アイテムIDを指定する

  - -H オプション
      - Authorization は "Bearer" + " (半角スペース)" + "アクセストークン"の形式で指定する

#### PUT `/sword/deposit/<recid>`

```shell
curl -X PUT https://192.168.56.101/sword/deposit/1   -F "file=@import.zip;type=application/zip" \
    -H "Authorization:Bearer Dp85qdLJefoKZ9AuUeIVCqL0Zj9lHxulU1ZSqWGZKI0xJUfxA4wKFnWgztEo" \
    -H "Content-Disposition:attachment; filename=import.zip" -H "Packaging:http://purl.org/net/sword/3.0/package/SimpleZip"
```

  - recid
      - アイテムIDを指定する
      - 【v2.0.0】更新ファイル内のアイテムIDは recid と一致している必要がある（一致しない場合は 400 `BadRequest`：`Item id does not match. ...`）。ファイル内のアイテムIDが既存アイテムとして存在しない（status=new）場合は 400
      - 【v2.2.0以降】ファイルにアイテムIDが無い場合は、`weko_search_ui.utils.handle_check_exist_record` がリクエストURLの recid（`request.view_args`）で補完し、URIが無い場合は `<host>/records/<アイテムID>` で補完する。補完後のIDが既存アイテムとして存在しない（status=new）場合は 400

  - -F オプション
      - POSTするファイルを指定する。自動的にContent-Typeは"multipart/form-data"となる
      - boundaryやContent-Lengthは自動で付加されるため自前で指定しなくてもよい
      - ファイル名の先頭には@を付加すること
      - ファイルのContent-Typeを"application/zip"とするため、ここでtypeを指定する（指定しないと application/octet-stream となってしまう）

  - -H オプション
      - Authorization は "Bearer" + " (半角スペース)" + "アクセストークン"の形式で指定する

#### DELETE `/sword/deposit/<recid>`

```shell
curl -X DELETE https://192.168.56.101/sword/deposit/1 -H "Authorization:Bearer Dp85qdLJefoKZ9AuUeIVCqL0Zj9lHxulU1ZSqWGZKI0xJUfxA4wKFnWgztEo"
```

  - recid
      - アイテムIDを指定する

  - -H オプション
      - Authorization は "Bearer" + " (半角スペース)" + "アクセストークン"の形式で指定する


## 利用可能なロール

|  ロール  | システム管理者 | リポジトリ管理者 | コミュニティ管理者 | 登録ユーザー | 一般ユーザー | ゲスト(未ログイン) |
| -------- | -------------- | ---------------- | ------------------ | ------------ | ------------ | ------------------ |
| 利用可否 |       〇       |        〇        |         〇         |      △      |      △      |        ×          |

※ 〇：利用可能、△：一部機能のみ利用可能、×：利用不可

- アイテムを操作可能なAPIは、システム管理者、リポジトリ管理者、コミュニティ管理者、および Contributor ロールを持つ登録ユーザーが利用可能（[設定値:22](#conf22) `WEKO_SWORDSERVER_DEPOSIT_ROLE_ENABLE`）。
- 【v2.0.6】v2.0.6 では、登録可能ロールの設定はリクエストごとに `current_app.config` から参照される（`decorators.check_deposit_role`）。このため instance.cfg 等で `WEKO_SWORDSERVER_DEPOSIT_ROLE_ENABLE` を上書きした場合、その値が POST/PUT/DELETE のロール判定に反映される（v2.0.x まではモジュール読み込み時の既定値で固定されており、上書きが効かなかった）。ロールを持たない場合は 403（`Forbidden` の[エラードキュメント](#エラードキュメント)）となる。

## 機能内容

- 各APIへのリクエストに応じて処理を実行しレスポンスを返す
    - OAuthアクセストークンによるユーザー認証を必須とする

- アイテム登録機能で登録に使用するZIPファイルは、メタデータのファイルがTSV/CSV形式、XML形式、あるいはJSON-LD形式である必要がある。
    - TSV/CSV形式のメタデータを含むZIPファイルの詳細は [ADMIN_2_4：インポート](../admin/ADMIN_2_4.md#インポートファイルtsvファイルについて) を参照
    - XML形式のメタデータを含むZIPファイルは、JPCOARスキーマに準拠したXMLファイルを含むZIPファイルである必要がある。
    - JSON-LD形式のメタデータを含むZIPファイルは、[RO-Crate+BagIt](../admin/ADMIN_2_5.md#ro-cratebagitファイルの構成)
      またはSWORDBagItに準拠したZIPファイルである必要がある。

- メタデータ形式がXMLおよびJSON-LDの場合は、マッピング機能をもちいてWEKO3のアイテムタイプへ変換されメタデータの登録および更新に使用される。

- メタデータ形式がJSON-LDの場合、メタデータ内の特定のフラグが有効の場合、展開せずZIPファイルそのものをアイテムのファイルとして保存する。  
  フラグについては [ADMIN_2_5：RO-Crate インポート](../admin/ADMIN_2_5.md#カスタム語彙) を参照。

- SWORD APIの管理者による設定は、[ADMIN_1_5：JSON-LD マッピング](../admin/ADMIN_1_5.md#json-ld-マッピング) 、
  [ADMIN_16_1：SWORD API](../admin/ADMIN_16_1.md) を参照。

## API仕様

### サービスドキュメント取得機能：GET /sword/service-document
リポジトリのサービスドキュメントを取得する。

#### エンドポイント
GET /sword/service-document

#### リクエストヘッダー

| ヘッダー      | 必須 | 説明                                                                                                                  | 例                                      |
| ------------- | ---- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| Authorization |  ○  | 操作するWEKOユーザーのOAuth認証情報。アクセストークンを用いる。<br/>"Bearer" + " (半角スペース)" + "トークン"の形式。 | "Bearer fVzaeTNY5PCHsNS3rZOARrYR7kPBl4" |
| On-Behalf-Of  |  -   | 代理投稿ユーザーのメールアドレス、パーソナルアクセストークンまたはePPNが入る。                                        |                                         |

#### レスポンスコード

| コード | ドキュメント         | 説明                                                                                                                  |
| ------ | -------------------- | --------------------------------------------------------------------------------------------------------------------- |
| 200    | サービスドキュメント | サーバーのサービスドキュメントを返す。                                                                                |
| 400    | エラードキュメント   | リクエスト内容に何らかの不備がある場合。                                                                              |
| 401    | エラードキュメント   | リクエストでAuthorization ヘッダーが提供されない場合。                                                                |
| 403    | エラードキュメント   | 認証に失敗した場合。                                                                                                  |
| 412    | エラードキュメント   | サーバー側がOn-Behalf-Of をサポートしていないにもかかわらず、<br/>リクエストでOn-Behalf-Of ヘッダーが提供された場合。 |
| 500    | エラードキュメント   | サーバー内部エラーが発生した場合。                                                                                    |


#### レスポンス
成功時 : [サービスドキュメント](#サービスドキュメント)を返す。
失敗時 : [エラードキュメント](#エラードキュメント)を返す。


### アイテム登録機能：POST /sword/service-document
一括登録用のZIPファイルを用いてアイテムを新規登録する。

#### エンドポイント
POST /sword/service-document

#### リクエストヘッダー

| フィールド          | 必須   | 説明                                                                                                                                                                                                                                                                                   | 例                                                                                                         |
| ------------------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Authorization       | ○     | 操作するWEKOユーザーのOAuth認証情報。アクセストークンを用いる。<br/>"Bearer" + " (半角スペース)" + "トークン"の形式。                                                                                                                                                                  | "Bearer fVzaeTNY5PCHsNS3rZOARrYR7kPBl4"                                                                    |
| On-Behalf-Of        | -      | 代理投稿ユーザーのメールアドレス、パーソナルアクセストークンまたはePPNが入る。                                                                                                                                                                                                         | パーソナルアクセストークン: <br>　　"e0Pke8qpzEkkGjPE1RoSqNw7qu3tH4..."<br>ePPN: "sample@sampleuniv.ac.jp" |
| Content-Disposition | ○     | リクエストボディに付加したファイルのファイル名を指定する。                                                                                                                                                                                                                             | "attachment; filename=example.zip"                                                                         |
| Content-Length      | -      | リクエストの大きさを指定する。付与されていない場合、リクエストのファイルサイズを代わりに参照する。                                                                                                                                                                                     | 1024000                                                                                                    |
| Content-Type        | ○     | リクエストボディにファイルを付加するため "multipart/form-data" を指定する。                                                                                                                                                                                                            | multipart/form-data; boundary=xxxxxxxx                                                                     |
| Packaging           | ○     | パッケージフォーマットと指定する。<br/>SWORDでは以下の3つのパッケージフォーマットが定義されている。<br/>http://purl.org/net/sword/3.0/package/Binary<br/>http://purl.org/net/sword/3.0/package/SimpleZip<br/>http://purl.org/net/sword/3.0/package/SWORDBagIt<br/>※現在Binaryは未対応 | "http://purl.org/net/sword/3.0/package/SimpleZip"                                                          |
| Digest              | ※     | ボディに付加したファイルのハッシュ値を指定する。<br/>※ダイジェスト検証設定（[設定値:21](#conf21)）が有効の場合、必須。                                                                                                                                                                | "SHA-256=e0Pke8qpzEkkGjPE1RoSqNw7qu3tH4..."                                                                |


#### ボディ

| フィールド | 必須 | 説明                                                                                                               | 例                                                          |
| ---------- | ---- | ------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------- |
| file       | ○   | form-data 形式でボディにZIPファイルを付加する。<br/>ファイルのContent-Type には"application/zip"を指定すること。   | "file=@project/post_files/example.zip;type=application/zip" |

#### レスポンスコード

| コード | ドキュメント           | 説明                                                                                                                              |
| ------ | ---------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| 201    | ステータスドキュメント | 登録されたアイテムのステータスドキュメントを返す。                                                                                |
| 202    | ステータスドキュメント | 登録するアイテムのステータスドキュメントを返す。<br> 登録のリクエストを受け付け、アクティビティが承認待ちとなっていることを示す。 |
| 400    | エラードキュメント     | リクエスト内容に何らかの不備がある場合。                                                                                          |
| 401    | エラードキュメント     | リクエストでAuthorization ヘッダーが提供されない場合。                                                                            |
| 403    | エラードキュメント     | 認証に失敗した場合。<br/>認証したOAuthトークンに必要なスコープが与えられていない場合。                                            |
| 404    | エラードキュメント     | 登録されたアイテムが見つからない場合。                                                                                            |
| 412    | エラードキュメント     | サーバー側がOn-Behalf-Of をサポートしていないにもかかわらず、<br/>リクエストでOn-Behalf-Of ヘッダーーが提供された場合。           |
| 413    | エラードキュメント     | 送信されたファイルのサイズがサーバーに設定されたmaxUploadSizeを超えている場合。                                                   |
| 415    | エラードキュメント     | ヘッダーまたはボディに付加されたファイルのContent-Typeがサーバー側で<br/>サポートされていない場合。                               |
| 500    | エラードキュメント     | サーバー内部エラーが発生した場合。                                                                                                |


#### レスポンス
成功時 : [ステータスドキュメント](#ステータスドキュメント)を返す。
失敗時 : [エラードキュメント](#エラードキュメント)を返す。


### アイテム状態取得機能：GET `/sword/deposit/<recid>`

#### エンドポイント
GET /sword/deposit/&lt;recid&gt;

#### リクエストヘッダー

| フィールド         | 必須 | 説明                                                                                                                  | 例                                      |
| ------------------ | ---- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| Authorization      | ○   | 操作するWEKOユーザーのOAuth認証情報。アクセストークンを用いる。<br/>"Bearer" + " (半角スペース)" + "トークン"の形式。 | "Bearer fVzaeTNY5PCHsNS3rZOARrYR7kPBl4" |
| On-Behalf-Of       | -    | 代理投稿ユーザーのメールアドレス、パーソナルアクセストークンまたはePPNが入る。                                        | "user@example.com"                      |


#### パスパラメータ

| キー        | 必須 | 説明                    | 例                   |
| ----------- | ---- | ----------------------- | -------------------- |
| recid       | ○   | レコードID              | 2000021              |


#### レスポンスコード

| コード | ドキュメント           | 説明                                                                                                                       |
| ------ | ---------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| 200    | ステータスドキュメント | 指定されたアイテムのステータスドキュメントを返す。                                                                         |
| 400    | エラードキュメント     | リクエスト内容に何らかの不備がある場合。                                                                                   |
| 401    | エラードキュメント     | リクエストでAuthorization ヘッダーが提供されない場合。                                                                     |
| 403    | エラードキュメント     | 認証に失敗した場合。                                                                                                       |
| 404    | エラードキュメント     | 指定したrecidに該当するアイテムが存在しない（削除されている）場合。                                                        |
| 412    | エラードキュメント     | サーバー側がOn-Behalf-Of をサポートしていないにもかかわらず、<br/>リクエストでOn-Behalf-Of ヘッダーが提供された場合。      |
| 500    | エラードキュメント     | サーバー内部エラーが発生した場合。                                                                                         |


#### レスポンス
成功時 : [ステータスドキュメント](#ステータスドキュメント)を返す。
失敗時 : [エラードキュメント](#エラードキュメント)を返す。


### アイテム更新機能：PUT `/sword/deposit/<recid>`

#### エンドポイント
PUT /sword/deposit/&lt;recid&gt;

#### リクエストヘッダー

| フィールド          | 必須   | 説明                                                                                                                                                                                                                                                                                   | 例                                                                                                         |
| ------------------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Authorization       | ○     | 操作するWEKOユーザーのOAuth認証情報。アクセストークンを用いる。<br/>"Bearer" + " (半角スペース)" + "トークン"の形式。                                                                                                                                                                  | "Bearer fVzaeTNY5PCHsNS3rZOARrYR7kPBl4"                                                                    |
| On-Behalf-Of        | -      | 代理投稿ユーザーのメールアドレス、パーソナルアクセストークンまたはePPNが入る。                                                                                                                                                                                                         | パーソナルアクセストークン: <br>　　"e0Pke8qpzEkkGjPE1RoSqNw7qu3tH4..."<br>ePPN: "sample@sampleuniv.ac.jp" |
| Content-Disposition | ○     | リクエストボディに付加したファイルのファイル名を指定する。                                                                                                                                                                                                                             | "attachment; filename=example.zip"                                                                         |
| Content-Length      | -      | リクエストの大きさを指定する。付与されていない場合、リクエストのファイルサイズを代わりに参照する。                                                                                                                                                                                     | 1024000                                                                                                    |
| Content-Type        | ○     | リクエストボディにファイルを付加するため "multipart/form-data" を指定する。                                                                                                                                                                                                            | multipart/form-data; boundary=xxxxxxxx                                                                     |
| Packaging           | ○     | パッケージフォーマットと指定する。<br/>SWORDでは以下の3つのパッケージフォーマットが定義されている。<br/>http://purl.org/net/sword/3.0/package/Binary<br/>http://purl.org/net/sword/3.0/package/SimpleZip<br/>http://purl.org/net/sword/3.0/package/SWORDBagIt<br/>※現在Binaryは未対応 | "http://purl.org/net/sword/3.0/package/SimpleZip"                                                          |
| Digest              | ※     | ボディに付加したファイルのハッシュ値を指定する。<br/>※ダイジェスト検証設定（[設定値:21](#conf21)）が有効の場合、必須。                                                                                                                                                                | "SHA-256=e0Pke8qpzEkkGjPE1RoSqNw7qu3tH4..."                                                                |

#### パスパラメータ

| キー        | 必須 | 説明                    | 例                   |
| ----------- | ---- | ----------------------- | -------------------- |
| recid       | ○   | レコードID              | 2000021              |

#### ボディ

| フィールド | 必須 | 説明                                                                                                               | 例                                                          |
| ---------- | ---- | ------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------- |
| file       | ○   | form-data 形式でボディにZIPファイルを付加する。<br/>ファイルのContent-Type には"application/zip"を指定すること。   | "file=@project/post_files/example.zip;type=application/zip" |

#### レスポンスコード

| コード | ドキュメント           | 説明                                                                                                                              |
| ------ | ---------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| 200    | ステータスドキュメント | 更新されたアイテムのステータスドキュメントを返す。                                                                                |
| 202    | ステータスドキュメント | 更新するアイテムのステータスドキュメントを返す。<br> 更新のリクエストを受け付け、アクティビティが承認待ちとなっていることを示す。 |
| 400    | エラードキュメント     | リクエスト内容に何らかの不備がある場合。                                                                                          |
| 401    | エラードキュメント     | リクエストでAuthorization ヘッダーが提供されない場合。                                                                            |
| 403    | エラードキュメント     | 認証に失敗した場合。<br/>認証したOAuthトークンに必要なスコープが与えられていない場合。                                            |
| 404    | エラードキュメント     | 登録されたアイテムが見つからない場合。                                                                                            |
| 412    | エラードキュメント     | サーバー側がOn-Behalf-Of をサポートしていないにもかかわらず、<br/>リクエストでOn-Behalf-Of ヘッダーーが提供された場合。           |
| 413    | エラードキュメント     | 送信されたファイルのサイズがサーバーに設定されたmaxUploadSizeを超えている場合。                                                   |
| 415    | エラードキュメント     | ヘッダーまたはボディに付加されたファイルのContent-Typeがサーバー側で<br/>サポートされていない場合。                               |
| 500    | エラードキュメント     | サーバー内部エラーが発生した場合。                                                                                                |


### アイテム削除機能：DELETE `/sword/deposit/<recid>`

#### エンドポイント
DELETE /sword/deposit/&lt;recid&gt;

#### リクエストヘッダー

| フィールド         | 必須 | 説明                                                                                                                  | 例                                      |
| ------------------ | ---- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| Authorization      | ○   | 操作するWEKOユーザーのOAuth認証情報。アクセストークンを用いる。<br/>"Bearer" + " (半角スペース)" + "トークン"の形式。 | "Bearer fVzaeTNY5PCHsNS3rZOARrYR7kPBl4" |
| On-Behalf-Of       | -    | 代理投稿ユーザーのメールアドレス、パーソナルアクセストークンまたはePPNが入る。                                        | "user@example.com"                      |


#### パスパラメータ

| キー        | 必須 | 説明                    | 例                   |
| ----------- | ---- | ----------------------- | -------------------- |
| recid       | ○   | レコードID              | 2000021              |


#### レスポンスコード

| コード | ドキュメント           | 説明                                                                                                                       |
| ------ | ---------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| 202    | -                      | アイテム削除のリクエストを受け付け、削除アクティビティが承認待ちとなっていることを示す。                                   |
| 204    | -                      | 空のレスポンスを返す。削除に成功したことを示す。                                                                           |
| 400    | エラードキュメント     | リクエスト内容に何らかの不備がある場合。                                                                                   |
| 401    | エラードキュメント     | リクエストでAuthorization ヘッダーが提供されない場合。                                                                     |
| 403    | エラードキュメント     | 認証に失敗した場合。                                                                                                       |
| 404    | エラードキュメント     | 指定したrecidに該当するアイテムが存在しない（削除されている）場合。                                                        |
| 412    | エラードキュメント     | サーバー側がOn-Behalf-Of をサポートしていないにもかかわらず、<br/>リクエストでOn-Behalf-Of ヘッダーが提供された場合。      |
| 500    | エラードキュメント     | サーバー内部エラーが発生した場合。                                                                                         |


#### レスポンス
成功時 : 空のレスポンスを返す。 アクティビティを使用している場合、アクティビティ詳細画面のURLを **Location** ヘッダーに含める。
失敗時 : [エラードキュメント](#エラードキュメント)を返す。


### ワークフロー有無によるレスポンスの違い

アイテムの登録・更新・削除を直接行うか、ワークフロー（アクティビティ）を経由して行うかは、
クライアント（アクセストークン）ごとのSWORD API設定（`sword_clients.registration_type_id`、1:直接登録／2:ワークフロー登録。
[ADMIN_16_1](../admin/ADMIN_16_1.md)、[ADMIN_16_2](../admin/ADMIN_16_2.md)）で決定される。
リクエストの内容によって切り替わるものではなく、同一のリクエストでも設定によって返却されるステータスドキュメントが異なる。

> 本節に記載するレスポンス例は、v2.1.0（`develop_v2.1.0`）の実装に対して実際にリクエストを実行し、
> 得られたレスポンスをそのまま採録したものである。ホスト名のみ `https://weko3.example.org` に統一している。

#### 差分一覧

| 観点                 | 直接登録（Direct）                                                                     | ワークフロー登録（Workflow）                                                                                                                                       |
| -------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 【v2.0.0】ドキュメント生成処理 | `_get_status_document`<br/>【v2.2.0以降】（複数アイテム時 `_get_status_multi_document(register_type="Direct")`） | `_get_status_workflow_document`<br/>【v2.2.0以降】（複数アイテム時 `_get_status_multi_document(register_type="Workflow")`）                                                       |
| 必要スコープ         | `deposit:write`、`deposit:actions`、`item:create`／`item:update`／`item:delete`        | 上記に加えて `user:activity` が必須。付与されていない場合は 403（`Forbidden`）を返す。                                                                             |
| POST のレスポンスコード | 201                                                                                   | 承認アクションで停止した場合：**202**<br/>承認不要のワークフローで最後（`end_action`）まで完了した場合：**201**                                                    |
| PUT のレスポンスコード  | 200                                                                                   | 承認アクションで停止した場合：**202**<br/>承認不要のワークフローで完了した場合：**200**                                                                            |
| DELETE のレスポンスコード | 204（ボディなし）                                                                    | 承認アクションで停止した場合：**202**<br/>承認不要で削除が完了した場合：**204**<br/>いずれもアクティビティ詳細画面のURLを **Location** ヘッダーに含む（ボディなし） |
| `@type`              | `Status`                                                                                | 単一アイテム時は **`ServiceDocument`**（実装上そのように出力される）<br/>複数アイテム時は `Status`                                                                  |
| `state[].@id`        | `http://purl.org/net/sword/3.0/state/ingested`                                          | `http://purl.org/net/sword/3.0/state/inWorkflow`                                                                                                                       |
| `eTag`               | 出力する（レコードのリビジョン番号）                                                    | **出力しない**（単一・複数いずれの場合も）                                                                                                                          |
| 【v2.0.0】`links`              | レコード詳細画面URL → DOI/CNRIハンドル（permalink）<br/>【v2.2.0以降】レコード詳細画面URL → 各ファイル → DOI/CNRIハンドル（permalink）                       | アクティビティ詳細画面URLのみ<br/>【v2.2.0以降】**先頭にアクティビティ詳細画面URL** → レコード詳細画面URL → 各ファイル<br/>DOI/CNRIハンドルのリンクは出力しない（単一アイテム時）                                   |
| 【v2.2.0以降】ファイルのリンク元   | レコードのメタデータ（`_get_file_info`）                                                | アクティビティの一時データ（`workflow_activity.temp_data`）。URLは `https://[INVENIO_WEB_HOST_NAME]/record/[recid]/files/[ファイル名]` 形式となる。一時データが無い場合はレコードのメタデータを参照する。 |
| アクティビティID     | －                                                                                      | 登録・更新のアクティビティは `A-YYYYMMDD-NNNNN`、削除のアクティビティは `D-YYYYMMDD-NNNNN` 形式となる。                                                             |

【v2.0.0】`links` に出力されるURLは項目ごとに生成元が異なる（実装上、下記の系統が混在する）。
リバースプロキシ配下などで各設定値が一致していない場合、1つのレスポンス内でホスト名が揃わないことがある。

- アクティビティ詳細画面URL・ステータスドキュメントの `@id`：`url_for(..., _external=True)`（`SERVER_NAME`）
- レコード詳細画面URL（`links[].@id`、【v2.2.0以降】`derivedFrom`）：`request.url_root`（リクエストのホスト）
- 【v2.2.0以降】ファイルURL：ワークフロー経由時は環境変数 `INVENIO_WEB_HOST_NAME`、直接登録時（およびレコード参照時）はレコードのメタデータに保存されたURL

【v2.2.0以降】また、階層を持つファイル（例 `data/sample.rst`）はインポート時にファイル名がURLエンコードされて
フラット化されるため、ファイルURLは `.../files/data%2Fsample.rst` のような形になる。

#### レスポンス例：POST /sword/service-document（直接登録・201）

[CURLでのリクエスト実行例](#post-swordservice-document)に記載のレスポンスと同じ。
`state` は `ingested` となり、`eTag` を出力する。

#### レスポンス例：POST /sword/service-document（ワークフロー登録・承認待ち・202）

承認アクションを含むワークフローで、ファイル2件を含む単一アイテムを登録した場合の実測値。

```http
HTTP/1.1 202 ACCEPTED
Content-Type: application/json
```

```json
{
  "@context": "https://swordapp.github.io/swordv3/swordv3.jsonld",
  "@id": "https://weko3.example.org/sword/deposit/1",
  "@type": "ServiceDocument",
  "actions": {
    "appendFiles": false,
    "appendMetadata": false,
    "deleteFiles": false,
    "deleteMetadata": false,
    "deleteObject": true,
    "getFiles": false,
    "getMetadata": false,
    "replaceFiles": false,
    "replaceMetadata": false
  },
  "fileSet": {},
  "links": [
    {
      "@id": "https://weko3.example.org/workflow/activity/detail/A-20260728-00001",
      "contentType": "text/html",
      "rel": [
        "alternate"
      ]
    },
    {
      "@id": "https://weko3.example.org/records/1",
      "contentType": "text/html",
      "rel": [
        "alternate"
      ]
    },
    {
      "@id": "https://weko3.example.org/record/1/files/data%2Fsample.rst",
      "contentType": "application/octet-stream",
      "derivedFrom": "https://weko3.example.org/records/1",
      "rel": [
        "http://purl.org/net/sword/3.0/terms/fileSetFile"
      ]
    },
    {
      "@id": "https://weko3.example.org/record/1/files/data%2Fdata.csv",
      "contentType": "text/csv",
      "derivedFrom": "https://weko3.example.org/records/1",
      "rel": [
        "http://purl.org/net/sword/3.0/terms/fileSetFile"
      ]
    }
  ],
  "metadata": {},
  "service": "/sword/service-document",
  "state": [
    {
      "@id": "http://purl.org/net/sword/3.0/state/inWorkflow",
      "description": ""
    }
  ]
}
```

- 先頭の `links` がアクティビティ詳細画面のURLであり、クライアントはこのURLから承認状況を確認する。
- `eTag` は出力されない。また `@type` は `Status` ではなく `ServiceDocument` となる。
- 【v2.2.0以降】ファイルのリンクはアクティビティの一時データ（`workflow_activity.temp_data`）から生成されるため、
  この時点ではファイルURLのホストが環境変数 `INVENIO_WEB_HOST_NAME` に基づく。
- 承認不要のワークフローで最後まで実行された場合も、レスポンスコードが 201 になるだけでボディの `state` は `inWorkflow` のままとなる（次の例を参照）。

#### レスポンス例：POST /sword/service-document（ワークフロー登録・アイテム分割）

【v2.2.0以降】[アイテム分割機能](#アイテム分割機能)により複数アイテムが登録された場合は `_get_status_multi_document` が使用され、
アクティビティ詳細画面URL、レコード詳細画面URL、ファイルの順に整列した `links` を返す。
アイテムリンクが設定されている場合、リンク先アイテムの情報を `log` に出力する。

以下は承認アクションを含まないワークフローで論文アイテム（recid=3）と論拠データアイテム（recid=4）を
登録した場合の実測値。承認を経ずに完了しているためレスポンスコードは 201 だが、`state` は `inWorkflow` のままである。

```http
HTTP/1.1 201 CREATED
Content-Type: application/json
```

```json
{
  "@context": "https://swordapp.github.io/swordv3/swordv3.jsonld",
  "@id": "https://weko3.example.org/sword/deposit/4",
  "@type": "Status",
  "actions": {
    "appendFiles": false,
    "appendMetadata": false,
    "deleteFiles": false,
    "deleteMetadata": false,
    "deleteObject": true,
    "getFiles": false,
    "getMetadata": false,
    "replaceFiles": false,
    "replaceMetadata": false
  },
  "fileSet": {},
  "links": [
    {
      "@id": "https://weko3.example.org/workflow/activity/detail/A-20260728-00001",
      "contentType": "text/html",
      "rel": [
        "alternate"
      ]
    },
    {
      "@id": "https://weko3.example.org/workflow/activity/detail/A-20260728-00002",
      "contentType": "text/html",
      "rel": [
        "alternate"
      ]
    },
    {
      "@id": "https://weko3.example.org/records/3",
      "contentType": "text/html",
      "log": "[{\"type\": \"isSupplementedBy\", \"url\": \"https://weko3.example.org/records/4\"}]",
      "rel": [
        "alternate"
      ]
    },
    {
      "@id": "https://weko3.example.org/records/4",
      "contentType": "text/html",
      "log": "[{\"type\": \"isSupplementTo\", \"url\": \"https://weko3.example.org/records/3\"}]",
      "rel": [
        "alternate"
      ]
    }
  ],
  "metadata": {},
  "service": "/sword/service-document",
  "state": [
    {
      "@id": "http://purl.org/net/sword/3.0/state/inWorkflow",
      "description": ""
    }
  ]
}
```

- 複数アイテム時は `@type` が `Status` となる（単一アイテム時の `ServiceDocument` と異なる）。
- `@id` は最後に処理したアイテムの recid を用いる。
- DOI・CNRIハンドルが付与されている場合は、permalink のリンクが `links` の末尾に追加される。

#### レスポンス例：POST /sword/service-document（直接登録・アイテム分割・201）

【v2.2.0以降】同じリクエストを直接登録の設定で実行した場合の実測値。
アクティビティのリンクが出力されず、`state` は `ingested`、`eTag`（最後に登録したアイテムのリビジョン番号）が出力される。

```http
HTTP/1.1 201 CREATED
Content-Type: application/json
```

```json
{
  "@context": "https://swordapp.github.io/swordv3/swordv3.jsonld",
  "@id": "https://weko3.example.org/sword/deposit/2",
  "@type": "Status",
  "actions": {
    "appendFiles": false,
    "appendMetadata": false,
    "deleteFiles": false,
    "deleteMetadata": false,
    "deleteObject": true,
    "getFiles": false,
    "getMetadata": false,
    "replaceFiles": false,
    "replaceMetadata": false
  },
  "eTag": "5",
  "fileSet": {},
  "links": [
    {
      "@id": "https://weko3.example.org/records/1",
      "contentType": "text/html",
      "log": "[{\"type\": \"isSupplementedBy\", \"url\": \"https://weko3.example.org/records/2\"}]",
      "rel": [
        "alternate"
      ]
    },
    {
      "@id": "https://weko3.example.org/records/2",
      "contentType": "text/html",
      "log": "[{\"type\": \"isSupplementTo\", \"url\": \"https://weko3.example.org/records/1\"}]",
      "rel": [
        "alternate"
      ]
    }
  ],
  "metadata": {},
  "service": "/sword/service-document",
  "state": [
    {
      "@id": "http://purl.org/net/sword/3.0/state/ingested",
      "description": ""
    }
  ]
}
```

#### レスポンス例：DELETE `/sword/deposit/<recid>`（ワークフロー削除・202）

削除の場合はボディを返さず、**Location** ヘッダーにアクティビティ詳細画面のURLを含める。
削除アクティビティのIDは `D-` で始まる。実測値は以下のとおり。

```http
HTTP/1.1 202 ACCEPTED
Location: https://weko3.example.org/workflow/activity/detail/D-20260728-00002
Content-Type: text/html; charset=utf-8
```

直接削除の場合は 204 となり、**Location** ヘッダーも付与されない。

#### ワークフロー承認後のレスポンス

**ワークフローが承認されても、SWORD APIが返すステータスドキュメントの `state` は変化しない。**

- POST / PUT / DELETE のレスポンスはリクエスト受付時に同期的に返却されるものであり、
  承認完了後にクライアントへ通知やレスポンスを再送する仕組み（コールバック）は無い。
- 承認後の状態を確認する手段は `GET /sword/deposit/<recid>` だが、この機能は登録方式によらず常に `_get_status_document` を使用しており、
  `state` は `http://purl.org/net/sword/3.0/state/ingested`、`@type` は `Status` を固定で出力する。  
  そのため、**アクティビティが承認待ちの状態であっても `ingested` を返し、承認後も同じ値を返す**。
  `state` の値から承認状況を判別することはできない。
- 承認の前後で変化しうるのは以下の項目のみである。
    - `eTag`：アイテムのリビジョン番号。ワークフローの進行によりレコードが更新されると値が増加する（実測では承認前 `3` → 承認後 `7`）。
    - `links`：DOI・CNRIハンドルが付与された後は permalink のリンクが追加される。
      また、レコードにファイル情報が反映されるとファイルのリンク（`rel:["http://purl.org/net/sword/3.0/terms/fileSetFile"]`）が増減する。
- 【v2.2.0以降】ファイルのリンクは承認前から出力される。アイテム登録アクションの時点でメタデータとファイル情報が
  レコード（デポジット）に保存されるため、承認待ちの状態でもレコードのメタデータからファイルのリンクが生成される。
- アクティビティ詳細画面のURLは POST / PUT のレスポンスにのみ含まれ、`GET /sword/deposit/<recid>` のレスポンスには含まれない。
- ただし、**削除をワークフロー経由で行った場合のみ**、承認によってアイテムが削除されるため、
  以降の `GET /sword/deposit/<recid>` は 404（`NotFound` の[エラードキュメント](#エラードキュメント)）となる。
  これが承認によってレスポンスが明確に変化する唯一のケースである。
- 以上より、承認状況の確認にはレスポンスの `links` に含まれるアクティビティ詳細画面のURL、あるいは
  [API_16：アクティビティ一覧](./API_16_activity_list.md)、[API_17：承認](./API_17_approval_activity.md) を使用する必要がある。

##### 承認前後の GET `/sword/deposit/<recid>` の比較

承認待ちの状態（アイテム登録用アクティビティが承認アクションで停止中）でも、
recid は登録時点で採番・登録済み（PIDのステータスは `REGISTERED`）であるため、ステータスドキュメントを取得できる。
以下は前掲の「ワークフロー登録・承認待ち・202」で登録したアイテム（recid=1）に対する実測値である。
`actions`、`fileSet`、`metadata`、`service` は承認前後で変化しないため省略している。

**承認前（アクティビティが承認アクションで停止中）**

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

```json
{
  "@context": "https://swordapp.github.io/swordv3/swordv3.jsonld",
  "@id": "https://weko3.example.org/sword/deposit/1",
  "@type": "Status",
  "eTag": "3",
  "links": [
    {
      "@id": "https://weko3.example.org/records/1",
      "contentType": "text/html",
      "rel": [
        "alternate"
      ]
    },
    {
      "@id": "https://weko3.example.org/record/1/files/data%2Fsample.rst",
      "contentType": "application/octet-stream",
      "derivedFrom": "https://weko3.example.org/records/1",
      "rel": [
        "http://purl.org/net/sword/3.0/terms/fileSetFile"
      ]
    },
    {
      "@id": "https://weko3.example.org/record/1/files/data%2Fdata.csv",
      "contentType": "text/csv",
      "derivedFrom": "https://weko3.example.org/records/1",
      "rel": [
        "http://purl.org/net/sword/3.0/terms/fileSetFile"
      ]
    }
  ],
  "state": [
    {
      "@id": "http://purl.org/net/sword/3.0/state/ingested",
      "description": ""
    }
  ]
}
```

**承認後（アクティビティが `end_action` まで進行して完了）**

`eTag` のみが `3` から `7` へ変化し、`state`・`@type`・`links` は同一である。
DOI/CNRIハンドルが付与された場合は permalink のリンクが追加される。

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

```json
{
  "@context": "https://swordapp.github.io/swordv3/swordv3.jsonld",
  "@id": "https://weko3.example.org/sword/deposit/1",
  "@type": "Status",
  "eTag": "7",
  "links": [
    {
      "@id": "https://weko3.example.org/records/1",
      "contentType": "text/html",
      "rel": [
        "alternate"
      ]
    },
    {
      "@id": "https://weko3.example.org/record/1/files/data%2Fsample.rst",
      "contentType": "application/octet-stream",
      "derivedFrom": "https://weko3.example.org/records/1",
      "rel": [
        "http://purl.org/net/sword/3.0/terms/fileSetFile"
      ]
    },
    {
      "@id": "https://weko3.example.org/record/1/files/data%2Fdata.csv",
      "contentType": "text/csv",
      "derivedFrom": "https://weko3.example.org/records/1",
      "rel": [
        "http://purl.org/net/sword/3.0/terms/fileSetFile"
      ]
    }
  ],
  "state": [
    {
      "@id": "http://purl.org/net/sword/3.0/state/ingested",
      "description": ""
    }
  ]
}
```

**削除ワークフローの承認後**

削除アクティビティが承認されるとアイテムのPID（recid・depid・oai）が削除状態となり、
`GET /sword/deposit/<recid>` は 404 を返す。これが承認によってレスポンスが変化する唯一のケースである。

```http
HTTP/1.1 404 NOT FOUND
Content-Type: application/json
```

```json
{
  "@context": "https://swordapp.github.io/swordv3/swordv3.jsonld",
  "@type": "NotFound",
  "error": "Item not found. (recid=1)",
  "timestamp": "2026-07-28T10:44:47Z"
}
```

> **注記（要検討事項）**  
> SWORD v3プロトコルでは、承認待ちなどワークフロー処理中のオブジェクトに対しては `inWorkflow` を返すことが想定されるが、
> 現在の実装では `GET /sword/deposit/<recid>` が常に `ingested` を返すため、
> ワークフロー処理中のアイテムの状態を正しく表現できていない。


## ドキュメント仕様

### サービスドキュメント
サーバー全体の機能と操作パラメータを定義したドキュメント

| 項目                         | 型      | 説明                                                                                                                                                       |
| ---------------------------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| @context                     | string  | "https://swordapp.github.io/swordv3/swordv3.jsonld" を固定で出力。                                                                                         |
| @id                          | string  | "[WEKO3のURL]/sword/service-document"を出力。                                                                                                              |
| @type                        | string  | "ServiceDocument"を固定で出力。                                                                                                                            |
| accept                       | array   | サーバーに受け入れられるコンテンツタイプのリスト。"\*/\*"を出力する。[設定値:3](#conf03)                                                                   |
| acceptArchiveFormat          | array   | サーバーが解凍できるアーカイブ形式のリスト。"application/zip" および "multipart/form-data" を出力する。[設定値:4](#conf04)                                  |
| acceptDeposits               | boolean | サーバーがデポジットを受け入れるか否か。[設定値:5](#conf05)                                                                                                |
| acceptMetadata               | array   | サーバーで受け入れ可能なメタデータ形式のリスト。[設定値:6](#conf06)                                                                                        |
| acceptPackaging              | array   | サーバーで受け入れ可能なパッケージ形式のリスト。<br/>SimpleZip および SWORDBagIt 形式を出力し、アイテム登録もこの2形式でのみ可能。[設定値:7](#conf07) |
| authentication               | Array   | サーバーでサポートされている認証スキームのリスト。現状”OAuth”のみ対応。[設定値:15](#conf15)                                                              |
| byReferenceDeposit           | boolean | サーバーがbyReferenceDepositをサポートしているか否か。現状未対応のためFalseを出力。[設定値:12](#conf12)                                                    |
| collectionPolicy             | object  | コレクションポリシーを示すオブジェクト。[設定値:8](#conf08)                                                                                               |
| collectionPolicy.@id         | string  | コレクションポリシーのURL。                                                                                                                                |
| collectionPolicy.description | string  | コレクションポリシーの説明。                                                                                                                               |
| dc:title                     | string  | リポジトリの名称を出力。"WEKO3"を固定で出力。                                                                                                              |
| dcterms:abstract             | string  | リポジトリの説明。未設定。[設定値:2](#conf02)                                                                                                              |
| digest                       | array   | サーバーが受け入れるdigest形式のリスト。現状はSHA-256の検証が可能。[設定値:14](#conf14)                                                                    |
| maxAssembledSize             | integer | Segmented File Upload時のファイル合計最大サイズ（単位：byte）。[設定値:19](#conf19)                                                                        |
| maxByReferenceSize           | integer | By-Reference Deposit時のファイル最大サイズ（単位：byte）。[設定値:18](#conf18)                                                                             |
| maxSegmentSize               | integer | Segmented File Upload時の１ファイルの最大サイズ（単位：byte）。<br/>現時点では出力していない。                                                             |
| maxSegments                  | integer | Segmented File Upload時のセグメントの最大数。[設定値:20](#conf20)                                                                                          |
| maxUploadSize                | integer | アップロードされるファイルの最大サイズ（単位：byte）。[設定値:17](#conf17)                                                                                 |
| minSegmentSize               | integer | Segmented File Upload時の１ファイルの最小サイズ（単位：byte）。                                                                                            |
| onBehalfOf                   | boolean | 代理投稿をサポートしているか否か。[設定値:13](#conf13)                                                                                                     |
| root                         | string  | サービスドキュメントのルートURL。                                                                                                                          |
| services                     | array   | 親サービスに含まれるサービスのリスト。現状未対応。[設定値:16](#conf16)                                                                                     |
| staging                      | string  | Segmented File Upload時にコンテンツをステージング先URL。現状未対応のため空文字を出力。[設定値:10](#conf10)                                                 |
| stagingMaxIdle               | integer | ステージングされたファイルの最小保持時間。[設定値:11](#conf11)                                                                                             |
| treatment                    | object  | デポジット時に期待される処理のURLと説明を示すオブジェクト。[設定値:9](#conf09)                                                                            |
| treatment.@id                | string  | 処理のURL。                                                                                                                                                |
| treatment.description        | string  | 処理の説明。                                                                                                                                               |
| version                      | string  | サポートしているSWORDバージョン。`"http://purl.org/net/sword/3.0"`を出力。[設定値:1](#conf01)                                                                |


### ステータスドキュメント
アイテムの内容と現在の状態に関する詳細情報を示すドキュメント

| 項目                         | 型      | 説明                                                                                                                                   |
| ---------------------------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| @context                     | string  | "https://swordapp.github.io/swordv3/swordv3.jsonld" を固定で出力。                                                                     |
| @id                          | string  | "[WEKO3のURL]/sword/deposit/[アイテムのrecid]"を出力。                                                                                 |
| @type                        | string  | "ServiceDocument"を固定で出力。                                                                                                        |
| actions                      | object  | アイテムに対してSWORDで使用可能なアクション。  現時点では deleteObject のみTrueを返し、それ以外はFalseを返すようになっている。         |
| actions. appendFiles         | boolean | ファイル追加要求が発行可能か否か。                                                                                                     |
| actions.appendMetadata       | boolean | メタデータ追加要求が発行可能か否か。                                                                                                   |
| actions. deleteFiles         | boolean | ファイル削除要求が発行可能か否か。                                                                                                     |
| actions. deleteMetadata      | boolean | メタデータ削除要求が発行可能か否か。                                                                                                   |
| actions. deleteObject        | boolean | アイテム削除要求が発行可能か否か。                                                                                                     |
| actions. getFiles            | boolean | ファイル取得要求が発行可能か否か。                                                                                                     |
| actions. getMetadata         | boolean | メタデータ取得要求が発行可能か否か。                                                                                                   |
| actions. replaceFiles        | boolean | ファイル置き換え要求が発行可能か否か。                                                                                                 |
| actions. replaceMetadata     | boolean | メタデータ置き換え要求が発行可能か否か。                                                                                               |
| eTag                         | string  | アイテムのeTag。  WEKOではアイテムのリビジョン番号を返す。                                                                             |
| fileSet                      | object  | ファイルセットを示すオブジェクト。  現時点では空オブジェクトを返す。                                                                   |
| fileSet.@id                  | string  | ファイルセットのURL。                                                                                                                  |
| fileSet.eTag                 | string  | ファイルセットのeTag。                                                                                                                 |
| 【v2.0.0】links                        | array   | アイテムのリンクを示すオブジェクト。  アイテム詳細ページのURL（`rel:["alternate"]`）を出力する。DOIやCNRIハンドル（permalink/DOI）を持つ場合も同様に出力する。【v2.2.0以降】加えて、アイテムの各ファイルへのリンク（`rel:["http://purl.org/net/sword/3.0/terms/fileSetFile"]`、`derivedFrom` にレコードURL。生成は `_get_file_info`）を出力する。ワークフロー経由の複数アイテム登録時は、アクティビティ詳細画面URL（`rel:["alternate"]`）とレコード間参照の `log` も出力する。並び順は `_sort_links_for_status`（activity→record→file→other）で整列する。 |
| links[].@id                  | string  | リソースのURL。                                                                                                                        |
| links[].byReference          | string  | byReference deposit の際の参照元URL。                                                                                                  |
| links[].contentType          | string  | リソースのコンテンツタイプ。                                                                                                           |
| links[].dcterms:isReplacedBy | string  | 同じオブジェクト内のファイルの新しいバージョンへのURL。                                                                                |
| links[].dcterms:relation     | string  | 非SWORDアクセスポイントへのURL。                                                                                                       |
| links[].dcterms:replaces     | string  | 同じオブジェクト内の古いバージョンのファイルへのURL。                                                                                  |
| links[].depositedBy          | string  | アイテム登録を行ったユーザーの識別子。                                                                                                 |
| links[].depositedOn          | string  | アイテム登録日時のタイムスタンプ。                                                                                                     |
| links[].depositedOnBehalfOf  | string  | 代理投稿により登録を行ったユーザーの識別子。                                                                                           |
| links[].derivedFrom          | string  | 現在のリソースが派生したリソースのURLへの参照。                                                                                        |
| links[].eTag                 | string  | リソースのeTag。                                                                                                                       |
| links[].log                  | string  | クライアントが知っておくべきデポジットに関連する情報。                                                                                 |
| links[].packaging            | string  | リソースがパッケージである場合、パッケージ形式の識別子を示す。                                                                         |
| 【v2.0.0】links[].rel                  | string  | リソースとオブジェクトの関係。  以下の何れかの文字列を持つ。<ul><li>alternate</li><li>packaging</li><li>depositedOn</li><li>depositedOnBehalfOf</li><li>status</li><li>log</li><li>dcterms:relation</li><li>dcterms:replaces</li><li>dcterms:isReplacedBy</li><li>versionReplaced</li><li>eTag</li><li>byReference</li><li>derivedFrom</li><li>metadataFormat</li><li>【v2.2.0以降】http://purl.org/net/sword/3.0/terms/fileSetFile</li></ul>【v2.2.0以降】（`fileSetFile` は `WEKO_SWORDSERVER_SWORD_VERSION` と `WEKO_SWORDSERVER_FILE_SET_FILE` の連結で生成する） |
| links[].status               | string  | 取り込みに関するリソースのステータス。                                                                                                 |
| links[].versionReplacedOn    | string  | 現在のリソースが新しいリソースに置き換えられた日付。                                                                                   |
| metadata                     | object  | メタデータを示すオブジェクト。  現時点では空オブジェクトを返す。                                                                       |
| metadata.@id                 | string  | メタデータのURL。                                                                                                                      |
| metadata.eTag                | string  | メタデータのeTag。                                                                                                                     |
| service                      | string  | サービスドキュメントのURL。                                                                                                            |
| state                        | array   | アイテムがサーバー上にある状態のリスト。                                                                                               |
| state[].@id                  | string  | 状態の識別子。直接登録の場合は"http://purl.org/net/sword/3.0/state/ingested"（`_get_status_document`、eTag=リビジョン番号）、ワークフロー経由登録の場合は"http://purl.org/net/sword/3.0/state/inWorkflow"（`_get_status_workflow_document`）を出力する。複数アイテム登録時は、v2.2.0 以降で追加された `_get_status_multi_document` が登録方式に応じて状態を決定する。 |
| state[].description          | string  | 状態の説明                                                                                                                             |

### エラードキュメント
エラー内容を表すドキュメント

| 項目      | 型     | 説明                                                                |
| --------- | ------ | ------------------------------------------------------------------- |
| @context  | string | "https://swordapp.github.io/swordv3/swordv3.jsonld"を固定で出力。   |
| @type     | string | エラータイプを示す文字列。[エラータイプ](#エラータイプ) を参照。    |
| error     | string | エラー内容の説明。                                                  |
| log       | string | より詳細なエラー内容。現在は出力していない。                        |
| timestamp | string | エラー発生時のタイムスタンプ。                                      |

## エラータイプ

| エラータイプ文字列           | エラーコード | エラー原因等                                                                           |
| ---------------------------- | ------ | -------------------------------------------------------------------------------------------- |
| **SWORD v3 ErrorType**       |        |                                                                                              |
| AuthenticationFailed         | 403    | 認証に失敗。                                                                                 |
| AuthenticationRequired       | 401    | 認証情報が不足。                                                                             |
| BadRequest                   | 400    | リクエストに何らかの不備がある。                                                             |
| ByReferenceFileSizeExceeded  | 400    | サーバーの制限を超えるファイルをデポジットしようとした。                                     |
| ByReferenceNotAllowed        | 412    | サーバーが By-Reference deposit をサポートしていない。                                       |
| ContentMalformed             | 400    | リクエスト本文の内容に不正がある。                                                           |
| ContentTypeNotAcceptable     | 415    | サーバーで許可されていないコンテンツタイプをリクエストした。                                 |
| DigestMismatch               | 412    | リクエストヘッダーによって提供されたdigestがサーバーで受け取ったコンテンツと一致していない。 |
| ETagNotMatched               | 412    | リクエストヘッダーによって提供されたIf-Matchの値が更新対象コンテンツのeTagと一致していない。 |
| ETagRequired                 | 412    | リクエストヘッダーにIf-Matchの値が指定されていない。                                         |
| Forbidden                    | 403    | サーバーによって許可されていない操作をリクエストした。                                       |
| FormatHeaderMismatch         | 415    | サーバーがサポートしていない形式のコンテンツがリクエストされた。                             |
| InvalidSegmentSize           | 400    | Segmented File Upload時のファイルサイズが範囲外。                                            |
| MaxAssembledSizeExceeded     | 400    | Segmented File Upload時の合計ファイルサイズが最大値を超えている。                            |
| MaxUploadSizeExceeded        | 413    | アップロードされたコンテンツサイズが最大値を超えている。                                     |
| MetadataFormatNotAcceptable  | 415    | サーバーがサポートしていない形式のMetadata-Formatがリクエストされた。                        |
| MethodNotAllowed             | 405    | メソッドへのアクセスが許可されていない。                                                     |
| OnBehalfOfNotAllowed         | 412    | サーバーが On-Behalf-Of をサポートしていない。                                               |
| PackagingFormatNotAcceptable | 415    | サーバーがサポートしていない形式のPackagingフォーマットがリクエストされた。                  |
| SegmentedUploadTimedOut      | 410    | Segmented File Upload先のURLにアクセスできない。                                             |
| SegmentLimitExceeded         | 400    | セグメント数が最大値を超えている。                                                           |
| UnexpectedSegment            | 400    | サーバーが予期していないセグメントを受信した。                                               |
| **Additional ErrorType**     |        |                                                                                              |
| NotFound                     | 404    | リクエストされたリソースが存在しない。                                                       |
| ServerError                  | 500    | サーバー内部エラーが発生した。                                                               |
| TooManyRequests              | 429    | 分間のリクエスト数が制限を超えている。                                                       |

## 関連モジュール


  - invenio_oauth2server：OAuthトークンによるユーザー認証を行う

  - invenio_deposit：OAuthトークンが参照するデポジット操作スコープを定義している

  - weko_swordserver：リクエストの処理を行う

  - weko_records_ui：レコード情報の取得、アイテムの削除を実行する

  - weko_search_ui：インポート処理およびメタデータのマッピング処理を実行する

  - weko_workflow：ワークフロー経由でインポート処理を実行する

## 関連テーブル

  - item_type_mapping：アイテムタイプとjpcoar語彙のマッピング情報を保持する

    - id：ID
    - item_type_id：アイテムタイプID
    - mapping：マッピング定義(JSON)

  - sword_clients：SWORD連携設定情報を保持する

    - id：ID
    - client_id：クライアントID
    - active：有効フラグ
    - registration_type_id：登録方式区分。1:直接登録、2:ワークフロー登録
    - mapping_id：マッピング定義ID
    - workflow_id：ワークフローID
    - duplicate_check：アイテム重複チェックフラグ
    - meta_data_api：メタデータ補完APIの優先順序

  - jsonld_mappings：アイテムタイプとJSON-LD語彙のマッピング定義設定を保持する

    - id：マッピング定義ID
    - name：マッピング定義名
    - mapping：マッピング定義(JSON)
    - item_type_id：アイテムタイプID
    - version_id：バージョンID
    - is_delete：論理削除フラグ

  - oauth2server_token：クライアントが使用できるトークンを保持する

    - id：オブジェクトID
    - client_id：クライアントID
    - user_id：ユーザーID
    - token_type：トークンタイプ
    - access_token：アクセストークン
    - refresh_token：リフレッシュトークン
    - expires：有効期限
    - _scopes：スコープ
    - is_personal：個人用トークンフラグ
    - is_internal：内部用トークンフラグ


## 処理概要
使用する設定値は[サーバー設定値](#サーバー設定値)、エラーメッセージは[エラーメッセージ](#エラーメッセージ)を参照。

### サービスドキュメント取得機能：GET /sword/service-document

- リクエストをチェックする
    - Authorizationヘッダーに記載されたOAuth認証情報を使用しWEKOにログインする
    - On-Behalf-Ofヘッダーが存在する場合、サーバー設定を確認する
- サーバー設定値を参照し、サービスドキュメントを生成する
- サービスドキュメントを返却する

### アイテム登録機能：POST /sword/service-document
#### GRDM側(想定)
1. GRDMでインポート画面を表示する際、WEKOのAPIを使用しユーザーの選択可能な登録先を取得する
2. GRDMでインポートするデータを指定し、パッケージ化する
3. WEKOのエンドポイントPOST /sword/service-documentにパッケージを送信する  
  この時、リクエストヘッダーにアクセストークンを付加する

#### WEKO3側
1. リクエストをチェックする
    - **`Authorization`** ヘッダーに記載されたアクセストークンを使用しユーザーを認証する。  
      アクセストークンのScopeを確認し、`deposit:write`、`deposit:actions`、`item:create`が与えられていなければエラーとする。
    - **`On-Behalf-Of`** ヘッダーが存在する場合、`On-Behalf-Of`許容設定（[設定値:13](#conf13)）が無効であればエラー（[メッセージ:2](#err02)）とする。
    - **`Content-Length`** ヘッダーおよびファイルサイズを検証する。  
      `Content-Length`ヘッダーの値あるいはファイルサイズがアップロードのサイズ上限（[設定値:17](#conf17)）を上回っていればエラー（[メッセージ:5](#err05)）とする。
    - **`Content-Disposition`** ヘッダーを解析する。  
      値が`attachment`かつオプションにファイル名が指定されているかを確認し、満たさない場合はエラー（[メッセージ:8](#err08)）とする。
      リクエストのファイルの有無や実際のファイルと上記のファイル名の合致を確認し、不一致であればエラー（[メッセージ:9](#err09)）とする。
    - **`Content-Type`** ヘッダーをもとに送付されたファイルを検証する。  
      ヘッダーの値が`application/zip`でなければ、エラー（[メッセージ:6](#err06)）とする。
    - **`Packaging`** ヘッダーを検証する。  
      値の末尾が`SWORDBagIt`のとき、`/metadata`フォルダ直下に`sword.json`ファイルが存在すればSWORDBagIt形式と判定し、なければエラー（[メッセージ:16](#err16)）とする。  
      値の末尾が`SimpleZip`のとき、`/data`フォルダ直下に`ro-crate-metadata.json`ファイルが存在すればRO-Crate+BagIt形式と判定し、`.tsv/.csv`ファイルがあればTSV/CSV形式、`.xml`ファイルがあればXML形式と判定する。  
      値がその他の場合はエラー（[メッセージ:07](#err07)）とする。
    - **`Digest`** ヘッダーを検証する。  
      メタデータ形式がJSON-LD、かつダイジェスト検証設定（[設定値:21](#conf21)）が有効であるとき、DigestとリクエストボディのZipファイルのハッシュ値が一致しなければエラー（[メッセージ:10](#err10)）とする。

    ※ SWORD APIでは使用可能なエラータイプが定められているため、適切なエラータイプが存在しない場合はBad Request（エラーコード400）とし、エラードキュメントにエラー原因を記述し返却する。

2. ファイル内容に不備が無いかのチェックを行う

    Zipファイルを展開し、必要なファイルが含まれているか確認する。メタデータファイル形式によって必須事項が異なる。

    **TSV/CSV形式**
    - メタデータを記述したTSV/CSVファイルが含まれていなければエラーとする。

    **XML形式**
    - メタデータを記述したXMLファイルが含まれていなければエラーとする。

    **JSON-LD形式**
    - 登録対象のファイルそれぞれのハッシュ値が`manifest-sha256.txt` に記載されている値と一致しなければエラー（[メッセージ:24](#err24)）とする。

3. 登録の前処理を行う

   メタデータファイル形式がXMLおよびJSON-LDであれば、メタデータをアイテムタイプへマッピングする。  
   また、アイテムを登録するとき、一括登録機能をもちいて直接登録をするか、個別登録機能をもちいてワークフローを経由して登録するかを、
   [ADMIN_16_1：SWORD API TSV/XML](../admin/ADMIN_16_1.md)および[ADMIN_16_2：SWORD API JSON-LD](../admin/ADMIN_16_2.md)の設定から取得する。  
   このとき、設定されたワークフローが削除されていた場合や、Item Registration アクションが含まれていなければエラー（[メッセージ:22](#err22)）とする。

    **TSV/CSV形式**
    - メタデータのマッピングを行わず、直接アイテムタイプとして読み込む。
    - アイテムタイプをもとに、使用できるワークフローを取得する。

    **XML形式**
    - メタデータをアイテムタイプにマッピングする。
    - アイテムタイプとjpcoar語彙のマッピング定義からのキーが一致するXMLのメタデータの属性値を探す。
    - 新しいJSONを作成し対応する「item_xxxx」をキー、対応するXMLのメタデータ部分を値とする。

    **JSON-LD形式**
    - アクセストークンから、マッピング定義、マッピング先アイテムタイプを取得する。  
        クライアントに対する設定がない場合はエラー（[メッセージ:21](#err21)）とする。
    - JSONファイルからメタデータを取得し、マッピング定義に基づいてメタデータをアイテムタイプへマッピングする。  
        マッピング処理の詳細については、[メタデータマッピング機能](../admin/ADMIN_2_5.md#マッピング機能)を参照。  
        SWORD APIとしては原則1リクエストにつき1つのアイテムが登録されるべきだが、例外としてアイテム分割フラグ（[wk:isSplited](../admin/ADMIN_2_5.md#wkissplitedアイテム分割フラグ)）が有効であれば、メタデータを論文アイテムと論拠データアイテムに分割する。
        [アイテム分割機能](#アイテム分割機能)を参照。  
    - 登録用ファイル保存フラグ（[wk:saveAsIs](../admin/ADMIN_2_5.md#wksaveasis登録用ファイル保存フラグ)）が有効であれば、メタデータを含むZIPファイルそのものをアイテムのファイルとして
      登録するようにメタデータを作成する。
    - マッピング先が無いメタデータはテキストエリアに保存する。
    - メタデータ自動補完フラグ（[wk:metadataAutoFill](../admin/ADMIN_2_5.md#wkmetadataautofillメタデータ自動補完フラグ)）が有効で、補完にもちいるDOIが指定されていれば、メタデータ補完APIを呼び出し、メタデータを補完する。
    - 【v2.2.0以降】researchmap連携フラグ（`wk:researchmapLinkage`）が有効な場合、ワークフロー経由での登録時にresearchmap業績連携（`cris_linkage.researchmap`）を有効化する。フラグは `JsonLdMapper` が `system_info["researchmap_linkage"]`（既定 `False`）として取得し、`weko_swordserver/views.py`（`post_service_document` / `put_object`）が `item["metadata"]["researchmap"]` に設定、`weko_workflow/headless/activity.py`（`HeadlessActivity`）がアクティビティ登録データの `cris_linkage.researchmap` へ引き渡す。
    - ファイルが階層化されている場合、weko3のストレージでは階層を維持できないため、あらかじめ相対パスをURLエンコードしてファイル名を改め、`/data/`フォルダ直下に配置する。  
      例：`/data/20230101/sample.pdf` → `/data/20230101%2Fsample.pdf`

    **共通処理**
    - `On-Behalf-Of`ヘッダーが存在する場合、その値を取得しアイテムの代理投稿者情報とする。
    - 読み込まれたメタデータのバリデーションチェックや必須項目のチェックを行い、問題があればエラー（[メッセージ:11](#err11)）とする。
    - 登録先インデックスの状態やアイテムの公開ステータスのチェックを行い、問題があればエラーとする。
    - SWORD API設定（[ADMIN_16_1](../admin/ADMIN_16_1.md)、[ADMIN_16_2](../admin/ADMIN_16_2.md)）でアイテム重複チェックが有効であれば、[アイテムの重複チェック](../user/USER_4_6.md#4-アイテム重複チェック機能)を行う。  
      重複している場合はエラー（）とする。

4. 登録処理を行う
   アイテムの登録方法に応じて別々の登録処理を行う。

    **直接登録の場合**
    - 一括インポート機能を使用してインポート処理を行う。

    **ワークフロー経由で登録する場合**

    - 設定されたワークフローで新しいアクティビティを作成する。
    - 読み込まれたメタデータをもとにアクティビティにメタデータや登録先インデックスを保存する。
    - 承認不要のワークフローの場合はワークフローを最後まで実行し登録を完了させる。
    - 承認が必要なワークフローの場合はアクティビティを承認アクションまで進める。
    - アクティビティの進行に必要なのメタデータが存在しない場合はアクティビティを停止し、どのメタデータが必須かエラーメッセージをJSON-LD形式で返却する。
    - 【v2.0.0】アイテムのPIDと、レコードのURL、アクティビティ詳細画面のURLを返却する。
    - 【v2.2.0以降】ファイル情報がある場合ファイルリンクを返却する。

    ※ メタデータ形式がXML形式の場合、現時点ではインデックスを指定することができないため、直接登録は行えない。  
      また、ワークフロー経由で登録する場合、ワークフローに登録先インデックスが指定されていなければ、アクティビティにメタデータとファイルを登録して停止する。

    アイテムの登録処理に失敗した場合は、エラー（[メッセージ:14](#err14)）とする。

5. レスポンスを返却する
   - 【v2.0.0】直接登録の場合は、登録されたアイテムのURLをステータスドキュメントに含めて返却する。ワークフロー経由の場合は、承認待ちで停止したか最後まで完了したかに関わらず、アクティビティ詳細画面のURLを含める。
   - 【v2.2.0以降】登録されたアイテムのURL、ファイル情報がある場合はそのファイルのURLをステータスドキュメントに含めて返却する。ワークフロー経由の場合は、承認待ちで停止したか最後まで完了したかに関わらず、アクティビティ詳細画面のURLも含める（直接登録の場合は含まない）。
   - レスポンスコードは、直接登録は 201、ワークフロー経由は最後のアクションが `end_action` まで進んだ場合 201、それ以外（承認待ち等）は 202 とする（[ワークフロー有無によるレスポンスの違い](#ワークフロー有無によるレスポンスの違い)）。
   - 一連の登録処理に問題がありエラーが発生した場合は、エラードキュメントを返却する。

### アイテム状態取得機能：GET /sword/deposit/&lt;recid&gt;

- リクエストをチェックする
    - Authorizationヘッダーに記載されたOAuth認証情報を使用しWEKOにログインする
    - On-Behalf-Ofヘッダーが存在する場合、サーバー設定を確認する
- 指定されたrecidからアイテム情報を取得する
- 取得したアイテム情報からステータスドキュメントを生成する
- ステータスドキュメントを返却する

### アイテム更新機能：PUT /sword/deposit/&lt;recid&gt;

- 更新の場合は、アイテムIDとアイテムのURLが必要である。詳細は[使用語彙](../admin/ADMIN_2_5.html#usedvocabraries)を参照。

ほとんどの処理はアイテム状態取得機能と同様であるが、以下の点が異なる。

- アイテムの分割は許可されない
- 更新ファイルから読み取ったアイテムID（`item["id"]`）が、リクエストURLのパスパラメータで指定されたアイテムID（recid）と一致しない場合は 400（`BadRequest`、`Item id does not match. item: ..., request: ...`）とする。また、アイテムが未登録（`status` が `new`）と判定された場合も 400（`This item is not registered yet: ...`）とする。
  - 【v2.2.0以降】更新ファイルに アイテムID（`identifier`）が無い場合は、`check_import_items` → 各形式の `check_*_import_items` → `weko_search_ui.utils.handle_check_exist_record` で、リクエストURLの recid（`request.view_args`）によりアイテムIDが補完される。URI（`uri`）が無い場合は `<host>/records/<アイテムID>` で補完される。
  - 【v2.0.0】ファイルに記載したアイテムIDが recid と異なる場合は 400（`Item id does not match. ...`）。
- SWORD v3プロトコルでは、PUTメソッドはアイテムのメタデータとファイルすべての置き換えを意味するが、
  例外として[メタデータのみ置換フラグ](../admin/ADMIN_2_5.md#wkmetadatareplaceメタデータのみ置換フラグ)が有効な場合は、
  メタデータのみを置き換え、ファイルを維持する。  
  本来、このような扱いはメタデータのURIに対するPOSTメソッドで行うべき処理であるが、暫定的にアイテム更新のPUTメソッドで対応する。
- 画面やAPI同士との競合を避けるため、排他制御を行う。排他制御によって更新が拒否された場合は、エラー（[ーメッセージ:25](#err25)）とする。  
  一括インポート機能によって更新中である場合、すでにアイテムに対するアクティビティが存在する場合も同様にエラー（[ーメッセージ:26](#err26)、[メッセージ:27](#err27)）とする。


### アイテム削除機能：DELETE `/sword/deposit/<recid>`

- リクエストをチェックする
    - Authorizationヘッダーに記載されたOAuth認証情報を使用しWEKOにログインする
    - On-Behalf-Ofヘッダーが存在する場合、サーバー設定を確認する
- [ADMIN_16_1：SWORD API TSV/XML](../admin/ADMIN_16_1.md)および[ADMIN_16_2：SWORD API JSON-LD](../admin/ADMIN_16_2.md)の設定、
  ワークフローに削除用フローが設定されているかを確認し、直接削除を行うか、ワークフローを経由して削除するかを決定する。
- 画面やAPI同士との競合を避けるため、排他制御を行う。排他制御によって更新が拒否された場合は、エラー（[メッセージ:25](#err25)）とする。  
  一括インポート機能によって更新中である場合、すでにアイテムに対するアクティビティが存在する場合も同様にエラー（[メッセージ:26](#err26)、[メッセージ:27](#err27)）とする。
- 直接削除の場合、アイテムの削除を行う
- ワークフロー経由で削除する場合、削除用のアクティビティを作成し、承認アクションがなければアイテムの削除を行う。ある場合はアクティビティを承認アクションまで進めて停止する。
- 空のレスポンスを返却する


### アイテム分割機能

- SWORD v3プロトコルでは、1リクエストにつき1つのアイテムが登録されるべきであるが、WEKO3ではアイテム分割機能を提供している。
- これは、1つのアイテムを論文アイテムと論拠データアイテムに分割して登録する機能であり、複数アイテムを1リクエストで登録するために提供される機能ではない。
- この機能を使用するには、JSON-LD形式のメタデータ内で、`wk:isSplited`プロパティに`true`を設定する必要がある。
- 記述方法については、[ADMIN_2_5：RO-Crate インポート](../admin/ADMIN_2_5.md#wkissplitedアイテム分割フラグ)を参照。
- 分割されるアイテムは、論文アイテムと論拠データアイテムの2種に分類され、相互にアイテムリンクされる。
- 論文アイテムから論拠データアイテムへのアイテムリンクのリレーションタイプは`isSupplementedBy`、論拠データアイテムから論文アイテムへのアイテムリンクのリレーションタイプは`isSupplementTo`である。
- アイテムリンクにはアイテムIDが必要なため、先に論拠データを登録しそのアイテムIDを取得し、論文アイテムを登録する際に相互にアイテムリンクを設定する。 
- 【v2.0.0】レスポンスには、最後に登録したアイテムのステータスドキュメントを返す。
- 【v2.2.0以降】生成されるアイテムURLおよびワークフローがある場合はそれらのURLをレスポンスで返す。
- 【v2.2.0以降】分割アイテム間で設定したリンク情報は、ステータスドキュメントの"log"フィールドに含めて返却される。
- このとき、`isSupplementTo`のアイテムリンク先をもつ論拠データアイテムを先に登録するように、アイテムの登録順を制御する。

### 処理に関するエトセトラ

- ZIPの展開に使用しているライブラリ：zipfile
- ハッシュ値の計算に使用しているライブラリ：hashlib
- Bagの整合性検証に使用しているライブラリ：[bagit v1.7.0](https://github.com/LibraryOfCongress/bagit-python/tree/v1.7.0)
- アイテムをインポートする際に作成する一時ディレクトリは以下のようにミリ秒までの日時を含めて生成する。

    /tmp/weko_import_YYYYMMDDhhmmssfff


## エラーメッセージ
1. OAuthトークンがリクエストに含まれていない場合<span id="err01">
  ```python
  "OAuth token is missing in the request."
  ```

2. ```On-Behalf-Of``` ヘッダーがサポートされていない場合<span id="err02">
  ```python
  "Not support On-Behalf-Of but request has it."
  ```

3. リクエストにファイルが含まれていない場合<span id="err03">
  ```python
  "No file part."
  ```

4. ファイルが選択されていない場合<span id="err04">
  ```python
  "No selected file."
  ```

5. ```Content-Length``` が最大アップロードサイズを超える場合<span id="err05">
  ```python
  "Content size is too large. (request:[Content-Lengthの値], maxUploadSize:[最大アップロードサイズ])"
  ```

6. サポートされていない ```Content-Type``` がリクエストに含まれている場合<span id="err06">
  ```python
  "Not accept Content-Type: [サポートされていないContent-Type]"
  ```

7. サポートされていないパッケージング形式がリクエストに含まれている場合<span id="err07">
  ```python
  "Not accept packaging: [サポートされていないパッケージング形式]"
  ```

8. ```Content-Disposition``` ヘッダーからファイル名を取得できない場合<span id="err08">
  ```python
  "Cannot get filename by Content-Disposition."
  ```

9. リクエストボディにファイルが見つからない場合<span id="err09">
  ```python
  "Not found [ファイル名] in request body."
  ```

10. リクエストボディとダイジェストの検証に失敗した場合<span id="err10">
  ```python
  "Failed to verify request body and digest."
  ```

11. インポートアイテムのチェック中にエラーが発生した場合<span id="err11">
  ```python
  "Item check error: [エラーメッセージ]"
  ```
  【v2.2.0以降】当該アイテムに警告（warnings）が存在する場合は、エラーメッセージに `, 'warnings': [...]` を連結して併記する（`weko_swordserver/views.py` の `post_service_document` / `put_object`）。

12. アイテムが既に登録されている場合<span id="err12">
  ```python
  "This item is already registered: [アイテムのタイトル]"
  ```

13. アイテムの重複を検知した場合<span id="err13">
  ```python
  "New item appears to be a duplicate: [重複が疑われるアイテムIDのリスト]"
  ```

14. アイテムのシステムへのインポート中にエラーが発生した場合<span id="err14">
  ```python
  "Failed to import item; [エラーメッセージ]"
  ```

15. 管理者による設定で特定のメタデータ形式によるアイテム登録が無効な場合<span id="err15">
  ```python
  "[メタデータ形式] metadata import is not enabled."
  ```

16. SWORDBagIt形式で ```metadata/sword.json``` が存在しない場合<span id="err16">
  ```python
  "SWORDBagIt requires metadate/sword.json."
  ```

17.  RO-Crate+BagIt形式で ```ro-crate-metadata.json``` の位置が誤っている場合<span id="err17">
  ```python
  "ro-crate-metadata.json is required in data/ directory."
  ```

18.   SimpleZip形式で ```metadata/sword.json``` が存在する場合<span id="err18">
  ```python
  "packaging format is SimpleZip, but sword.json is found."
  ```

19.  ```On-Behalf-Of``` ヘッダーでユーザーが見つからない場合<span id="err19">
  ```python
  "No user found by On-Behalf-Of."
  ```

20.  ```On-Behalf-Of``` ヘッダーでユーザー検索中にエラーが発生した場合<span id="err20">
  ```python
  "Failed to get shared ID from On-Behalf-Of."
  ```

21.   クライアントに対する設定がされていない場合<span id="err21">
  ```python
  "No SWORD API setting found for client ID that you are using."
  ```

22.   ワークフローが見つからない、または削除されている場合<span id="err22">
  ```python
  "Workflow is not for item registration."
  ```

23.   マッピング定義設定のアイテムタイプIDとワークフローのアイテムタイプIDが一致しない場合<span id="err23">
  ```python
  "Item type and workflow do not match. ItemType ID must be [マッピング定義設定のアイテムタイプID], but the workflow's ItemType ID was [ワークフローのアイテムタイプID]."
  ```

24.  Bagの検証に失敗した場合<span id="err24">
  ```python
  "Failed to validate import bagit file."
  ```

25. アイテムの更新や削除処理が排他制御によって拒否された場合<span id="err25">
  ```python
  "Item [アイテムID] will be edited by another process."
  ```

26. 更新、削除対象のアイテムが一括インポートによる更新中である場合<span id="err26">
    ```python
    "Item [アイテムID] is in import progress."
    ```

27. アイテムに更新や削除のためのアクティビティが存在する場合<span id="err27">
  ```python
  "Item [アイテムID] is being edited."
  ```

## サーバー設定値

1. サーバーがサポートするSWORDプロトコルのバージョン<span id="conf01">

    ```python
    WEKO_SWORDSERVER_SWORD_VERSION = "http://purl.org/net/sword/3.0"
    ```

2. サービスの説明<span id="conf02">

    ```python
    WEKO_SWORDSERVER_SERVICEDOCUMENT_ABSTRACT = ""
    ```

3. サーバーが受け入れられるコンテンツタイプのリスト<span id="conf03">

    ```python
    WEKO_SWORDSERVER_SERVICEDOCUMENT_ACCEPT = ["*/*"]
    ```

4. サーバーが展開できるアーカイブ形式のリスト<span id="conf04">

    サーバーが異なるフォーマットでパッケージを送信した場合、サーバーはそれをバイナリファイルとして扱うことができる。  
    ```python
    WEKO_SWORDSERVER_SERVICEDOCUMENT_ACCEPT_ARCHIVE_FORMAT = ['application/zip', 'multipart/form-data']
    ```

5. ファイルの登録を受け付けるかどうか<span id="conf05">

    ```python
    WEKO_SWORDSERVER_SERVICEDOCUMENT_ACCEPT_DEPOSITS = True
    ```

6. サーバーが受け入れられるメタデータ形式のリスト<span id="conf06">

    ```python
    WEKO_SWORDSERVER_SERVICEDOCUMENT_ACCEPT_METADATA = [
        "https://github.com/JPCOAR/schema/blob/master/2.0/jpcoar_scm.xsd",
        "https://w3id.org/ro/crate/1.1/",
    ]
    ```

7. サーバーで受け入れられるパッケージ形式のリスト<span id="conf07">

    ```python
    WEKO_SWORDSERVER_SERVICEDOCUMENT_ACCEPT_PACKAGING = [
        "http://purl.org/net/sword/3.0/package/SimpleZip",
        "http://purl.org/net/sword/3.0/package/SWORDBagIt",
    ]
    """
    List of Packaging Formats URI（v2.0.2 実装では上記2形式を出力）
    - http://purl.org/net/sword/3.0/package/SimpleZip
    - http://purl.org/net/sword/3.0/package/SWORDBagIt
    """
    ```

8. サーバーの収集ポリシーのURLと説明<span id="conf08">

    ```python
    WEKO_SWORDSERVER_SERVICEDOCUMENT_COLLECTION_POLICY = {}
    """
    example:
    {
        "@id" : "http://www.myorg.ac.uk/collectionpolicy",
        "description" : "...."
    }
    """
    ```

9. デポジット時に期待される処理のURLと説明を示すオブジェクト<span id="conf09">

    ```python
    WEKO_SWORDSERVER_SERVICEDOCUMENT_TREATMENT = {}
    ```

10. セSegmented File Upload時のステージング先URL<span id="conf10">

    ```python
    WEKO_SWORDSERVER_SERVICEDOCUMENT_STAGING = ""
    ```

11. Segmented File Upload時のステージングしたファイルを保持する最小時間<span id="conf11">

    ```python
    WEKO_SWORDSERVER_SERVICEDOCUMENT_STAGING_MAX_IDLE = 3600
    ```

12. 参照によるデポジットをサポートするか<span id="conf12">

    ```python
    WEKO_SWORDSERVER_SERVICEDOCUMENT_BY_REFERENCE_DEPOSIT = False
    ```

13. 他のユーザーに代わっての代理投稿をサポートするか<span id="conf13">

    ```python
    WEKO_SWORDSERVER_SERVICEDOCUMENT_ON_BEHALF_OF = True
    ```

14. サーバーが受け入れるダイジェスト形式のリスト<span id="conf14">

    ```python
    WEKO_SWORDSERVER_SERVICEDOCUMENT_DIGEST = ["SHA-256"]
    ```

15. サポートする認証方式のリスト<span id="conf15">

    ```python
    WEKO_SWORDSERVER_SERVICEDOCUMENT_AUTHENTICATION = ["OAuth"]
    ```

16. 親サービスに含まれるサービスのリスト<span id="conf16">

    ```python
    WEKO_SWORDSERVER_SERVICEDOCUMENT_SERVICES = []
    ```

17. アップロードされるファイルの最大サイズ (整数) (バイト単位)<span id="conf17">

    ```python
    WEKO_SWORDSERVER_SERVICEDOCUMENT_MAX_UPLOAD_SIZE = 16777216000
    ```

18. 参照によってアップロードされたファイルの最大サイズ (バイト単位)<span id="conf18">

    ```python
    WEKO_SWORDSERVER_SERVICEDOCUMENT_MAX_BY_REFERENCE_SIZE = 30000000000000000
    ```

19. Segmented File Uploadの合計サイズの最大サイズ (整数) (バイト単位)<span id="conf19">

    ```python
    WEKO_SWORDSERVER_SERVICEDOCUMENT_MAX_ASSEMBLED_SIZE = 30000000000000
    ```

20. Segmented File Uploadがサポートされている場合、サーバーがひとつのアップロードで受け入れるセグメントの最大数<span id="conf20">

    ```python
    WEKO_SWORDSERVER_SERVICEDOCUMENT_MAX_SEGMENTS = 1000
    ```

21. クライアントにダイジェストを送信することを要求するか<span id="conf21">

    ```python
    WEKO_SWORDSERVER_DIGEST_VERIFICATION = True
    ```

22. SWORD APIを使用することができるロール<span id="conf22">

    ```python
    WEKO_SWORDSERVER_DEPOSIT_ROLE_ENABLE = [
        "System Administrator",
        "Repository Administrator",
        "Community Administrator",
        "Contributor"
    ]
    ```
23. BagIt整合性検証の有効化<span id="conf23">

    ```python
    WEKO_SWORDSERVER_BAGIT_VERIFICATION = True
    ```

24. 【v2.2.0以降】ファイルリンク（fileSetFile）の rel を生成するためのパス<span id="conf24">

    `WEKO_SWORDSERVER_SWORD_VERSION`（[設定値:1](#conf01)）と連結して、ステータスドキュメントの各ファイルリンク（`links[].rel`）を生成する。
    release_v2.1.0 では `scripts/instance.cfg` での設定が削除され（#63281）、`weko_swordserver/config.py` の既定値が使われる。
    ```python
    WEKO_SWORDSERVER_FILE_SET_FILE = "/terms/fileSetFile"
    ```

## 実装補足（v2.0.2）

- 中核実装モジュールは **weko-swordserver**（`invenio-sword` は同梱されず、SWORD処理は自作の weko-swordserver に集約）。エンドポイント（`views.py`、Blueprint `url_prefix="/sword"`）：`get_service_document` / `post_service_document`（GET/POST `/sword/service-document`）、`get_status_document` / `put_object` / `delete_object`（GET/PUT/DELETE `/sword/deposit/<recid>`）。
- 【v2.0.6】認証は Bearer/OAuth2（`before_request` の `verify_oauth_token_and_set_current_user` ＋ `@oauth2.require_oauth()`）。スコープ：`deposit:write` / `deposit:actions`（invenio-deposit）、`item:create` / `item:update` / `item:delete`（weko-items-ui）、Workflow登録時は `user:activity`（weko-workflow）。POST/PUT/DELETE は `decorators.check_deposit_role()`（v2.0.6 で `@roles_required(WEKO_SWORDSERVER_DEPOSIT_ROLE_ENABLE)` から置き換え。リクエスト時に `current_app.config["WEKO_SWORDSERVER_DEPOSIT_ROLE_ENABLE"]` を読み、`weko_accounts.utils.roles_required` で判定）。
- 関連モジュール：weko-swordserver（本体）、weko-search-ui（`import_items_to_system` / `import_items_to_activity` / `delete_items_with_activity`、BagIt `bagit>=1.7.0`）、weko-records（`ItemTypeJsonldMapping` ＝ `jsonld_mappings`）、weko-items-ui、weko-admin（一時ディレクトリ `TempDirInfo`）、weko-accounts（`roles_required` / `limiter`）、weko-logging、weko-notifications、invenio-files-rest、invenio-oaiserver（`OaiIdentify`）。
- DELETE 成功時、アクティビティ使用時のURLは **Location** ヘッダーに含まれる。
- レート制限（`@limiter.limit`）により超過時は 429（`TooManyRequests`）。

## 更新履歴

| 日付       | GitHubコミットID                           | 更新内容                                                 |
| ---------- | ------------------------------------------ | -------------------------------------------------------- |
| 2022/06/13 | e6db31c99d459605f5bc09f15c4abd07ea573428   | 初版作成                                                 |
| 2023/08/31 | 353ba1deb094af5056a58bb40f07596b8e95a562   | ADMIN-2-4へのリンクを追加                                |
| 2025/02/12 | 91e291b7bdb24c0f6cbc65d603f2f9427cd0f031   | JSON-LD形式のメタデータ登録機能を追加                    |
| 2025/03/07 | 6918f05b5dccb52126c36afb5f9b180e847c958f   | アイテムの分割機能について追記                           |
| 2025/06/03 | c145ed4a8052597a2e552a628c92f3fa60b878d4   | 更新・削除機能およびメタデータのみ置換フラグについて記載 |
| 2026/07/14 |                                            | 実装(v2.0.2)と突き合わせ。ACCEPT_PACKAGING/ACCEPT_ARCHIVE_FORMAT/DEPOSIT_ROLE_ENABLEの実値へ修正、BAGIT_VERIFICATION追加、実装補足（weko-swordserver・エンドポイント・スコープ・関連モジュール・DELETE Locationヘッダー）を追記 |
| 2026/07/14 |                                            | 本文を実装準拠に修正（サービスドキュメントのacceptPackaging/acceptArchiveFormat、利用可能ロール）           |
| 2026/07/17 |                                            | v2.1.0差分反映：`wk:researchmapLinkage`連携（`cris_linkage.researchmap`）・checkエラー時warnings併記、ステータスドキュメントの`links`（fileSetFile/derivedFrom・複数登録時Activityリンク/log）・`state`のinWorkflow・設定値conf24（`WEKO_SWORDSERVER_FILE_SET_FILE`）を追記 |
| 2026/07/28 |                                            | 「ワークフロー有無によるレスポンスの違い」を追加（直接登録／ワークフロー登録の差分一覧、POST・DELETEのレスポンス例、ワークフロー承認後のレスポンスの挙動とGETの承認前後比較）。レスポンス例はv2.1.0実装に対する実測値を採録                                                     |
| 2026/10/05 | 508030789 | release_v2.1.0突合：登録可能ロール設定の実行時参照（`check_deposit_role`）を追記、PUT時の recid によるID/URI補完（`handle_check_exist_record` が `request.view_args` の recid を使用）とID不一致時400を実装準拠で明記、直接登録時の`links`順序（レコード→ファイル→permalink）を修正、重複していた設定値（conf2）を削除、conf24 は config.py 既定値を使用する旨（instance.cfg から削除、#63281）を追記 |
| 2026/10/05 | 508030789 | v2.1.0タグ付けに伴う記述訂正：state[].@id の「従来は ingested 固定」を訂正（v2.0.4 でもワークフロー経由は inWorkflow） |
