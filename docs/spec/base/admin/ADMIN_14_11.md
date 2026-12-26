# 検索設定

## 目的・用途

本機能は、管理者として、デフォルトで表示する検索結果表示及び使用可能な詳細検索条件について設定できる機能である。

## 利用方法

【Administration>設定（Setting）>検索設定（Search）】の順でSearch画面に遷移し、検索条件を設定し画面最下部右下にある[保存(Save)]ボタンを押下することで設定を反映させる。

## 利用可能なロール

| ロール | システム管理者 | リポジトリ管理者 | コミュニティ管理者 | 登録ユーザー | 一般ユーザー | ゲスト(未ログイン) |
| --- | --- | --- | --- | --- | --- | --- |
| 利用可否 | ○ | ○ |  |  |  |  |

## 機能内容

使用している画面

  - 【Administration>設定（Setting）>検索設定（Search）】：使用可能な詳細検索条件およびデフォルトで表示する検索結果表示を設定する画面である。

(1)Search Author Setting

  - アイテム詳細画面より、著者のリンクを押下後に表示されるポップアップ内にある"Search repository"リンクを押下した時の検索方法を設定する機能。

  - 以下のいずれかを設定する。初期値は「Search by Author Name」である。
    
      - 著者名で検索（Search by Author Name）:　著者の名前で検索をする。
    
      - 著者名IDで検索（Search by Author ID）:　著者のWEKO IDで検索をする。

  - (2) 検索結果表示設定デフォルトで表示する検索結果表示及び使用可能な詳細検索条件について設定する。

  - デフォルトで表示する検索結果表示の設定について
    
      - ソート条件利⽤可否で設定できるソート項⽬は、以下とする。
        
          - Title(asc/desc)：タイトル（昇順／降順）
        
          - Creator(asc/desc)：登録者（昇順／降順）
        
          - Item Type(asc/desc)：アイテムタイプ名（昇順／降順）
        
          - ID (asc/desc)：ID（昇順／降順）
        
          - Update(asc/desc)：更新⽇時（昇順／降順）
        
          - Create(asc/desc)：作成⽇時（昇順／降順）
        
          - Date Of Issued(asc/desc)：出版年（昇順／降順）
        
          - Custom(asc/desc)：カスタム（昇順／降順）
        
          - Relevance(asc/desc)
        
          - Temporal(asc/desc)
    
      - 設定内容は以下とする。
        
          - 「検索結果表示設定」（Search Results Setting）
            
              - 「デフォルト表示件数」（Default Display Number）
                
                  - 選択肢：20、50、75、100
                
                  - デフォルト：20
            
              - 「デフォルトソート条件（インデックス検索）」（Default Display Sort (Index Search)）
                
                  - 選択肢：すべてのソート項⽬
                
                  - デフォルト：ID (asc)
            
              - 「デフォルトソート条件（キーワード検索）」（Default Display Sort (Keywords Search)）
                
                  - 選択肢：すべてのソート項⽬
                
                  - デフォルト：Create(desc)
            
              - 「一覧に表示するソート条件を設定してください」（Please set the sort of search results .）
                
                  - デフォルト：すべてのソート項⽬が利用可能として「表示する」（Allow）エリアに表示する。
                
                  - 「表示する」（Allow）エリアに表示している任意項目を選択し、[→]ボタンを押すと、選択項目を利用不可の項目とし、「表示しない」(Deny)エリアに移動する。
                
                  - 「表示しない」（Deny）エリアに表示している任意項目を選択肢、[←]ボタンを押すと、選択項目を利用可能の項目とし、「表示する」エリアに移動する。

(3) 使用可能な詳細検索条件の設定について

  - 詳細検索条件設定（Detail Search Conditions Setting）  
    検索条件に使⽤するメタデータ項⽬を選択する。
    
      - 表示内容及び設定内容は以下の通りである。
        
          - 項目（Search Item）
        
          - 使用項目（Useable Item）  
            詳細検索で利用可能な条件を設定する。
            
              - チェックボックスにチェックを入れる場合、利用可能な条件とする。
            
              - チェックボックスにチェックを入れない場合、利用不可な条件とする。
        
          - 検索条件（Condition Name）  
            項目のラベルを表示する。
        
          - JPCOARマッピング（JPCOAR Mapping）  
            該当するJPCOARマッピングの項目を表示する。
        
          - 初期選択（Initial Condition）  
            詳細検索の初期画面で表示する項目を設定する。
            
              - チェックボックスにチェックを入れる場合、該当項目を詳細検索の初期画面で表示する。
            
              - チェックボックスにチェックを入れない場合、該当項目を詳細検索の初期画面で表示しない。
        
          - 検索項目設定（Search item setting）  
            検索項目設定押下時に、検索項目設定画面をモーダル表示する。  
            詳細検索条件に指定できないメタデータの検索を行う際に使用する。ESにマッピングされているメタデータに関連づいたアイテムの検索を可能としている。  
            検索項目設定画面では、アイテムタイプをプルダウン形式で選択できる。検索したいメタデータ名をテキスト（text）1~10、integer_JA_1~5、float_JA_1~5、date_JA_1~5、geopoint_JA_1、geoshape_JA_1のいずれかにあらかじめ設定しておき、検索項目設定画面にて選択する。その後、検索したいマッピングの指定についての条件を画面中央下部に設定し[保存（Save）]ボタン押下で設定する。
            
              - メタデータ名の設定は検索したいメタデータの検索方式に応じて使い分ける。  
                テキスト（text）1~10：文字列での検索が可能。形式はjsonもしくはxml。  
                integer_JA_1~5：整数値での範囲検索が可能。形式はjsonもしくはxml。  
                float_JA_1~5：小数値での範囲検索が可能。形式はjsonもしくはxml。  
                date_JA_1~5：日付での範囲検索が可能。形式はjsonもしくはxml。  
                geopoint_JA_1：緯度，経度を指定して検索が可能。形式はjsonもしくはxml。  
                geoshape_JA_1：タイプと座標を指定して検索が可能。形式はjsonもしくはxml。
            
              - 上記の項目を設定し[保存（Save）]ボタン押下で、入力内容がdb内のsearch_managementテーブルのsearch_conditionsの内容が変更され、検索に反映される。
            
              - 要求された入力形式以外の文字列も入力し[保存（Save）]ボタンを押すことは可能であるが、入力形式に誤りがある場合は、db内のsearch_managementテーブルのsearch_conditionsは変更されず、検索結果にも影響を及ぼさない。

