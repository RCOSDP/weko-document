# コミュニティ
## 目的・用途

本機能は、コミュニティの作成、編集、詳細情報及び一覧の閲覧の為の機能である。

## 利用方法

【Administration>コミュニティ管理(Communities)>コミュニティ(Community)】画面にて操作を行う

## 利用可能なロール

|  ロール  | システム管理者 | リポジトリ管理者 | コミュニティ管理者 | 登録ユーザー | 一般ユーザー | ゲスト(未ログイン) |
| -------- | :------------: | :--------------: | :----------------: | :----------: | :----------: | :----------------: |
| 利用可否 |       〇       |        〇        |         〇         |      ×      |      ×      |        ×          |

## 機能内容

【コミュニティ（Community）画面】には以下のタブが表示される

- 一覧（List）
- 作成（Create）
- サブリポジトリ管理者の場合は非表示
- 編集（Edit）
    - 一覧（List）タブ選択中は非表示
    - 一覧（List）タブの操作によって表示される
    - 編集（Edit）タブまたは詳細（Details）タブ選択中に表示
- 詳細（Details）
    - 一覧（List）タブ選択中は非表示
    - 一覧（List）タブの操作によって表示される
    - 編集（Edit）タブまたは詳細（Details）タブ選択中に表示

### 一覧（List）タブ

一覧（List）タブにて現在登録されているコミュニティを表示する
  - サブリポジトリ管理者の場合は、管理対象のサブリポジトリのみが一覧に表示される。
  - コミュニティが登録されていない場合、登録されたアイテムがない旨のメッセージが一覧に表示される  
  メッセージ：  
  日本語：「表にはアイテムがありません。」  
  英語：「There are no items in the table.」
  - 表示項目は以下の通りである
      - アクション  
      - システム管理者、リポジトリ管理者の場合は、目アイコン、鉛筆アイコン及びゴミ箱アイコンである
      - サブリポジトリ管理者の場合は、目アイコン及び鉛筆アイコンである
      - 「Id」  
      設定されたコミュニティIdである
      - 「Title」  
      設定されたコミュニティタイトルである
      - 「Owner.Name」  
      【v2.2.0以降】指定された所有者のロールを表示する。GakuNin mAP 由来のロール名は表示用名称に変換される（`sysadm_group`＝`jc_roles_sysadm`→`WEKO_ADMIN_PERMISSION_ROLE_SYSTEM`（System Administrator）、`<prefix>_<FQDN>_<role_keyword>_<radm/cadm/cont>`→`role_mapping` の表示名）。変換は WEKO_ACCOUNTS_GAKUNIN_GROUP_PATTERN_DICT と WEKO_ACCOUNTS_IDP_ENTITY_ID の両方が設定されている場合のみ行われる。変換は `Community.owner_display` による。
      - 「Index」  
      選択されたコミュニティを設定しているインデックス名である
      - 「Deleted At」
      - 「Last Record Accepted」
      - 「Ranking」  
      ユーザ画面にてRanking順で表示する際は、ここで設定した値の降順となる
      - 「Fixed Points」  
      設定された固定点である
  - 検索テキストボックスでコミュニティを検索する
      - プレースホルダー：「Search: id, title, description」
      - 任意テキストを入力し、キーボードでの「Enter」を押すと、Id、タイトル、説明での検索を行う
      - テキストボックスの右端での「X」ボタンを押すと、検索条件がクリアーされる
  - コミュニティ行にて目アイコンを押すと、該当コミュニティの詳細情報を「詳細」（Details）タブに表示する
      - 表示項目は以下の通りである
          - 「Owner」
          - 「Index」
          - 「Group」
          - 「Created」
          - 「Updated」
          - 「Title」
          - 「Description」
          - 「Page」
          - 「Curation Policy」
          - 「Content Policy」
          - 「Community Header」
          - 「Community Footer」
          - 「Last Record Accepted」
          - 「Logo Ext」
          - 「Ranking」
          - 「Fixed Points」
          - 「Deleted At」
          - 「Inclusion Requests」
          - 「Featuredcommunity」
  - コミュニティ行にて鉛筆アイコンを押すと、該当コミュニティを「編集」（Edit）タブに表示し、コミュニティの情報が編集できる

