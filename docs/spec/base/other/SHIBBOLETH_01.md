# Shibboleth対応

1\. Shibboleth IdPからの属性情報に基づき、ユーザへのロール割り当てをする

  - Idpから取得した属性情報は、以下の設定に従ってWEKOに渡される

    - パス：<https://github.com/RCOSDP/weko/blob/release_v2.1.0/nginx/login.py>（`/secure/login.py`。nginx の `location ~ /secure/` から fcgiwrap で実行される CGI。v2.0.0 以降の標準。旧 `nginx/login.php` による運用は終了）

    - 【v2.0.0】nginx の `shib_fastcgi_params` で環境変数として渡された属性のうち、`/etc/nginx/shib_fastcgi_params` に `fastcgi_param` として列挙された名前のものと `HTTP_WEKOID`・`HTTP_WEKOSOCIETYAFFILIATION` をフォームデータにして、`/weko/shib/login?next=...` へ POST する（送信先は、v2.0.0 では公開ホスト名の URL。【v2.0.6】ループバックアドレス `127.0.0.1` へ送り、Host ヘッダに公開ホスト名を入れる）。`HTTP_WEKOSOCIETYAFFILIATION` が無い場合は、`NO_CHECK_WEKOSOCIETYAFFILIATION=TRUE` でない限り「Permission is invalid」を表示してトップへ戻す

  - 認証時にIdPより取得した属性情報に基づきログインユーザに対してロール割り当てを行う

    - IdP属性情報は以下とする

      - ロール：wekoSocietyAffiliation

    - IdP属性値に対するロール割り当ては以下とする（WEKO_ACCOUNTS_SHIB_ROLE_RELATION）

      - 「管理者」→システム管理者ロール'System Administrator'

      - 「図書館員」→ リポジトリ管理者ロール'Repository Administrator'

      - 「教員」→ 一般利用者ロール'Contributor'

      - 「教官」→ 一般利用者ロール'Contributor'

    - 上記のIdP属性値とロールとの対応は、以下のコンフィグで設定する

      - パス：<https://github.com/RCOSDP/weko/blob/release_v2.1.0/modules/weko-accounts/weko_accounts/config.py#L173-L178>

      - 設定キー：WEKO_ACCOUNTS_SHIB_ROLE_RELATION

    - IdP属性値がconfigに含まれないロールであった場合は、ロールを持たないユーザとなる

      - 設定値によって既定のロールが設定されている場合は、設定値を用いて既定のロールを付与する。

      - 【v2.0.6】既定のロールは、管理画面（[Shibboleth](../admin/ADMIN_14_19.md)）で保存した値（admin_settings の default_role_settings）を使う。レコードがない場合だけ設定ファイル（WEKO_ACCOUNTS_GAKUNIN_ROLE・WEKO_ACCOUNTS_ORTHROS_OUTSIDE_ROLE・WEKO_ACCOUNTS_EXTRA_ROLE）の値を使う。レコードの値が使えない場合は既定のロールを付与しない（weko_accounts.shib_settings.default_role）

      - 【v2.0.6】機関外の Orthros からログインしたユーザーの既定のロールは、設定ファイルの既定値ではロール無し（WEKO_ACCOUNTS_ORTHROS_OUTSIDE_ROLE の defaultRole が 'None'。それまでは 'Community Administrator'）

    - isMemberOfの属性値が付与されている場合、mAPグループからロールを割り当てる。

      - 以下のフォーマットに従う mAPロールグループを持つ場合、それぞれ以下のロールに割り当てる。

        - 「jc_roles_sysadm」→ システム管理者ロール'System Administrator'

        - 「jc_&lt;fqdn&gt;_ro_radm」→ リポジトリ管理者ロール'Repository Administrator'

        - 「jc_&lt;fqdn&gt;_ro_cadm」→ コミュニティ管理者ロール'Community Administrator'

        - 「jc_&lt;fqdn&gt;_ro_cont」→ 一般利用者ロール'Contributor'

2\. Shibboleth IdPからの属性情報に基づき、サイトライセンス機能を制御する

  - 認証時にIdPより取得した属性情報に基づきログインユーザに対してサイトライセンス制御を行う

    - IdP属性情報は以下とする

      - サイトライセンス：wekoSiteUserWithinIpRange

    - IdP属性値に対するサイトライセンスは以下とする

      - "False"の場合は以下のエラーメッセージを表示し、ログイン不可とする  
        　JP: ログインに失敗しました。  
        　EN: Failed to login.

