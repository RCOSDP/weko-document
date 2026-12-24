# Shibboleth

## 目的・用途

本画面の機能は以下の通りである。<br>

  ・システム利用者がログインする際のシボレスユーザーの許可／拒否を設定

  ・システム利用者のデフォルトロールの設定

  ・Shibboleth 属性と WEKO3 属性値のマッピング操作

  ・ブロックユーザーの管理

## 利用方法

【Administration > 設定（Setting） > Shibboleth画面】にて操作を行う。

## 利用可能なロール

| ロール | システム管理者 | リポジトリ管理者 | コミュニティ管理者 | 登録ユーザー | 一般ユーザー | ゲスト(未ログイン) |
| --- | --- | --- | --- | --- | --- | --- |
| 利用可否 | ○ | ○ |  |  |  |  |

## 画面説明
      - 図 1 管理画面：Shibboleth<br>
        <img src="../media/media/image20.png">

| No | 項目名 | 表示 | 形式 | I/O | データ取得元API | 備考 |
| --- | --- | --- | --- | --- | --- | --- |
| ① | Shibboleth有効化 | Shibbolethを有効にする | ラジオボタン | N/A |  | Shibboleth認証によるログインを有効化する。 |
| ② | Shibboleth無効化 | Shibbolethを無効にする | ラジオボタン | N/A |  | Shibboleth認証によるログインを無効化する。 |
| ③ | [学認IdP]経由ログイン<br />デフォルトロール設定 | [ System Administrator, Repository Administrator, Contributor, Community Administrator, （ロール無）] | リストボックス | N/A |  | [学認IdP]経由でログインしたユーザーのデフォルトロールを設定する。 |
| ④ | [機関外のOrthros]経由ログイン<br />デフォルトロール設定 | [ System Administrator, Repository Administrator, Contributor, Community Administrator, （ロール無）] | リストボックス | N/A |  | [機関外のOrthros]経由でログインしたユーザーのデフォルトロールを設定する。 |
| ⑤ | [上記以外のIdP]経由ログイン<br />デフォルトロール設定 | [ System Administrator, Repository Administrator, Contributor, Community Administrator, （ロール無）] | リストボックス | N/A |  | [学認IdP]、[Orthros]以外の方法でログインしたユーザーのデフォルトロールを設定する。 |
| ⑥ | shib_eppn<br />属性マッピング | ['mail', 'sn', 'o', 'ou', 'givenName', 'displayName', 'eduPersonAffiliation', 'eduPersonPrincipalName', 'eduPersonEntitlement', 'eduPersonScopedAffiliation', 'eduPersonTargetedID', 'eduPersonAssurance', 'eduPersonUniqueId', 'eduPersonOrcid'] | リストボックス | N/A |  | 初期値は'eduPersonPrincipalName' |
| ⑦ | shib_role_authority_name<br />属性マッピング | ['mail', 'sn', 'o', 'ou', 'givenName', 'displayName', 'eduPersonAffiliation', 'eduPersonPrincipalName', 'eduPersonEntitlement', 'eduPersonScopedAffiliation', 'eduPersonTargetedID', 'eduPersonAssurance', 'eduPersonUniqueId', 'eduPersonOrcid'] | リストボックス | N/A |  | 初期値は'eduPersonAffiliation' |
| ⑧ | shib_mail<br />属性マッピング | ['mail', 'sn', 'o', 'ou', 'givenName', 'displayName', 'eduPersonAffiliation', 'eduPersonPrincipalName', 'eduPersonEntitlement', 'eduPersonScopedAffiliation', 'eduPersonTargetedID', 'eduPersonAssurance', 'eduPersonUniqueId', 'eduPersonOrcid'] | リストボックス | N/A |  | 初期値は'mail' |
| ⑨ | shib_user_name<br />属性マッピング | ['mail', 'sn', 'o', 'ou', 'givenName', 'displayName', 'eduPersonAffiliation', 'eduPersonPrincipalName', 'eduPersonEntitlement', 'eduPersonScopedAffiliation', 'eduPersonTargetedID', 'eduPersonAssurance', 'eduPersonUniqueId', 'eduPersonOrcid'] | リストボックス | N/A |  | 初期値は'displayName' |
| ⑩ | ブロックユーザー<br />ePPN入力欄 |  | テキストボックス | N/A |  | アカウント作成前にブロックしたい新規ユーザーのePPNを入力する。<br />ワイルドカードでの指定も可能。 |
| ⑪ | ブロックユーザー<br />追加ボタン | 追加 | ボタン | N/A |  | ⑩で入力したePPNを⑫ブロックユーザー一覧に登録する。 |
| ⑫ | 登録済み<br />ブロックユーザー一覧 |  | セレクトボックス | N/A |  | 登録済みのブロックユーザー一覧。 |
| ⑬ | 登録済み<br />ブロックユーザー削除ボタン | 削除 | ボタン | N/A |  | ⑫のリストから選択したユーザーを一覧から削除できる。 |
| ⑭ | 保存ボタン | 保存 | ボタン | O |  | 設定画面での変更内容を保存する。 |

