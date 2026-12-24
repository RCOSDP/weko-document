# メタデータ表示

## 目的・用途

本機能は、登録されたアイテムの詳細情報を閲覧できる機能である。

## 利用方法

アイテムのメタデータは、アイテムリストにおいて表示されているアイテムを押下することで表示される。

## 利用可能なロール

| ロール | システム管理者 | リポジトリ管理者 | コミュニティ管理者 | 登録ユーザー | 一般ユーザー | ゲスト(未ログイン) |
| --- | --- | --- | --- | --- | --- | --- |
| 利用可否 | ○ | ○ | ○ | ○ | ○ | ○ |

## 機能内容

1. アイテムの詳細情報を表示する。

  - アイテムの詳細画面について、メタデータの表示を階層表示とする。

      - 表を階層ごとに分ける。

      - 階層表示は、アイテムタイプ設定における「プロパティの階層構造」に基づくものとする。

  - アイテム詳細画面のメタデータのラベルが複数言語表示される

      - 【Administration > アイテムタイプ管理(ItemTypes) >メタデータ (Metadata) 画面】の 「Localization Settings」 の「Japanese」/「English」に設定した内容を、ラベルに表示する。
        - 「公開日」については、上記設定が無い場合はコンフィグ（weko-itemtypes-ui の WEKO_ITEMTYPES_UI_PUBDATE_DEFAULT_TITLES）の内容を固定表示する。

  - アイテムの詳細画面での作成者について表示する。

      - アイテムの詳細画面に作成者の氏名リンクを以下の優先順位で表示する。

          - 言語の優先順位  
            1.1 UI表示言語に一致した言語の値  
            1.2 1.1が無い場合、入力順で最初に入力された言語の値

          - アイテムリストに表示される作成者について、画面表示と同じ言語の姓名を表示する。表示する姓名は、「Web画面の表示言語＞英語＞アイテム登録時の１つ目の言語＞言語無しで登録した時の１つ目の値」の表示順に従う。

          - 言語はアイテムリストには表示しない。

          - 姓、または名のみのフィールドを入力していた場合も同様に、「Web画面の表示言語＞英語＞アイテム登録時の１つ目の言語＞言語無しで登録した時の１つ目の値」の表示順に従って表示する。

          - 【Administration > アイテムタイプ管理(ItemTypes) > メタデータ (Metadata) 画面】の言語のサブプロパティの"Show List"のチェックを非活性とする。

          - 作成者の「姓名」「姓」「名」「別名」  
            1.1 作成者姓名  
            1.2 作成者姓  
            1.3 作成者名  
            1.4 作成者別名

      - 作成者の氏名リンクを押すと、作成者の詳細情報をフォームで表示する。

          - フォームのテンプレートを以下の通りである。

            ```
            [タイトル]

            [作成者識別子Scheme] [作成者識別子(作成者識別子URIのリンクを付く)]

            [言語]　[作成者姓名]

            　　　　[作成者別名]

            　　　　[所属機関識別子Scheme] [所属機関識名] [所属機関識別子(所属機関識別子URIのリンクを付く)]

            [リポジトリを検索する]リンク
            ```

  - 説明

      - [タイトル]  
        作成者の氏名リンク

      - [作成者識別子]  
        作成者識別子の情報をまとめる。

      - [作成者の情報]

      - 言語のごとに氏名、所属項目をまとめる。  
        ・言語の表示順位に対して、システム言語設定順で言語を並べる。  
        ・ja-kanaがある場合、jaの直下に配置する。  
        ・言語がない場合、フォームの下部に配置する。

          - [作成者姓名]  
            同一言語で「姓名」が入力されている場合、「姓」「名」が表示されない。

      - [リポジトリを検索する]リンク  
        リンクを押すと、該当作成者名を条件とし、アイテム検索を実施する。

  - アイテムの詳細画面での書誌情報について以下のようなテンプレートで表示する。

      - テンプレート

        ```
        [言語] : [タイトル]

        巻 {xxx}, 号 {xxx}, p. {開始ページ}-{終了ページ}, ページ数 {xxx}, 発行年 {YYYY-MM-DD} {YYYY-MM-DD}　（日本語の場合）

        Volume {xxx}, Issue {xxx}, p. {開始ページ}-{終了ページ}, Number of Pages {xxx}, Issued Date {YYYY-MM-DD} {YYYY-MM-DD}　（英語の場合）
        ```

  - 注意

      - 画面表示の多言語化に対応できる。

      - [XX]がNull（空値）の場合は、「巻 [XX]」の部分をまるごと表示しない。

      - 終了ページ（[EP]）がNull（空値）の場合は、「-」を表示しない。

      - 書誌情報プロパティの情報は、以下の表示順に従う。

          - 雑誌名は「雑誌名, 」で１つのみ表示する。表示する雑誌名は、「Web画面の表示言語＞英語＞アイテム登録時の１つ目の言語＞言語無しで登録した時の１つ目の値」の表示順に従って表示する。

      - 言語はアイテムリストには表示しない。
      - 【Administration > アイテムタイプ管理(ItemTypes) > メタデータ (Metadata) 画面】の言語のサブプロパティの"Show List"のチェックを非活性とする。

  - 【v2.1.0】Access Rightsの表示について
    - weko_search_ui/config.py: WEKO_SEARCH_FIX_ACCESSRIGHTS（既定 False）をTrueに設定している場合、Access Rights（jpcoar_mapping の accessRights.@value にマッピングされた項目）は以下の条件で表示される（レコード取得時に `weko_records.utils.update_embargo_rights` / `check_embargo_rights` で値を読み替える）
      - Access Rights:embargoed accessの場合（ファイルの accessrole と公開日（date[0].dateValue）で判定する）
        1. ファイルのアクセスにopen_restrictedが1つでも存在する場合、restricted accessで表示される
        2. 1を満たさず、アクセスがopen_dateで日付が未来のファイルが存在する場合、embargoed accessのまま表示される
        3. 1,2を満たさず、ファイルのアクセスにopen_loginが存在する場合、restricted accessで表示される
        4. ファイルが1件以上あり、すべてのファイルが「open_access」または「アクセスがopen_dateで日付が処理日以前」である場合、open accessで表示される（あわせて accessRights の URI も `ACCESS_RIGHT_TYPE_URI` の値に置き換える）
        5. 1~4を満たさない場合、embargoed accessのままとなる