3\. Shibbolethでのアカウント情報(ロール含む)の利用

  - シボレス経由でログインする都度、シボレス属性値をWEKO3のユーザ情報に反映

    - HTTP_WEKOID は、invenio の仕様でユニークである必要がある。

    - HTTP_WEKOSOCIETYAFFILIATIONについて、ロールの紐づけをconfig で指定できるものとし、configに含まれないロールであった場合は、WEKOのロールとしては設定しない

      - HTTP_WEKOSOCIETYAFFILIATIONに複数属性が含まれている場合は，複数ロールの割当を行えるようにする。（複数属性が含まれている場合は属性値を半角セミコロン「;」で区切られている）

    - 設定値WEKO_ACCOUNTS_SHIB_BIND_GAKUNIN_MAP_GROUPSが有効（True）の場合、isMemberOfについて、所属しているmAPグループをWEKO3に紐づける。

      - mAPグループはそのグループエンティティIDを名前に持つロールとして登録される。

      - ログイン時に所属しているmAPグループをWEKO3のユーザーに付与する。

  - シボレスユーザの紐づけキー

    - eppnとする

    - 存在しない場合は、かわりにHTTP_WEKOIDを利用することができる

    - HTTP_WEKOIDを利用するかどうかは、以下のconfigで指定する

      - パス：<https://github.com/RCOSDP/weko/blob/release_v2.1.0/modules/weko-accounts/weko_accounts/config.py#L190>

      - 設定キー：WEKO_ACCOUNTS_SHIB_ALLOW_USERNAME_INST_EPPN

4\. 設定

  -  mAPグループ情報をWEKO3と連携するか設定する。(Trueの場合、mAPグループとWEKO3を連携する。)

    - パス：<https://github.com/RCOSDP/weko/blob/release_v2.1.0/modules/weko-accounts/weko_accounts/config.py#L242>

    - 設定キー：WEKO_ACCOUNTS_SHIB_BIND_GAKUNIN_MAP_GROUPS

    - 現在の設定値：

> WEKO_ACCOUNTS_SHIB_BIND_GAKUNIN_MAP_GROUPS = False

  - mAPグループのグループIDのフォーマットおよびWEKO3のロールを紐づけるキーワード

    - パス：<https://github.com/RCOSDP/weko/blob/release_v2.1.0/modules/weko-accounts/weko_accounts/config.py#L248-L258>

    - 設定キー：WEKO_ACCOUNTS_GAKUNIN_GROUP_PATTERN_DICT

    - 【v2.0.0】現在の設定値：

>      WEKO_ACCOUNTS_GAKUNIN_GROUP_PATTERN_DICT = {
>          "prefix": "jc",                             # Prefix
>          "sysadm_group": "jc_roles_sysadm",          # システム管理者のグループ名
>          "role_keyword": "ro",                    # mAPロールグループを表すキーワード
>          "role_mapping": {
>              "radm": "Repository Administrator", # リポジトリ管理者グループ
>              "cadm": "Community Administrator",    # コミュニティ管理者グループ
>              "cont": "Contributor"            # コントリビュータグループ
>          }
>      }

    - 【v2.2.0以降】現在の設定値には、mAPユーザー定義グループを表すキーワード `"group_keyword": "gr"` が加わる。

  -  isMemberOf属性がない場合に付与する、IdP毎のデフォルトのmAPグループを設定する。

    - WEKO_ACCOUNTS_IDP_ENTITY_IDに設定した値（リポジトリのShibboleth SPのエンティティID）をそのままキーとして、デフォルトのmAPグループをリストで値に設定する。

      - 例 {"https://xxx.repo.nii.ac.jp/shibboleth-sp": ["jc_xxx_repo_nii_ac_jp_ro_cont"] }

    - パス：<https://github.com/RCOSDP/weko/blob/release_v2.1.0/modules/weko-accounts/weko_accounts/config.py#L236>

    - 設定キー：WEKO_ACCOUNTS_GAKUNIN_DEFAULT_GROUP_MAPPING

    - 現在の設定値：