### シボレスユーザーの許可拒否を設定

## 機能内容

      - 画面には以下のラジオボタンがあり、現在の許可/拒否設定を反映して表示される。<br>

        図 2<br>
        <img src="../media/media/image21.png">

          - 「Shibbolethを有効にする」(Enable Shibboleth Authentication)

              - シボレスユーザーを許可とし、「Shibboleth User」ボタンをログイン画面に表示させる。

          - 「Shibbolethを無効にする」（Disable Shibboleth Authentication）

              - シボレスユーザーを拒否とし、「Shibboleth User」ボタンをログイン画面に表示させない。

      - ［保存（Save）］ボタンを押すと、設定内容を保存し、以下のメッセージを画面上部に表示する。  
        JP：「Shibboleth設定を更新しました」  
        EN：「Updated Shibboleth settings」
## 関連モジュール

      - weko_accounts

## 処理概要

      - 画面表示時に、weko_accounts.admin.ShibSettingView.index 関数を GET で呼び出して、AdminSettings（name=shib_login_enable）から Shibbolethの許可設定を読み込む（weko_accounts.shib_settings.saved_login_flag）。<br>
      【v2.0.6】AdminSettings にレコードがある場合は、その値が設定であり、設定ファイルの値は使わない。レコードがない場合だけ、instance.cfg または weko-accounts の以下のコンフィグを使う（両方で設定されている場合、instance.cfgの設定が優先される）。レコードの値が真偽値として読めない場合は無効として扱う。

          - パス（instance.cfg）：  
            <https://github.com/RCOSDP/weko/blob/release_v2.1.0/scripts/instance.cfg#L579>

          - パス（config.py）：  
            <https://github.com/RCOSDP/weko/blob/release_v2.1.0/modules/weko-accounts/weko_accounts/config.py#L29>

          - 設定キー：WEKO_ACCOUNTS_SHIB_LOGIN_ENABLED

      - ［保存（Save）］ボタンを押すと、weko_accounts.admin.ShibSettingView.index関数をPOSTで呼び出して、Shibbolethの有効/無効設定を AdminSettings（name=shib_login_enable、{"shib_flg": bool}）に保存する。

      - 【v2.0.6】ログイン画面・学認ログインの処理は、その都度 AdminSettings の値を読む（weko_accounts.shib_settings.is_shib_login_enabled）。保存した値で in-memory config（WEKO_ACCOUNTS_SHIB_LOGIN_ENABLED）を書き換えることはしない。WEKO_PUBLIC_ONLY_MODE が True の場合は、保存した値によらず無効とする。

### デフォルトロールの設定