2. Permalink欄の表示について

  - アイテム詳細画面にPermalinkをラベル無しで表示する。

  - DOI > CNRIハンドル > URI（https://FQDN/records/****）の優先順位で表示する。

  - 表示を切り替えるタイミングは、DOI付与申請を含むワークフローが完了したタイミングとする。

  - Yハンドルは表示しない。

3. アイテムの更新・削除操作

  - 登録者，またはリポジトリ管理者以上でログインしている場合、アイテムの「公開」または「非公開」を選択できる。

  - アイテムにDOIが付与されている場合、「公開」から「非公開」への変更を認めない。  
    　日本語：アイテムにDOIが付与されているため、アイテムを非公開にすることはできません。  
    　英語：You cannot keep an item private because it has a DOI.

  - 登録者，またはリポジトリ管理者以上でログインしている場合、アイテムの [編集] ボタンを表示する。ボタンを押下すると、ワークフロー画面に遷移する

  - 登録者，またはリポジトリ管理者以上でログインしている場合、アイテムの [削除] ボタンを表示する。ボタンを押下すると、該当アイテムを削除する

      - 過去バージョンがある場合は、最新バージョンに[削除]と[Delete this version]を表示する。過去バージョンの場合は、[Delete this version]ボタン及び[戻る]ボタンを表示する。

      - 最新バージョンの[Delete this version]ボタンが押下された場合は、最新バージョンを論理削除し、ひとつ前のバージョンを最新バージョンに変更する。その後、バージョン更新を行うと、論理削除された次バージョンとして作成する（論理削除されたバージョンは欠番となる）。

    - 以下はバージョン削除（`weko_records_ui.utils.delete_version`）の流れ：

    1. 該当のバージョンを論理削除する

       1. records_metadata にある当該バージョンの publish_status を -1（削除）に設定する

       2. ES にある当該バージョンの publish_status 情報を更新する

       3. 当該バージョンのフィードバックメール情報を削除する

       4. 当該バージョンの object_uuid に紐づく PID の状態を DELETED に変更する

       5. 当該バージョンのファイルのうち他のバージョンから参照されていないファイル実体を削除し、当該バージョンのバケットを削除済み（deleted）にする

    2. （1）でバージョンを論理削除した後、現時点の最新バージョンを取得する

    3. 削除されたバージョンが最新バージョンであった場合、（2）で取得したバージョンのデータをもとに、

       1. 親PIDのmetadata情報を更新する（インデックス情報は更新しない）

       2. 親PIDのフィードバックメール情報を更新する

       3. 親PIDの公開状態を（2）で取得したバージョンの公開状態（publish_status）に揃える（DBとES）

       4. 親PIDのアイテムリンクを更新し、外部システム連携（`call_external_system`）を呼び出す

       5. 【v2.1.0】（2）で取得したバージョンのインデックス情報を、親PIDのインデックス情報で更新する

    4. 編集用PIDが存在し、ワークフローのアクティビティで編集中でない場合（`is_workflow_activity_work` が偽）、（2）で取得したバージョンのデータをもとに、

       1. 編集用PIDのmetadata情報を更新する（インデックス情報は更新しない）

       2. 編集用PIDのフィードバックメール情報を更新する

       3. 編集用PIDの公開状態を（2）で取得したバージョンの公開状態に揃える（DBとES）

       4. 編集用PIDのアイテムリンクを更新する

    5. 削除されたバージョンを参照元とするアイテムリンク（item_reference）を削除する

       - 親PID：バージョンが付いていないPID、編集用PID：「.0」が付いているPID

  - アイテムにDOIが付与されている場合、アイテムの削除を認めない。  
    　日本語：アイテムにDOIが付与されているため、アイテムを削除することはできません。  
    　英語：The item cannot be deleted because it has a DOI.

  - DOI付与済アイテムについて、アイテムが直接紐づいているインデックスとその上位のインデックスについて、１つでも非表示の設定のものがある場合、アイテムの非公開はできない。  
    　日本語：アイテムにDOIが付与されているため、アイテムを非公開にすることはできません。  
    　英語：You cannot keep an item private because it has a DOI.

  - DOI付与済アイテムの登録・更新時、アイテムが直接紐づいているインデックスとその上位のインデックスについて、全てのインデックス状態が「公開」かつハーベスト公開が「公開」であるインデックスとリンクしていない場合は登録・更新はできない。また、DOI付与済アイテムを公開日が未来のインデックスのみに紐づけることはできない。  
    　日本語：アイテムにDOIが付与されているため、インデックス状態が「公開」かつハーベスト公開が「公開」のインデックスに関連付けが必要です。  
    　英語：Since the item has a DOI, it must be associated with an index whose index status is "Public" and whose Harvest Publishing is "Public".

  - 新規にDOIを付与する際、アイテムが直接紐づいているインデックスとその上位のインデックスについて、全てのインデックス状態が「公開」かつハーベスト公開が「公開」であるインデックスとリンクしていない場合 は登録・更新はできない。また、「公開」であっても、公開日が未来のインデックスのみに紐づくアイテムにはDOI付与はできない

  - 編集ボタンの二重押し抑制する。また、複数人の同時編集が発生しないよう、Redisの「pid_{}_will_be_edit」で管理する。