> WEKO_ACCOUNTS_GAKUNIN_DEFAULT_GROUP_MAPPING = {}

  - リポジトリのShibboleth SPのエンティティID。設定名に反してIdPのエンティティIDではない。

    - mAPグループ情報キャッシュのキー、mAPグループIDの判定、WEKO_ACCOUNTS_GAKUNIN_DEFAULT_GROUP_MAPPINGのキーに用いる。

    - IdPのエンティティIDを設定するとキャッシュのキーが一致せず、エラーを出さずにmAPグループの同期が行われなくなる。詳細は[mAPグループ連携](./GAKUNIN_MAP_GROUP_CACHE_01.md)を参照。

    - パス：<https://github.com/RCOSDP/weko/blob/release_v2.1.0/modules/weko-accounts/weko_accounts/config.py#L233>

    - 設定キー：WEKO_ACCOUNTS_IDP_ENTITY_ID

    - 現在の設定値：

> WEKO_ACCOUNTS_IDP_ENTITY_ID = ""

  - mAPグループ情報キャッシュのキーのsuffix

    - パス：<https://github.com/RCOSDP/weko/blob/release_v2.1.0/modules/weko-accounts/weko_accounts/config.py#L245>

    - 設定キー：WEKO_ACCOUNTS_GAKUNIN_GROUP_SUFFIX

    - 現在の設定値：

> WEKO_ACCOUNTS_GAKUNIN_GROUP_SUFFIX = "_gakunin_groups"