## 機能内容

      - [既定のロール]ではシステム利用者のデフォルトロールを設定することができる。<br>

        図 3<br>
        <img src="../media/media/image22.png">

      - 候補として選択できるロールは以下の 5 種類

          - System Administrator(システム管理者)

          - Repository Administrator(リポジトリ管理者)

          - Community Administrator(コミュニティ管理者)

          - Contributor(登録ユーザー)

          - ロール無(一般ユーザー)

      - システム利用者は以下のように分類されており、それぞれのデフォルトロールを変更することができる。

          - [学認 IdP]

              - 学認 IdP からログインしたシステム利用者のデフォルトロールを設定できる。

                初期値は「Contributor(登録ユーザー)」

          - [機関外の Orthros]

              - 機関外の Orthros からログインしたシステム利用者のデフォルトロールを設定できる。

                初期値は「ロール無(一般ユーザー)」（【v2.0.6】。それまでは「Community Administrator(コミュニティ管理者)」）

                ※[機関内の Orthros]からログインしたシステム利用者には「Repository Administrator(リポジトリ管理者)」が付与される。

                [機関内の Orthros]は設定画面からは変更しない。

          - [上記以外の IdP]

              - 上記以外の IdP からログインしたシステム利用者のデフォルトロールを設定できる。

                初期値は「ロール無(一般ユーザー)」

          - ※(補足)「機関内外」の判定方法

              - 機関内外の判定は GakuNinmAP から取得できる[o]属性('organizationName')で判定する。

                取得した[o]属性が[機関の'organizationName']と一致したら[機関内]と判定することができる。

      - ［保存（Save）］ボタンを押すと、設定内容を保存し、以下のメッセージを画面上部に表示する。

        (例：学認 IdP のロールを更新した場合)  
        JP：「学認 IdP のロール設定を更新しました」  
        EN：「Gakunin Role was updated.」

## 関連モジュール

      - weko_accounts

## 処理概要

      - 【v2.0.6】デフォルトロールは AdminSettings（name=default_role_settings）のレコードがある場合はその値を使い、設定ファイルの値は使わない。レコードがない場合だけ設定ファイルの値を使う（weko_accounts.shib_settings.default_role）。レコードの値が使えない（空・null・キーがない・型が違う）場合は、設定ファイルの値に戻さず、デフォルトロールを付与しない。

      - 【v2.0.6】起動後の最初のリクエストで、weko_accounts.views._adjust_shib_admin_DB 関数が、admin_settings テーブルにないレコード（blocked_user_settings・shib_login_enable・default_role_settings・attribute_mapping）だけを設定ファイルの内容で作成する。既にあるレコードは書き換えない。WEKO_PUBLIC_ONLY_MODE が True の場合、shib_login_enable は作らない。

      - 【v2.0.6】初期投入（scripts/populate-instance.sh、postgresql/ddl/W2025-29.sql）では shib_login_enable・default_role_settings・attribute_mapping のレコードを作らない（レコードがない間は設定ファイルの値を使う）。

          - パス（config.py）：  
            <https://github.com/RCOSDP/weko/blob/release_v2.1.0/modules/weko-accounts/weko_accounts/config.py#L142-L163>

          - 設定キー：WEKO_ACCOUNTS_GAKUNIN_ROLE, WEKO_ACCOUNTS_ORTHROS_OUTSIDE_ROLE, WEKO_ACCOUNTS_EXTRA_ROLE

      - 選択肢の一覧はコンフィグから読み込んで weko_accounts.shibuser.createDefaultRoleSettingArea 関数 で生成する。

          - パス（config.py）：  
            <https://github.com/RCOSDP/weko/blob/release_v2.1.0/modules/weko-accounts/weko_accounts/config.py#L130-L136>

          - 設定キー：WEKO_ACCOUNTS_ROLE_LIST

              - admin.py

                  > role_list = current_app.config['WEKO_ACCOUNTS_ROLE_LIST']

      - ［保存（Save）］ボタンを押すと、weko_accounts.admin.ShibSettingView.index 関数で、admin_settings テーブル（name=default_role_settings）に設定を保存する。

          - 現在の値は weko_accounts.shib_settings.saved_default_roles で読む（レコードがない場合は設定ファイルの値）。

          - 【v2.0.6】リストボックスで値が選ばれていない（送られない・空）場合は現在の値のままとする。現在の値でも選択肢（WEKO_ACCOUNTS_ROLE_LIST）でもない値は 400 とし、何も保存しない。

          - 【v2.0.6】System Administrator・Repository Administrator などの管理者のロールを新たにデフォルトロールにできるのはシステム管理者だけとする。システム管理者以外が選ぶと 400 とする（既に設定されているロールはそのまま残せる）。

          - 変わったロールごとにメッセージを表示する。