4. その他

  - アイテム詳細画面を印刷時、画面上に表示されていない文字列(URL)は印刷をしない。

  - Google Scholar meta tagについて

      - Google Scholar の実装にはGoogle Scholar meta tagが必要である。meta tag はOAI-PMHのXML出力と同じ機能を用いて出力される。

      - そのため、OAI-PMH出力をしなければ、Google Scholar meta tagは出力されない。OAI-PMH出力時に、メタデータをXMLに出力すると、該当の情報もGoogle Scholarのmeta tagに出力される。

## 関連モジュール

  - weko_records_ui
  - weko_deposit
  - invenio_records_ui（ルーティング）
  - weko_itemtypes_ui

## 処理概要

1. 設定

  - 作成者のプロパティーキー

      - パス： <https://github.com/RCOSDP/weko/blob/release_v2.1.0/modules/weko-deposit/weko_deposit/config.py#L165-L190>

      - 設定キー：WEKO_DEPOSIT_SYS_CREATOR_KEY

      - 現在の設定値：

        ```
        WEKO_DEPOSIT_SYS_CREATOR_KEY = {
            'creator_type': 'creatorType',
            'creator_names': 'creatorNames',
            'creator_name': 'creatorName',
            'creator_name_type': 'creatorNameType',
            'creator_lang': 'creatorNameLang',
            'family_names': 'familyNames',
            'family_name': 'familyName',
            'family_lang': 'familyNameLang',
            'given_names': 'givenNames',
            'given_name': 'givenName',
            'given_lang': 'givenNameLang',
            'alternative_names': 'creatorAlternatives',
            'alternative_name': 'creatorAlternative',
            'alternative_lang': 'creatorAlternativeLang',
            'identifiers': 'nameIdentifiers',
            'creator_mails': 'creatorMails',
            'affiliation_name_identifier_scheme': 'affiliationNameIdentifierScheme',
            'affiliation_names': 'affiliationNames',
            'affiliation_name': 'affiliationName',
            'affiliation_lang': 'affiliationNameLang',
            'affiliationNameIdentifiers': 'affiliationNameIdentifiers',
            'affiliation_name_identifier': 'affiliationNameIdentifier',
            'affiliation_name_identifier_URI': 'affiliationNameIdentifierURI',
            'creatorAffiliations': 'creatorAffiliations',
        }
        ```

  - 書誌情報のプロパティーキー

      - パス： <https://github.com/RCOSDP/weko/blob/release_v2.1.0/modules/weko-deposit/weko_deposit/config.py#L227-L235>

      - 設定キー：WEKO_DEPOSIT_BIBLIOGRAPHIC_INFO_SYS_KEY

      - 現在の設定値：

        ```
        WEKO_DEPOSIT_BIBLIOGRAPHIC_INFO_SYS_KEY = [
            'bibliographic_titles',
            'bibliographicPageEnd',
            'bibliographicIssueNumber',
            'bibliographicPageStart',
            'bibliographicVolumeNumber',
            'bibliographicNumberOfPages',
            'bibliographicIssueDates'
        ]
        ```

  - 書誌情報に対して実装に使用するキーを設定

      - パス：<https://github.com/RCOSDP/weko/blob/release_v2.1.0/modules/weko-deposit/weko_deposit/config.py#L193-L199>

      - 設定キー：WEKO_DEPOSIT_BIBLIOGRAPHIC_INFO_KEY

      - 現在の設定値：

        ```
        WEKO_DEPOSIT_BIBLIOGRAPHIC_INFO_KEY = [
            'bibliographicVolumeNumber',
            'bibliographicIssueNumber',
            'p.',
            'bibliographicNumberOfPages',
            'bibliographicIssueDates'
        ]
        ```

  - 書誌情報にて、上記のキーに応じてUIに表示するテキストを設定

      - パス：<https://github.com/RCOSDP/weko/blob/release_v2.1.0/modules/weko-deposit/weko_deposit/config.py#L202-L223>

      - 設定キー：WEKO_DEPOSIT_BIBLIOGRAPHIC_TRANSLATIONS

      - 現在の設定値：

        ```
        WEKO_DEPOSIT_BIBLIOGRAPHIC_TRANSLATIONS = {
            'bibliographicVolumeNumber': {
                "en": "Volume",
                "ja": "巻"
            },
            'bibliographicIssueNumber': {
                "en": "Issue",
                "ja": "号"
            },
            'p.': {
                "en": "p.",
                "ja": "p."
            },
            'bibliographicNumberOfPages': {
                "en": "Number of Pages",
                "ja": "ページ数"
            },
            'bibliographicIssueDates': {
                "en": "Issued Date",
                "ja": "発行年"
            }
        }
        ```