(4) インデックスツリー／ファセット検索設定

  - インデックスツリーの表示有無と、表示時の横幅と縦幅を設定する。
    
      - 「Display」：チェックボックスにチェックを入れた場合に、Web側のTop画面（メインウィジェット）の左側にインデックスツリーを表示する。  
        チェックを入れない場合はインデックスツリーは表示されない。初期値はチェックボックスにチェックを入れている（インデックスツリーを表示する）状態である。  
        インデックスツリーを表示する設定の場合、以下の設定を変更することができる。  
        ※インデックスツリーを表示しない設定の場合も変更はできるが、Top画面にインデックスツリーは表示されないため、画面上では確認できない。
        
          - 「Width」：プルダウンより横幅の値を選択する。
            
              - 選択肢：1～11　（初期値は「3」）
            
              - 単位：Grid
        
          - 「Height」：縦幅の値をテキストボックスに入力する。　（初期値は「空欄」）
            
              - 単位：pixel  
                ※縦幅の値を入力しない場合や数値以外を入力した場合、インデックスツリーの縦幅はインデックスツリーの中身に応じて自動調整とする

  - ファセット検索の表示有無を設定する。
    
      - 「Display」：チェックボックスにチェックを入れた場合、Web側のTop画面（メインウィジェット）の左側にファセット検索を表示する。  
        チェックを入れない場合、ファセット検索は表示されない。  
        初期値はチェックボックスにチェックを入れていない（ファセット検索を表示しない）状態である。  
        インデックスツリーを表示する設定の場合、ファセット検索はインデックスツリーの下側に表示される。

  - ファセット検索の詳細設定は【Administration>設定（Setting）>ファセット検索】で行うことができる。詳しくは[ADMIN14-12:ファセット検索](ADMIN_14_12.md)を参考。

  - コミュニティの表示有無を決定する。
    
      - 「Display」 :チェックボックスにチェックを入れた場合に、ワークフロー(Workflow)タブの横にコミュニティ(Communities)タブを表示する。タブ選択後の設定については[8 コミュニティ管理](ADMIN_8_1.md)を参照。

(5)初期表示設定(Main Screen Initial Display Setting )

  - 初期表示画面設定：「インデックスの検索結果を表示する(Index search result)」「ランキングを表示する(Ranking)」「コミュニティを表示する(Communities)」の中から選択し設定する。設定内容は以下のようになる。
    
      - 「インデックスの検索結果を表示する(Index search result)」：初期画面中央部にインデックスリストを一つ表示し、その下に表示しているインデックスリスト内のアイテムリストを表示する。  
        > （表示されるインデックスリストは「初期表示インデックス表示方法(Default Index to Display)」を設定することで変更可能。詳しくは後述。）
    
      - 「ランキングを表示する(Ranking)」：初期画面中央部にランキングを表示する。詳細な表示設定については[ADMIN14-5:ランキング表示](ADMIN_14_5.md)を参照。
    
      - 「コミュニティ一覧を表示する(Communities)」：初期画面中央部にコミュニティをリスト表示する。リスト最上部に検索用テキストボックスがあり、コミュニティ名の部分一致検索を可能としている。テキストボックスに入力後にエンターキー押下で検索をする。

  - 初期表示インデックス表示方法(Default Index to Display)：「最も新しい公開アイテムの属するインデックス(Index of the newest item registered)」「インデックス指定(Specific index)」のどちらかを選択し設定する。  
    > このテキストボックスは初期表示画面設定を「インデックス検索結果を表示する(Index search result)」を選択しているときのみ操作可能であり、それ以外では非活性となる。

  - 「最も新しい公開アイテムの属するインデックス(Index of the newest item registered)」：publicなインデックスツリーの中で、最も公開日の新しいアイテムを持つインデックスが初期画面で表示される。（公開日が未来に設定されているものは除く。）

  - 「インデックス指定(Specific index)」：選択すると、新たに「初期表示インデックス(Initial Display Index)」という項目が表示され、そこで選択したインデックスが初期表示画面に表示される。