### Shibboleth 属性と WEKO3 属性値のマッピング操作

## 機能内容

      - [属性マッピング]では WEKO3 属性のマッピングを行うことができる。<br>
        図 4<br>
        <img src="../media/media/image23.png">

      - マッピングの設定を行えるのは以下の 4 項目

          - shib_eppn

          - shib_role_authority_name

          - shib_mail

          - shib_user_name

      - 選択肢からマッピングしたい属性値を設定する。

      - ［保存（Save）］ボタンを押すと、設定内容を保存し、以下のメッセージを画面上部に表示する。

        (例：shib_eppn を更新した場合)  
        JP：「属性マッピング設定（shib_eppn）を更新しました」  
        EN：「Shibboleth Eppn mapping was updated.」

## 関連モジュール

      - weko_accounts

## 処理概要

      - 【v2.0.6】属性マッピングは AdminSettings（name=attribute_mapping）のレコードがある場合はその値を使い、設定ファイルの値は使わない。レコードがない場合だけ設定ファイルの値を使う（weko_accounts.shib_settings.attribute_mapping）。値が空の属性は読まない。レコードの作成は「デフォルトロールの設定」の処理概要（_adjust_shib_admin_DB）と同じ。

          - パス（config.py）：  
            <https://github.com/RCOSDP/weko/blob/release_v2.1.0/modules/weko-accounts/weko_accounts/config.py#L99-L104>

          - 設定キー：WEKO_ACCOUNTS_ATTRIBUTE_MAP

      - 選択肢の一覧はコンフィグから読み込んで weko_accounts.shibuser.createAttrMapSettingArea 関数 で生成する。

          - パス（config.py）：   
            <https://github.com/RCOSDP/weko/blob/release_v2.1.0/modules/weko-accounts/weko_accounts/config.py#L107-L127>

          - 設定キー：WEKO_ACCOUNTS_ATTRIBUTE_LIST

              - admin.py

                > role_list = current_app.config['WEKO_ACCOUNTS_ATTRIBUTE_LIST']

      - ［保存（Save）］ボタンを押すと、weko_accounts.admin.ShibSettingView.index 関数で、以下のようにして admin_settings テーブルに設定を保存する。

          - 現在の値は weko_accounts.shib_settings.saved_attribute_mapping で読む（レコードがない場合は設定ファイルの値）。

          - 【v2.0.6】リストボックスで値が選ばれていない場合は現在の値のままとする。現在の値でも選択肢（WEKO_ACCOUNTS_ATTRIBUTE_LIST）でもない値は 400 とし、何も保存しない。

          - 変わった属性ごとにメッセージを表示する。

      - 属性マッピングは Invenio コマンドでも更新出来るようにする。

      - weko-admin/cli.py に update_attribute_mapping 関数を作成。

      - マッピングを変更したい属性名(shib_eppn や shib_mail など)と、マッピングしたい属性値（'eduPersonPrincipalName'や'mail'など）をコマンド送信することで更新を行う。指定しなかった属性は、保存されている値（レコードがない場合は設定ファイルの値）のままとする（【v2.0.6】）。

          - コマンド例
            > invenio admin_settings mapping_update --shib_eppn 'eduPersonPrincipalName' --shib_mail 'mail'

### ブロックユーザーの管理

## 機能内容

      - [ブロックユーザー]ではあらかじめログインをブロックしたいシステム利用者の ePPN を登録しておくことができる。

        図 5<br>
        <img src="../media/media/image24.png">

      - システム利用者が WEKO3 アカウントを未所持の場合、アカウント作成前にブロックすることができる

      - ePPN はワイルドカードでの指定も可能で、特定の機関からのシステム利用者を丸ごとブロックすることも可能

          - ワイルドカードに指定された機関の中にすでに WEKO3 アカウントの所持者の ePPN が含まれていた場合でもログインブロックの対象として登録可能。

      - WEKO3 のアカウント所持者をブロックする場合、［保存（Save）］ボタンを押した際にアラートを表示した上でブロックの一覧に追加する。

      - ［保存（Save）］ボタンを押すと、設定内容を保存し、以下のメッセージを画面上部に表示する。  
        JP：「ユーザーログインブロック設定を更新しました」  
        EN：「Updated User Login Block settings」