2. 実装方法

  - モジュール：

      - weko-deposit：アイテムのメタデータを取得、処理するモジュールである。

      - weko-records-ui：アイテムのメタデータを表示するモジュールである。

  - アイテムのメタデータ表示

      - データベースから該当アイテムのメタデータを取得する。

      - 該当アイテムタイプに「非表示」と設定された属性を非表示とする。

      - 特別なプロパティー（作成者、書誌情報）があるかどうか、チェックする。

          - 書誌情報に対して、一つのサブアイテムキーが「WEKO_DEPOSIT_BIBLIOGRAPHIC_INFO_SYS_KEY」一覧に属される場合、「書誌情報」とする。  
            表示言語を取得、該当するラベルを取得、以下のテンプレートで表示する。  
            テンプレート：  
            <https://github.com/RCOSDP/weko/blob/release_v2.1.0/modules/weko-records-ui/weko_records_ui/templates/weko_records_ui/output_bibliographic_information_detail.html>

          - 作成者に対して、プロパティー情報に「attribute_type = creator」が保存する場合、「作成者」とする。  
            表示言語を取得、該当するラベルを取得、以下のテンプレートで表示する。  
            テンプレート：  
            <https://github.com/RCOSDP/weko/blob/release_v2.1.0/modules/weko-records-ui/weko_records_ui/templates/weko_records_ui/creator_detail_template.html>

          - 残りプロパティーに対して表示言語を取得、該当するラベルを取得、以下のテンプレートで表示する。  
            テンプレート：  
            <https://github.com/RCOSDP/weko/blob/release_v2.1.0/modules/weko-records-ui/weko_records_ui/templates/weko_records_ui/output_detail_data.html>