## 関連モジュール

  - weko_admin

## 処理概要

> 検索設定を一度も行っていない状態では、weko_admin.config内のWEKO_ADMIN_MANAGEMENT_OPTIONSで設定された値がデフォルト表示されている。
> 
> Search Author Settingのラジオボタンを変更すると、weko_admin.admin.SearchSettingsView.indexが呼び出され、その設定はAdminSettings（name=items_display_settings、フィールドitems_search_author）に保存される。既定値はconfigのITEM_SEARCH_FLGである。
> 
> 検索設定の変更はweko_admin.models.SearchManagement.updateを呼び出してDB上に反映され、それ以降の画面表示はDBの値を参照するものとする。  
> (weko_admin.config内の設定値はDB内に設定されていない時のみ参照されている。)
> 
> 検索結果表示設定の変更は「search_management」テーブルの以下のレコードが更新される。

  - 「default_dis_num」：デフォルト表示件数変更時に更新

  - 「default_dis_sort_index」：デフォルトソート条件（インデックス検索）変更時に更新

  - 「default_dis_sort_keyword」：デフォルトソート条件（キーワード検索）変更時に更新

  - 「sort_setting」：表示するソート条件の変更時に更新

> 詳細検索条件設定の変更は「search_management」テーブル内の以下のレコードが更新される。

  - 「search_conditions」：詳細検索条件変更時に更新

> インデックスツリー/ファセット表示設定の変更は「search_management」テーブル内の以下のレコードが更新される。

  - 「display_control」：[display]ラジオボタン変更時に更新

> インデックスツリーの「Width」と「Height」の設定の変更は「index_style」テーブル内のそれぞれ同名のレコードが更新される。
> 
> 初期表示設定の変更はsearch_managementテーブル内のinit_disp_settingレコードが更新される。
> 
> 検索項目設定から新規の検索項目を作成した場合は、search_managementテーブルのsearch_conditionsが変更される。

## 実装補足（v2.0.2 実装との突き合わせ）

- 画面/ハンドラ：`weko_admin.admin.SearchSettingsView.index`。表示件数・ソート・検索条件・表示制御は model `SearchManagement`（テーブル `search_management`、`search_setting_all` JSON 集約列あり）。インデックスツリーの Width/Height は `IndexStyle`。
- 「Search Author Setting（著者検索設定）」は `AdminSettings`（name=`items_display_settings`、フィールド `items_search_author`）に保存される。既定は config `ITEM_SEARCH_FLG`。

> 実装補足：
>
> - 【v2.0.5】「初期表示インデックス」のツリー取得 API `GET /api/admin/search/init_display_index/<selected_index>`（`weko_admin.views.get_search_init_display_index`）は、本画面と同じく login_required ＋ System/Repository Administrator のみに制限されている（未ログインは 401、他ロールは 403）。
> - 【v2.2.0以降】設定値のキャッシュ（v2.2.0 以降の 502 エラー対策。v2.0.3／v2.0.4 のリリースには含まれない）：`weko_admin.utils.get_search_setting()` の結果は invenio-cache（Redis）に `WEKO_ADMIN_SETTINGS_CACHE_TTL`（既定 300 秒、0 で無期限）の間キャッシュされる。本画面の保存（`SearchManagement.create` / `update`）時に `delete_search_setting_cache()` で即時に破棄されるため、画面からの変更は即時に反映される。DB を直接更新した場合は最大で TTL の間、旧設定が使われる。
> - 【v2.2.0以降】詳細検索条件（`weko_search_ui.api.get_search_detail_keyword`）も `WEKO_SEARCH_DETAIL_KEYWORD_CACHE_TTL`（既定 300 秒）の間キャッシュされる。キャッシュキーにホスト・言語・ユーザーのロール/グループ・`search_conditions` の署名を含むため検索条件設定の変更は即時に反映されるが、アイテムタイプやインデックスの追加・変更が詳細検索の選択肢に反映されるまで最大で TTL の遅延がある。

## 更新履歴

| 日付 | GitHubコミットID | 更新内容 |
| --- | --- | --- |
| 2023/08/31 | 353ba1deb094af5056a58bb40f07596b8e95a562 | 初版作成 |
| 2024/07/1 | 7733de131da9ad59ab591b2df1c70ddefcfcad98 | v1.0.7対応 |
| 2026/10/05 | 508030789 | release_v2.1.0突合：初期表示インデックス取得 API の管理者限定、検索設定・詳細検索条件のキャッシュ（TTL）と反映タイミングを追記 |
| 2026/10/05 | 508030789 | v2.1.0タグ付けに伴う記述訂正：502 エラー対策のキャッシュは v2.1.0 で導入と訂正 |