## 関連モジュール

      - weko_accounts

## 処理概要

      - ブロックユーザーの ePPN 管理は admin_settings テーブルで行う。

      - レコードがない場合、起動後の最初のリクエストで weko_accounts.views._adjust_shib_admin_DB 関数が空の一覧（{"blocked_ePPNs": []}）のレコードを作成する。

      - 【v2.0.6】レコードの値が使えない（blocked_ePPNs が文字列の一覧でない）場合や DB を読めない場合は、一覧が不明として、すべての学認ログインを拒否する。管理画面にはその旨のエラーを表示し、ePPN を追加して保存すると置き換わる。

      - システム管理者、およびリポジトリ管理者はブロックしたいユーザーの ePPN を settings.blocked_ePPNs に追加する。<br>

          - ユーザー操作<br>

              - 追加

                [ブロックユーザー]の上部テキストボックスに ePPN を入力し、[追加]ボタンを押下する。

                下部セレクトボックスに 入力した ePPN が追加された後、最下部の[保存]ボタンを押下することでテーブルに追加される。

              - 削除

                ブロックユーザーの一覧（セレクトボックス）よりブロックを解除したいユーザーの ePPN を選択肢、[削除]ボタンを押下する。

          - ブロックユーザーの一覧

            ブロックユーザーの一覧はセレクトボックスで確認できる。

            セレクトボックスの内容はセレクトボックスのすぐ上にある隠れリストに格納し、POST で送信のうえ更新を行う。

            > <input type="hidden" id="block-eppn-option-list" name="block-eppn-option-list" value="">
            >
            > // ブロックユーザー一覧を更新
            >
            > function updateBlockUserList() {
            >
            > let blockUserEPPNList = [];
            >
            > const selectBox = document.getElementById('block-user-lists');
            >
            > const optionValues = Array.from(selectBox.options).map(option => option.value);
            >
            > blockUserEPPNList = optionValues;
            >
            > document.getElementById('block-eppn-option-list').value = JSON.stringify(blockUserEPPNList);
            >
            > }

      - ［保存（Save）］ボタンを押すと、weko_accounts.admin.ShibSettingView.index 関数を POST で呼び出して、以下のようにしてテーブルを更新する。

      - 送られた一覧（JSON）が文字列の一覧でない場合は 400 とする。一覧が送られない・空の場合は保存しない。一覧が変わった場合だけ、並べ替えて blocked_user_settings に保存し、メッセージを表示する。

      - 【v2.0.6】画面の POST はフォームのトークン（flask_admin.form.SecureForm）がないか正しくない場合、何も保存せず 400 とする。保存の前にすべての値を確かめる。

## 実装補足（v2.0.2 実装との突き合わせ）

- 画面/ハンドラ：`weko_accounts.admin.ShibSettingView` ＋ `weko_accounts.views._adjust_shib_admin_DB`。
- Shibboleth ログインの有効/無効は `AdminSettings`（name=`shib_login_enable`、`{"shib_flg": bool}`）に永続化される（【v2.0.6】レコードがある場合はその値が設定。config 値はレコードがない場合だけ使う。読み出しは `weko_accounts.shib_settings`）。デフォルトロール／属性マッピング／ブロックユーザーはそれぞれ `AdminSettings` の `default_role_settings` / `attribute_mapping` / `blocked_user_settings`。属性マッピングCLIは weko-admin の `admin_settings mapping_update`。config：`WEKO_ACCOUNTS_SHIB_LOGIN_ENABLED` / `WEKO_ACCOUNTS_ATTRIBUTE_MAP` / `WEKO_ACCOUNTS_ROLE_LIST` 等。

## 更新履歴

| 日付 | GitHubコミットID | 更新内容 |
| --- | --- | --- |
| 2023/08/31 | 353ba1deb094af5056a58bb40f07596b8e95a562 | 初版作成 |
| 2025/03/12 | 0f85ae90a32efc2981229ffdb9dae67b30f8d6c6 | Shibboleth 管理画面の機能を追加 |