### 作成（Create）タブ
- 「作成」（Create）ボタンを押すと、コミュニティの作成画面に移動する
    - 入力項目は以下の通りである
        - 「Id」テキストボックス
            - コミュニティIdを入力する。必須項目である。最大文字数は100文字とする。
            - 入力可能な形式はアルファベットの小文字、「-」、 「_」、数字となる
            - 最初の1文字には数字を使うことはできない
            - 最初の1文字に「-」を使うことができるが、その直後に数字を使うことはできない
            - アルファベットの大文字が入力された場合、作成時に小文字に直す。
            - 入力不可な形式を入力する場合、エラーメッセージを「Id」テキストボックスの直下に表示する
                - 最初の1文字についてのエラーメッセージ：「The first character cannot be a number or special character. It should be an alphabet character, "-" or "_"」
                - 2文字目以降についてのエラーメッセージ：「Don't use space or special character except `-` and `_`.」
            - 最初の文字が「-」+数字だった場合のエラーメッセージ：「Cannot set negative number to ID.」
            - Idに入力したものがが既に存在している場合、作成時エラーメッセージ「Id」テキストボックスの直下に表示する。  
            エラーメッセージ：「既に存在しています。」
        - 「Owner」プルダウン
            - 所有者のロールを選択する。必須項目である。デフォルトは1番目の項目とする
            - 【v2.0.0】「Owner」プルダウンの選択肢は、`accounts_role` のレコードの一覧である（mAPロールグループを除く絞り込みは無い）
            - 【v2.2.0以降】「Owner」プルダウンの選択肢は、`accounts_role` のレコードのうち、mAPロールグループ（`weko_accounts.api.map_role_condition`：`sysadm_group` と一致、または `<prefix>_<FQDN>_<role_keyword>_` で始まる名前。FQDN は WEKO_ACCOUNTS_IDP_ENTITY_ID から生成）を除いた一覧である
            - 表示形式は以下の通りである  
            ロール - ロール説明(description)
        - 「Index」プルダウン
            - コミュニティを設定するインデックスを選択する。必須項目である。デフォルトは1番目の項目とする
            - 「Index」プルダウンの選択肢は自身の関連しているコミュニティに限定されたインデックス一覧である
            - 各インデックスの表示形式は以下の通りである  
            Index&lt;id=インデックスId, index_name=インデックス名&gt;
        - 「Group」プルダウン
            - コミュニティを設定するグループを選択する。
            - 【v2.0.0】「Group」プルダウンの選択肢は、名前に `_groups_` を含むロールの一覧である。
            - 【v2.2.0以降】「Group」プルダウンの選択肢は、mAPユーザー定義グループの一覧である（`weko_accounts.api.map_group_condition`：`<prefix>_<FQDN>_<group_keyword>_` で始まる名前。既定値では `jc_<FQDN>_gr_`）。WEKO_ACCOUNTS_GAKUNIN_GROUP_PATTERN_DICT または WEKO_ACCOUNTS_IDP_ENTITY_ID が未設定の場合は選択肢が空になる。
            - 表示形式は以下の通りである  
                ロール - ロール説明(description)
            - 「Title」テキストボックス  
            コミュニティのタイトルを入力する。最大文字数は255文字とする。
            - 「Login Menu Enabled」ラジオボタン  
                コミュニティ画面上でのログインメニューの利用可否を設定する。  
                Disabledでメニュー非表示。Enabledでメニュー表示。  
                初期値はDisabled。  
            - 「Thumbnail」ファイルフィールド  
                コミュニティのサムネイル画像を登録する。  
                設定可能なファイル拡張子はPNG、JPG、JPEG。  
            - 「Catalog」  
                JPCOARスキーマ2.0の"カタログ"スキーマのうち、下記に当たる情報を設定可能にする。  
                ・提供機関  
                ・識別子  
                ・主題  
                ・ライセンス  
                ・権利情報  
                ・アクセス権  
                各項目は"カタログ"プロパティと同期する。  
                コミュニティの検索時、カタログ情報でも検索可能にする。  
                また、コミュニティ検索結果の表示時、"主題"と"提供機関"を各コミュニティの情報として表示する。  
            - 「Description」テキストボックス  
            説明を入力する
            - 「Page」テキストボックス  
            ページ数を入力する
            - 「Curation Policy」テキストボックス  
            ポリシーを入力する
            - 「Ranking」テキストボックス  
            ランキングの表示件数を入力する。デフォルトの値は「0」とする  
            数字のみ入力可能である。
                - 全角数字を入れた場合、作成時に半角になる。
                - 数字以外を入れて、作成した場合、作成時エラーメッセージを「Ranking」テキストボックスの下に表示する。  
                エラーメッセージ：無効な整数です。
            - 「Fixed Points」テキストボックス  
            固定点を入力する。デフォルトの値は「0」とする  
            数字のみ入力可能である。
                - 全角数字を入れた場合、作成時に半角になる。
                - 数字以外を入れて、作成した場合、作成時エラーメッセージを「Ranking」テキストボックスの下に表示する。  
                エラーメッセージ：無効な整数です。
    - ［保存（Save）］ボタンを押すと、設定されたコミュニティの内容をコミュニティ一覧に追加させ、メッセージをコミュニティ一覧に表示させる  
    メッセージ：  
    　日本語：「レコードが正常に作成されました。」  
    　英語：「Record was successfully created.」
    - ［保存してもう一つ追加（Save and Add Another）］ボタンを押すと、設定されたコミュニティの内容をコミュニティ一覧に追加させ、他のコミュニティを追加設定可能とする。メッセージを画面上部に表示させる  
    メッセージ：  
    　日本語：「レコードが正常に作成されました。」  
    　英語：「Record was successfully created.」
    - ［保存して編集を続ける（Save and Continute Editing）］ボタンを押すと、設定されたコミュニティの内容をコミュニティ一覧に追加させ、該当コミュニティの編集を続けることを可能とする。メッセージを画面上部に表示させる  
    メッセージ：  
    　日本語：「レコードが正常に作成されました。」  
    　英語：「Record was successfully created.」
    - ［キャンセル（Cancel）］ボタンを押すと、設定されたコミュニティ内容をロール一覧に追加せず、「一覧」（List）タブに戻る