5\. 実装

  - weko_accounts.views.shib_sp_login関数によって、IdPからのリクエストを処理する

    - 【v2.0.6】本関数（`POST /weko/shib/login`）は、Web サーバ上の SP ログインスクリプト（`nginx/login.py`）からの送信だけを受け付ける（デコレータ `weko_accounts.utils.shib_sp_source_required`）。送信元アドレス（`request.remote_addr`）が `WEKO_ACCOUNTS_SHIB_SP_ALLOWED_ADDRS`（既定 `['127.0.0.1', '::1']`）に含まれない場合は警告ログを出して 403 を返す。ログインスクリプトはループバックアドレス宛てに POST し、Host ヘッダに公開ホスト名を入れる

    - WEKO_ACCOUNTS_SHIB_BIND_GAKUNIN_MAP_GROUPSがTrueのとき、mAPグループを `accounts_role` に登録する

      - Redisの情報を用いて、WEKO3のmAPグループリストを更新する

        - Redisから「&lt;institution_fqdn&gt;とWEKO_ACCOUNTS_GAKUNIN_GROUP_SUFFIXを結合した値」をキーとして対応する機関のmAPグループをリストで取得する

          - &lt;institution\_fqdn&gt;はリポジトリのShibboleth SPのエンティティID（変数 WEKO\_ACCOUNTS\_IDP\_ENTITY\_ID）からFQDNを取得し、"."または"-"を"\_"に置き換えた値になる

          - キャッシュは weko-group-cache-db が作成する。キャッシュの形式は[mAPグループ連携](./GAKUNIN_MAP_GROUP_CACHE_01.md)を参照

        - 取得した mAPグループのリストが `accounts_role` に登録されていないかチェックする。登録されていない mAPグループの場合、accounts_role テーブルにレコードを追加する

          - mAPグループのインデックスツリーの権限の初期値を併せて登録する

    - リクエストにShib-Session-IDが含まれず、Shibbolethログインが無効の場合はエラーとしてWEKOのログイン画面に遷移する

      - 【v2.0.6】有効・無効は、管理画面で保存した値（admin_settings の shib_login_enable）を使い、レコードがない場合だけ以下のコンフィグ WEKO_ACCOUNTS_SHIB_LOGIN_ENABLED を使う（weko_accounts.shib_settings.is_shib_login_enabled。WEKO_PUBLIC_ONLY_MODE が True なら常に無効）

      - パス（instance.cfg）：  
        <https://github.com/RCOSDP/weko/blob/release_v2.1.0/scripts/instance.cfg#L579>

      - パス（config.py）：  
        <https://github.com/RCOSDP/weko/blob/release_v2.1.0/modules/weko-accounts/weko_accounts/config.py#L29>

    - weko_accounts.utils.parse_attributes関数によってリクエストの内容を確認し、必須の項目が含まれない場合はエラーとしてWEKOのログイン画面に遷移する

      - 必須項目は以下のコンフィグで設定する

        - パス（instance.cfg）：  
          <https://github.com/RCOSDP/weko/blob/release_v2.1.0/scripts/instance.cfg#L585-L593>

        - パス（config.py）：  
          <https://github.com/RCOSDP/weko/blob/release_v2.1.0/modules/weko-accounts/weko_accounts/config.py#L78-L90>

        - 設定キー：WEKO_ACCOUNTS_SSO_ATTRIBUTE_MAP

    - リクエストの内容にeppnが含まれず、かわりにHTTP_WEKOIDを利用しない設定である場合はエラーとしてWEKOのログイン画面に遷移する

    - セッション情報はRedisに保存する

      - キーは、以下のコンフィグの値にログイン画面での入力値Shib-Session-IDを加えたものを用いる

        - パス：<https://github.com/RCOSDP/weko/blob/13c305a3048309dbda87a614ffedac18423820aa/modules/weko-accounts/weko_accounts/config.py#L32>

        - 設定キー：WEKO_ACCOUNTS_SHIB_CACHE_PREFIX

    - リクエストの内容をもとに、shibboleth_userテーブルからeppnまたはHTTP_WEKOIDを使用してレコードの存在を確認する

  - 上記の処理で、shibboleth_userテーブルにレコードが存在する場合は、weko_accounts.views.shib_auto_login関数で続きの処理を行う

    - リクエストのShib-Session-IDとsession['shib_session_id']のどちらかに情報がある場合は、ログインする

    - この先の処理は以下設定キーに応じて流れが異なる

      - パス：<https://github.com/RCOSDP/weko/blob/13c305a3048309dbda87a614ffedac18423820aa/modules/weko-accounts/weko_accounts/config.py> 

      - 設定キー：WEKO_ACCOUNTS_SKIP_CONFIRMATION_PAGE

      - WEKO_ACCOUNTS_SKIP_CONFIRMATION_PAGE が false の場合は weko_accounts.views.shib_login 関数で ID 選択画面に遷移する

        - 登録済みの ID でログインする場合は、weko_accounts.views.confirm_user 関数で続きの処理を行う

          - リクエストに、有効な WEKO アカウントとパスワードが含まれない場合は、WEKO のログイン画面に遷移する

          - リクエストの WEKO アカウントのメールアドレスを使用して、shibboleth_user テーブルにレコードを作成する

          - weko_accounts.api.ShibUser.check_in メソッドの中で、ロールの割り当てを行う

          - ログインする

        - リクエストにShib-Session-IDが含まれず、session['shib_session_id']に情報がある場合は、weko_accounts.api.ShibUser.new_relation_infoメソッドによってshibboleth_userテーブルにレコードを作成する

          - あわせて、userprofiles_userprofileテーブルに以下の内容でレコードを作成する

            - user_id：shibboleth_userテーブルに作成するレコードのidフィールドと同じ

            - timezone：コンフィグのデフォルト値

            - language：コンフィグのデフォルト値

            - username：shibboleth_userテーブルに作成するレコードのshib_user_nameフィールドと同じ

        - レコード作成の有無にかかわらず、weko_accounts.api.ShibUser.check_inメソッドの中で、ロールの割り当てを行う

        - mAPグループの更新（isMemberOf属性値に基づく割り当て）は、weko_accounts.api.ShibUser.check_inメソッド内でインラインに行われる。

          - shibboleth_userroleテーブルでisMemberOf属性の値を基に、ユーザのmAPグループを割り当てる。

      - WEKO_ACCOUNTS_SKIP_CONFIRMATION_PAGE が true の場合は weko_accounts.views.confirm_user_without_page 関数で新規 ID および shibboleth_user テーブルのレコードの自動生成を行う

        - ログインする

    - 上記以外の場合は、WEKOのログイン画面に遷移する

  - shibboleth_userテーブルにレコードが存在しなかった場合は、weko_accounts.views.shib_login関数でID選択画面に遷移する

    - 登録済みのIDでログインする場合は、weko_accounts.views.confirm_user関数で続きの処理を行う

      - リクエストに、有効なWEKOアカウントとパスワードが含まれない場合は、WEKOのログイン画面に遷移する

      - リクエストのWEKOアカウントのメールアドレスを使用して、shibboleth_userテーブルにレコードを作成する

      - weko_accounts.api.ShibUser.check_inメソッドの中で、ロールの割り当てを行う

        - WEKO_ACCOUNTS_SHIB_BIND_GAKUNIN_MAP_GROUPSがTrueのとき、ログインユーザーにmAPグループを割り当てる

          - shibboleth_userroleテーブルでisMemberOf属性の値を基に、ユーザーのmAPグループをロールとして割り当てる

            - mAPグループが割り当てられていないShibbolethログインユーザーの場合、WEKO_ACCOUNTS_GAKUNIN_DEFAULT_GROUP_MAPPINGの設定値を基に、ログインユーザーのデフォルトのロールを割り当てる

              - WEKO_ACCOUNTS_IDP_ENTITY_IDの値（リポジトリのShibboleth SPのエンティティID）をそのままキーとして利用して、デフォルトのmAPグループを取得して割り当てる

              - 該当グループが見つからない場合、またはWEKO_ACCOUNTS_GAKUNIN_DEFAULT_GROUP_MAPPINGに該当するキー値が存在しない場合はユーザーにロールを付与しない

          - mAPグループの情報を基に、WEKO3のロールをShibbolethログインユーザーに割り当てる

            - 以下のフォーマットに従う場合、対応するWEKO3のロールをログインユーザーに割り当てる

              - 「jc_roles_sysadm」→ システム管理者ロール'System Administrator'

              - 「jc_&lt;fqdn&gt;_ro_radm」→ リポジトリ管理者ロール'Repository Administrator'

              - 「jc_&lt;fqdn&gt;_ro_cadm」→ コミュニティ管理者ロール'Community Administrator'

              - 「jc_&lt;fqdn&gt;_ro_cont」→ 一般利用者ロール'Contributor'

      - ログインする

    - 新規IDでログインする場合は、weko_accounts.views.shib_auto_login関数でログインする

      - weko_accounts.api.ShibUser.check_inメソッドの中で、ロールの割り当てを行う

        - WEKO_ACCOUNTS_SHIB_BIND_GAKUNIN_MAP_GROUPSがTrueのとき、ログインユーザーにmAPグループを割り当てる

          - shibboleth_userroleテーブルでisMemberOf属性の値を基に、ユーザのmAPグループをロールとして割り当てる

            - mAPグループが割り当てられていないShibbolethログインユーザーの場合、WEKO_ACCOUNTS_GAKUNIN_DEFAULT_GROUP_MAPPINGの設定値を基に、ログインユーザーのデフォルトのロールを割り当てる

              - WEKO_ACCOUNTS_IDP_ENTITY_IDの値（リポジトリのShibboleth SPのエンティティID）をそのままキーとして利用して、デフォルトのmAPグループを取得して割り当てる

              - 該当グループが見つからない場合、またはWEKO_ACCOUNTS_GAKUNIN_DEFAULT_GROUP_MAPPINGに該当するキー値が存在しない場合はユーザーにロールを付与しない

          - mAPグループの情報を基に、WEKO3のロールをShibbolethログインユーザーに割り当てる

            - 以下のフォーマットに従う場合、対応するロールをログインユーザーに割り当てる

              - 「jc_roles_sysadm」→ システム管理者ロール'System Administrator'

              - 「jc_&lt;fqdn&gt;_ro_radm」→ リポジトリ管理者ロール'Repository Administrator'

              - 「jc_&lt;fqdn&gt;_ro_cadm」→ コミュニティ管理者ロール'Community Administrator'

              - 「jc_&lt;fqdn&gt;_ro_cont」→ 一般利用者ロール'Contributor'

  - shibboleth_userテーブルにレコードを作成する場合は、あわせてユーザ関連テーブルも上書きする

    - 1) シボレス属性値をshibboleth_userテーブルに登録する

      - mail ⇒ shibboleth_user.shib_mail

      - HTTP_WEKOID ⇒ shibboleth_user.shib_user_name

      - HTTP_WEKOSOCIETYAFFILIATION ⇒shibboleth_user.shib_role_authority_name

    - 2) shibboleth_userテーブルから各テーブルに登録する

      - shibboleth_user.shib_mail ⇒ accounts_user.email

      - shibboleth_user.shib_user_name ⇒ userprofiles_userprofile.username

      - shibboleth_user.shib_role_authority_name ⇒ accounts_userrole.user_id,role_id

    - 1),2) どちらの登録の際も値のチェックは行わず、登録先の値を上書きする。

