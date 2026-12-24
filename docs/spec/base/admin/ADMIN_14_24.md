# コミュニティページ

## 目的・用途

本機能は、トップページ等に表示するコミュニティのタブ（タイトル・補足文・アイコン）を設定する機能である。

## 利用方法

【Administration > 設定(Setting) > Communities Page】画面にて操作を行う。

## 利用可能なロール

| ロール | システム管理者 | リポジトリ管理者 | コミュニティ管理者 | 登録ユーザー | 一般ユーザー | ゲスト(未ログイン) |
| --- | --- | --- | --- | --- | --- | --- |
| 利用可否 | ○ |  |  |  |  |  |

- 本画面の endpoint `communities_page` は `WEKO_ADMIN_REPOSITORY_ACCESS_LIST`・`WEKO_ADMIN_COMMUNITY_ACCESS_LIST` に含まれないため、システム管理者のみ利用できる

## 機能内容

- 【Communities Page画面】には以下の設定項目が存在する
  - 「タイトル」テキストボックス（言語：English）
    - タイトルを英語で入力する。必須項目
    - デフォルト値は「Communities」
  - 「タイトル」テキストボックス（言語：日本語）
    - タイトルを日本語で入力する
    - デフォルト値は「コミュニティ」
    - 初期表示では非表示。「タイトルの追加」ボタンを押すと表示する
  - 「補足文」テキストボックス
    - コミュニティの説明を入力する
    - デフォルト値は「created and curated by WEKO3 users」
  - 「アイコン」テキストボックス
    - Font Awesome（4.x）のアイコンに対応するクラス名を入力する
    - デフォルト値は「fa fa-group」
    - 「描画」ボタンを押すと、入力したクラス名のアイコンをプレビューする
    - 入力欄の下に「アイコンについてはこちらを参照」のリンクを表示する（参照先：<https://fontawesome.com/v4/icons/>）

- 「タイトルの追加」ボタンを押すと、日本語のタイトルの入力欄を表示する
  - 日本語のタイトルの入力欄を表示している間は、「タイトルの追加」ボタンは非活性になる
- 「削除」ボタンを押すと、日本語のタイトルの入力欄を非表示にする

- ［保存（Save）］ボタンを押すと、入力内容をチェックし、問題がなければ設定された内容を保存する
  - 保存に成功した場合、メッセージ「レコードが正常に保存されました。」（Record was successfully saved.）を表示する
  - エラーの場合は以下の通りである。エラーの場合は保存しない
    - 英語のタイトルが空の場合：「Warning: タイトルが空白です」（Title is blank.）
    - アイコンに Font Awesome のアイコンとして描画できないクラス名を入力した場合：「Warning: 無効なクラスです」（Invalid icon class.）
  - 「描画」ボタンを押したときに、アイコンが空、または描画できないクラス名の場合も、同じアイコンのエラーメッセージを表示する

- 保存した設定は、コミュニティのタブ（トップページ・検索結果画面・アイテム詳細画面）と、コミュニティの一覧画面（［Communities］画面）に表示される
  - コミュニティのタブは、【Administration > 設定(Setting) > 検索設定(Search)画面】の表示制御で「Community」の「Display」を有効にしている場合（デフォルトは無効）に表示される（[ADMIN-14-11: 検索設定](./ADMIN_14_11.md) 参照）
  - 表示言語が日本語の場合は日本語のタイトルを表示する。日本語のタイトルが空の場合は英語のタイトルを表示する。日本語以外の場合は英語のタイトルを表示する
  - 補足文・アイコンが空の場合は、デフォルト値を表示する

## 関連モジュール

- weko_admin
- invenio_communities

## 処理概要

- 初期表示時は、「admin_settings」テーブルから name が「community_settings」のデータを取得する
  - データが存在しない場合は、以下のコンフィグからデフォルトの内容を取得する
    - パス：<https://github.com/RCOSDP/weko/blob/release_v2.1.0/modules/weko-admin/weko_admin/config.py>
    - 設定キー：WEKO_COMMUNITIES_DEFAULT_PROPERTIES
  - 取得した情報を各入力欄に設定して画面表示する

- ［保存（Save）］ボタンを押すと、admin_settings テーブルに以下の内容で保存する（`AdminSettings.update`）
  - name が同じレコードが無い場合は新規作成、ある場合は更新する
  - name：「community_settings」
  - settings：「{"title1":タイトル(English)の入力値, "title2":タイトル(日本語)の入力値, "supplement":補足文の入力値, "icon_code":アイコンの入力値}」
  - その後、初期表示時と同様の処理を行い、画面表示する

- アイコンの確認（「描画」ボタン・保存時のチェック）は画面上で行う。入力したクラス名の要素を作り、Font Awesome のフォントで描画されるかを確かめる。本画面は Font Awesome 4.7 の CSS を読み込む

- コミュニティのタブ・一覧画面の表示内容は `weko_admin.utils.get_community_pages_settings`（コミュニティの一覧画面は `invenio_communities.views.ui`）で作る

## 実装補足

- 画面/ハンドラ：weko-admin の `CommunitiesPageSettingView`（endpoint `communities_page`、メニュー名 `Communities Page`、カテゴリ `Setting`）。テンプレートは `WEKO_ADMIN_COMMUNITIES_PAGE_SETTINGS_TEMPLATE`（`weko_admin/admin/communities_page_setting.html`）

## 更新履歴

| 日付 | GitHubコミットID | 更新内容 |
| --- | --- | --- |
| 2024/09/30 | - | 初版作成 |
| （リリース日） | - | v2.2.0 の実装に合わせて番号を ADMIN-14-24 とし、ロール・エラーメッセージ・処理概要を直した |