- コミュニティ作成時のページ追加
  - コミュニティを新規作成した際に、ページレイアウト機能から作成できるコミュニティ配下のページが  
    自動で作成される。  
    ページレイアウト（Page Layout）画面】の詳細は[ADMIN-4-2: ページレイアウト](ADMIN_4_2.md)を参照  
    作成されるページは以下の通り。  
      - Title：About、 URL：/c/{community_id}/page/about  
      - Title：Editorial board、 URL：/c/{community_id}/page/eb  
      - Title：OA Policy、 URL：/c/{community_id}/page/oapolicy  
        ※作成されるページの内容編集、メニューへの配置等はユーザーが行う。

## 関連モジュール
-  invenio_communities

## 関連テーブル
- communities_community

## 処理概要

本画面は、flaskのModelViewでcommunities_communityテーブルのメンテナンスを行う機能である
本画面を操作すると、ModelView を継承するinvenio_communities.admin. CommunityModelViewクラスのメソッドが呼び出される

【v2.0.6】一覧（List）・編集（Edit）・詳細・削除で扱うコミュニティは、操作するユーザが管理するコミュニティだけに絞り込む（weko_index_tree.scope.managed_scope）。ロールの id の最小値と設定値（COMMUNITIES_LIMITED_ROLE_ACCESS_PERMIT）を比べる判定は無くなった（v2.0.6 では設定キーは残るが使われない。【v2.2.0以降】設定キーも無くなった）。

  - システム管理者・リポジトリ管理者（WEKO_PERMISSION_SUPER_ROLE_USER のロール）は全てのコミュニティを扱える
  - コミュニティ管理者（WEKO_PERMISSION_ROLE_COMMUNITY のロール）は、削除されていないコミュニティのうち、id_role（Owner）または group_id（Group）が自分のロールの id に含まれるものだけを扱える
  - それ以外のユーザは何も扱えない

一覧（List）タブ表示時に、index_viewメソッド（WEKOソースでオーバーライドされていない）が呼び出される

  - この中で呼び出されるget_queryメソッドとget_count_queryメソッドで、上記の管理するコミュニティだけに絞り込む（managed_scope().filter_communities）

  - get_oneメソッドは、管理しないコミュニティの id を存在しないもの（None）として扱う（編集・詳細・削除の画面）

  - 作成（Create）できるのはシステム管理者・リポジトリ管理者だけ（can_create が managed_scope().is_all）