- 更新履歴

| 日付 | GitHubコミットID | 更新内容 |
| ---- | ---- | ---- |
| 2023/08/31 | 353ba1deb094af5056a58bb40f07596b8e95a562 | 初版作成 |
| 2025/02/03 | a62f7a5ea350ec1a811cb053dd27c54f284705a4 | 学認mAP対応 |
| 2025/03/12 | 407a511f757c1991078dc69f4560a2f64a42b615 | ユーザープロビジョニング自動化追記、ロール情報修正 |
| 2026/07/14 |  | 本文を実装準拠に修正 |
| 2026/07/17 |  | v2.1.0差分反映：各shibビューの `next=ams`（AMS経路）分岐を追記 |
| 2026/10/05 | 508030789 | release\_v2.1.0突合：SP 属性の受け付け元限定（`shib_sp_source_required`・nginx の `$realip_remote_addr` 判定）、mAP ロール／グループ判定条件（`group_keyword`・`is_map_*`）を追記。属性受け渡しの説明を旧 `login.php` から現行の `login.py`（fcgiwrap 実行の CGI）に更新 |
| 2026/10/25 |  | WEKO_ACCOUNTS_IDP_ENTITY_IDの説明をSPのエンティティIDに訂正、WEKO_ACCOUNTS_GAKUNIN_DEFAULT_GROUP_MAPPINGのキーを実装に合わせて訂正、mAPグループ連携への参照を追加 |
| 2026/10/26 |  | 用語集（ロールとグループ）に合わせて mAPグループ関連の表記を統一 |