【補足】

  - 以下のサムネイル画像の情報がアイテム詳細画面に表示されている。  
    ・サムネイル画像名  
    ・サムネイル画像

      - サムネイル画像の表示サイズについて、横幅の最大値はデフォルトで「100px」としている。

      - アップロードされているサムネイル画像の横幅が「100px」を超える場合、横幅を「100px」に自動調整し、あわせて縦の長さも元の画像の比率にあわせて自動調整される。

      - なお、横幅の最大値の設定はコンフィグで設定可能：  
        <https://github.com/RCOSDP/weko/blob/release_v2.1.0/modules/weko-records-ui/weko_records_ui/config.py>  
        「WEKO_RECORDS_UI_DEFAULT_MAX_WIDTH_THUMBNAIL = 100」

## 実装補足（v2.0.2 実装との突き合わせ）

- 画面/ハンドラ：`weko_records_ui.views.default_view_method`。config `WEKO_DEPOSIT_SYS_CREATOR_KEY`（v2.0.2 で `creator_type`/`creator_name_type` 追加）、`WEKO_RECORDS_UI_DEFAULT_MAX_WIDTH_THUMBNAIL`（100）。編集ロックは Redis `pid_{}_will_be_edit`（`weko_items_ui.utils.lock_item_will_be_edit`）。
- 詳細表示は weko-records-ui（＋ weko-deposit、ルーティングは invenio-records-ui）が担う。

> 実装補足（v2.1.0）：
> - 【v2.1.0】アイテム詳細画面からの削除・バージョン削除（`/records/soft_delete/<recid>`、バージョン削除は recid に `del_ver_` 接頭辞）、復元（`/records/restore/<recid>`）、`/get_uri`、`/records/copy_bucket`・`/records/get_file_place`・`/records/replace_file` は `login_required` に加えて `weko_records_ui.permissions.record_edit_permission_required` で認可する。判定は `check_created_id`（作成者・所有者・共有者（代理投稿 `WEKO_ITEMS_UI_PROXY_POSTING` 有効時は共有者全員、無効時は最後の共有者）・当該レコードのインデックスを管轄するコミュニティのコミュニティ管理者（`has_comadmin_permission`）・`WEKO_PERMISSION_SUPER_ROLE_USER` のロール）で、権限が無い場合は 403、recid が特定できない場合は 400、未ログインは 401 を返す（issue62569）。
> - 【v2.1.0】画面の［削除］ボタンは `POST /items/prepare_delete_item`（`weko_items_ui.views.prepare_delete_item`）から `soft_delete(del_value)` を位置引数で直接呼ぶため、デコレータは位置引数からも recid を解決する（issue62807。修正前は一律 400 となり削除できなかった）。
> - 【v2.1.0】性能対策：`default_view_method` で Google Scholar / Google Dataset メタタグ生成用に組み立てる JPCOAR の OAI-PMH XML を、キャッシュ（キー `record_jpcoar_xml_<OAI ID>_<revision_id>`、有効期限 config `WEKO_RECORDS_UI_GOOGLE_XML_CACHE_TTL`（既定 300 秒））に保持する。アイテム編集で revision が変わると別キーになるため即時に反映される。また、パンくず（インデックスパス名）と所属コミュニティの算出で `Indexes.get_index` の結果をリクエスト内で再利用する。

## 更新履歴

| 日付 | GitHubコミットID | 更新内容 |
| --- | --- | --- |
| 2023/08/31 | 353ba1deb094af5056a58bb40f07596b8e95a562 | 初版作成 |
| 2024/07/1 | 7733de131da9ad59ab591b2df1c70ddefcfcad98 | v1.0.7対応 |
| 2026/10/05 | 508030789 | release_v2.1.0突合：Access Rights 読み替え条件の訂正、バージョン削除の流れを `delete_version` 準拠に訂正、削除・復元等の認可（`record_edit_permission_required`、issue62569/62807）と詳細画面の性能キャッシュを実装補足に追記 |
| （リリース日） | - | アイテム詳細画面のラベルの表示（「公開日」の既定のラベル）を追記 |