作成（Create）タブ表示時に、create_viewメソッドが呼び出される

編集（Edit）タブ表示時に、edit_viewメソッドが呼び出される

作成（Create）・編集（Edit）で［保存（Save）］ボタンを押すと、`validate_community_id`メソッド（内部で`_validate_input_id`）でidのバリデーションチェックを行う。id_userカラムは作成時のみ操作ユーザのidで設定し、編集保存時は書き換えない

  - idのバリデーションチェックは作成・編集の両方の保存時に実行される。なお、編集（Edit）タブでの保存時はidを編集できない


## 実装補足（v2.0.2 実装との突き合わせ）

- 画面/ハンドラ：`invenio_communities.admin.CommunityModelView`（テーブル `communities_community`）。`create_view`（`/new/`）/ `edit_view`（`/edit/<id>/`）/ `get_json_schema` / `get_schema_form` を上書き。作成可否は `min(role_ids) <= COMMUNITIES_LIMITED_ROLE_ACCESS_PERMIT`（=2、System/Repository）。一覧絞り込みは `get_query`（super-role は全件、他は `role_query_cond`）。【v2.0.6】作成可否・一覧の絞り込みは `managed_scope`（`weko_index_tree.scope`）に変わり、`COMMUNITIES_LIMITED_ROLE_ACCESS_PERMIT` は使われなくなった（本文を参照）。
- 補足：ID 等のバリデーション（`validate_community_id` / `_validate_input_id`）は作成・編集の両方で実行される。`id_user` は作成時のみ設定され、編集保存では書き換えない。Catalog 入力は `/admin/community/jsonschema`・`/schemaform`（`item_type_property` id=1057）から取得。CNRI 有効時はハンドル登録を行う。
- 【v2.0.0】Owner 表示・選択肢：一覧/詳細の owner 表示はロール名のままで、表示名への変換は無い（`edit_view` の `form.owner.data` は `model.owner`）。「Owner」プルダウンに mAPロールグループを除く絞り込みは無く、「Group」プルダウン（`CommunityModelView.form_args['group']` の `query_factory`）は名前に `_groups_` を含むロールで絞り込む。
- 【v2.2.0以降】Owner 表示・選択肢：一覧/詳細の owner 表示は `Community.owner_display`（`invenio_communities.models`）を使用し、`is_map_sysadm_role` に一致するロール名→`WEKO_ADMIN_PERMISSION_ROLE_SYSTEM`、`<prefix>_<FQDN>_<role_keyword>_<suffix>` と完全一致するロール名は `role_mapping`（`radm`/`cadm`/`cont`）で表示名へ変換する（`column_formatters`、`edit_view` の `form.owner.data`）。「Owner」プルダウン（`CommunityModelView.form_args['owner']` の `query_factory`）は `not_(map_role_condition())`、「Group」プルダウンは `map_group_condition()` で絞り込む（#1891 で map conditions に統一。従来の `_groups_` を含む名前による判定は廃止）。いずれも `WEKO_ACCOUNTS_GAKUNIN_GROUP_PATTERN_DICT`（`group_keyword` 既定 `gr` を追加）と `WEKO_ACCOUNTS_IDP_ENTITY_ID` 由来で、どちらかが未設定なら mAP 判定は常に偽。

## 更新履歴

| 日付       | GitHubコミットID                           | 更新内容                                        |
| ---------- | ------------------------------------------ | ----------------------------------------------- |
| 2023/08/31 | 353ba1deb094af5056a58bb40f07596b8e95a562   | 初版作成                                        |
| 2025/01/23 | 1601602fe7ad9e606569f9e67c0b20654c82761d   | サブリポジトリ対応                              |
| 2026/07/17 |                                            | v2.1.0差分反映：Owner表示名変換（owner_display）・OwnerプルダウンからのmAPロール除外を追記 |
| 2026/10/05 | 508030789 | release_v2.1.0突合：Owner/Group プルダウンと Owner 表示名変換の mAP 判定を map conditions（#1891）準拠に修正 |
| 2026/10/26 |  | 用語集（ロールとグループ）に合わせて mAPグループ関連の表記を統一 |