## 実装補足（v2.0.2 実装との突き合わせ）

- 【v2.0.6】実装補足（v2.0.6、SP 属性の受け付け元限定）：IdP の属性はリクエストそのものから取り出すため、`shib_sp_login` は SP ログインスクリプトからの POST に限って受け付ける（`shib_sp_source_required`、許可アドレスは `WEKO_ACCOUNTS_SHIB_SP_ALLOWED_ADDRS`、それ以外は 403）。nginx（`weko.conf`／`weko-ams.conf`／【v2.2.0以降】`weko-ams-restricted.conf`）でも `location = /weko/shib/login` を設け、`map "$request_method:$realip_remote_addr" $weko_shib_sp_denied` により GET/HEAD 以外はループバック（`127.0.0.1`／`::1`）からの POST のみ通し、それ以外は 403 とする。判定には real_ip モジュールが X-Forwarded-For で書き換える前の接続元 `$realip_remote_addr` を用い、WEKO へ渡す `REMOTE_ADDR` も同じ値にする（信頼プロキシから X-Forwarded-For にループバックを入れてなりすます経路を塞ぐ）。既存環境では `login.py`／`login.php` と nginx 設定を同時に更新する必要がある（片方だけでは Shibboleth ログインが通らない）。
- 【v2.0.6】実装補足（mAPグループの判定条件）：mAPロールグループの判定は `weko_accounts.api` の `is_map_role`／`is_map_sysadm_role`／`is_map_managed_name` で行う。mAPロールグループは `sysadm_group`（`jc_roles_sysadm`）または `<prefix>_<fqdn>_<role_keyword>_` 前方一致で、`<fqdn>` は `WEKO_ACCOUNTS_IDP_ENTITY_ID` から作る自機関の値（`create_fqdn_from_entity_id`）。`WEKO_ACCOUNTS_GAKUNIN_GROUP_PATTERN_DICT` と `WEKO_ACCOUNTS_IDP_ENTITY_ID` のいずれかが未設定なら、`accounts_role` のどのレコードも mAPグループとみなさない（`_is_gakunin_map_configured`）。ログイン時のロール更新 `update_roles` で外すロールは「`jc_` で始まる」ものである。
- 【v2.2.0以降】実装補足（mAPグループの判定条件）：mAPロールグループ・mAPユーザー定義グループの判定は `map_role_condition`／`map_group_condition`（SQL 条件）および `is_map_group` にも集約され、mAPユーザー定義グループは `<prefix>_<fqdn>_<group_keyword>_`（既定 `jc_<fqdn>_gr_`）前方一致で判定する。ログイン時のロール更新 `update_roles` で外すロールは、従来の「`jc_` で始まる」から `is_map_managed_name`（`jc_roles_sysadm` または `<prefix>_<fqdn>_` 前方一致）に限定される。ユーザー管理・コミュニティ管理画面のロール／グループ選択肢も同じ条件で振り分ける。

- 実装補足（訂正、v2.0.2）：Shibboleth ログインの実エンドポイントは `POST /weko/shib/login`（`weko_accounts.views.shib_sp_login`）。ロール付与は `ShibUser.check_in`（`gakunin_check_in` というメソッドは存在せず、mAPグループ処理は check_in 内にインライン）→ `_find_organization_name`（organizationName判定。真なら mAPグループ判定 `_assign_roles_to_user` をスキップ）。
- config 実値：`WEKO_ACCOUNTS_SHIB_ROLE_RELATION = {'管理者':'System Administrator','図書館員':'Repository Administrator','教員':'Contributor','教官':'Contributor'}`。`WEKO_ACCOUNTS_GAKUNIN_GROUP_PATTERN_DICT` は `role_keyword='ro'`、`role_mapping={'radm':'Repository Administrator','cadm':'Community Administrator','cont':'Contributor'}`（グループ名例は `jc_<fqdn>_ro_radm` 等）。`WEKO_ACCOUNTS_IDP_ENTITY_ID` の既定は空文字。
- table `shibboleth_user`（`ShibbolethUser`）＋中間表 `shibboleth_userrole`。紐づけキーは `shib_eppn`。ブロックユーザーは AdminSettings `blocked_user_settings.blocked_ePPNs` で拒否（【v2.0.6】レコードの値が使えない・読めない場合は一覧が不明として全員を拒否する）。
- 【v2.0.6】実装補足（設定の読み出し）：Shibboleth ログインの有効・無効、既定のロール、属性マッピング（`attribute_mapping`）、ブロックユーザーは、使うたびに `weko_accounts.shib_settings` が admin_settings から読む。レコードがある場合はその値が設定で、設定ファイルの値には戻さない。レコードがない場合だけ設定ファイルの値を使う。`app.config` を DB の値で書き換えることはしない。初期投入（`scripts/populate-instance.sh`・`postgresql/ddl/W2025-29.sql`）は `shib_login_enable`・`default_role_settings`・`attribute_mapping` のレコードを作らない。
- 【v2.0.6】実装補足（ログイン後の移動先）：ログイン後に移動する `next` は、自サイト内の相対パス（`/` 1 文字で始まり、続く文字が `/`・`\` でなく、制御文字・改行を含まない。パーセントデコードしても同じ条件を満たす）だけを使い、それ以外（ホスト付きの URL・空・デコードできない値など）は `/` にする（`weko_accounts.utils.safe_next_path`）。`shib_sp_login`・`shib_login` などのリダイレクト、ログイン画面のテンプレート（`weko_safe_next_path`）、`get_sp_info` が保存するセッションの `next` に適用する。`next=ams`（AMS経路）はこの判定の前に分岐する。関連：[AMS Shibboleth対応](../ams/AMS_SHIBBOLETH_01.md)。

- 【v2.2.0以降】実装補足（v2.2.0 以降、AMS経路）：`shib_sp_login`／`shib_auto_login`／`confirm_user`／`confirm_user_without_page`／`shib_login` の各ビューは、`next` クエリの値が `ams`（`ams_login`）の場合に AMS ログイン経路へ分岐する。この場合、失敗時は WEKO のログイン画面へ flash せず外部 AMS ログイン画面（`WEKO_ACCOUNTS_SHIB_AMS_LOGIN_URL`）へエラー付きでリダイレクトし、成功時は `/?next=ams` へ遷移する。詳細は [AMS Shibboleth対応](../ams/AMS_SHIBBOLETH_01.md) を参照。
