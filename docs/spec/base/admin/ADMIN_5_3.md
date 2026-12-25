# 一括登録

## 目的・用途

本機能は、著者DBの情報を一括登録する機能である。

## 利用方法

管理者は本画面でインポート用のtsvファイルを取り込むことで、tsvファイル内の著者情報を一括で著者DBに登録することができる。

## 利用可能なロール

| ロール | システム管理者 | リポジトリ管理者 | コミュニティ管理者 | 登録ユーザー | 一般ユーザー | ゲスト(未ログイン) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 利用可否 | ○ | ○ | ○※ | | | |

※コミュニティ管理者の場合は管理するコミュニティに紐づく著者のみ登録可能

## 機能内容

(1) 一括登録画面の画面構成

  - 【Admin > 著者DB管理(Author Management) > 一括登録(Import)】 を選択すると表示される

  - 画面構成は以下の通り。３つのタブに分かれており、動作を進めることでタブが切り替わる。

| # | タブ名           | 機能概要                      |
| -- | ------------- | ------------------------- |
| 1  | 選択(Select)    | 著者DBのインポート用ファイル(tsv)を選択する |
| 2  | インポート(Import) | インポートファイル内の著者情報の確認・登録をする  |
| 3  | 結果(Result)    | インポート結果を表示する              |

　【補足】  
　　・タブの遷移の順番は「選択(Select)」→「インポート(Import)」→「結果(Result)」となる

「選択(Select)」タブ

  - 本タブは、ユーザが著者DBのインポート用ファイルを選択することができる。画面構成は以下の通り

| # | ボタン | 概要 |
|:---:|---|---|
| 1 | インポート対象(Import taret) | プルダウンである。押下すると以下の三つの選択肢が出る。<br />著者DB・著者識別子・機関識別子 |
| 2 | ファイル選択(Select File) | ボタンを押下すると、ファイルのアップロードウィンドウを表示する。<br />ユーザは任意のインポート用ファイルを選択する。<br />なお、選択できる形式は「tsv」ファイルのみとする。 |
| 3 | 次へ(Next) | ボタンを押下すると、選択したファイルの形式(フォーマット)をチェックし、問題無ければ「インポート(Import)」タブへ自動遷移する。<br />エラーがある場合は、「選択(Select)」タブ上部に赤枠でエラーメッセージを表示し、「インポート(Import)」タブへ遷移はしない。<br />本ボタンの初期状態は非活性とする。<br />ユーザがファイルを選択後、インポート対象と選択されたファイルの形式が一致すれば活性化する。 |
| 4 | 強制変更モード | 強制変更モードをONにするチェックボックス<br />強制変更モード時にインポートで著者DBのデータを更新するとその著者DBのデータを使っているメタデータが全て著者DBに沿って更新される。<br />チェックボックスをONにした際にモーダルが表示され、同意チェックボックスにチェックを入れた上でＯＫボタンを押さなければONにならない。<br />具体的には以下<br />ON時に更新される内容：氏名、著者識別子、E-Mail、所属機関識別子、所属機関名<br />OFF時に更新される内容：著者識別子<br /> |

  - selectタブにてプルダウン：登録対象テーブル(Export target)を表示する。
      - プルダウンの選択肢としては以下のもの
          - 著者情報(Author)
          - 著者識別子(ID_Prefix)
          - 機関識別子(Affiliation_ID)
      - デフォルトでは「著者情報(Author)」が選択されている。
      - このプルダウンで選択されている情報がインポートの対象となる。

  - ファイル未選択の場合は[ファイル選択(Select File)]ボタン下に「選択したファイル名(Selected file name)」というラベルをグレーで表示する。  
  ファイル選択後、選択されたファイルのファイル名を表示する

  - インポートするtsv/csvファイルがブラウザに埋め込まれた際にtsvファイルの形式を読み取り、  
      プルダウンと一致しないなら「次へ」ボタンは活性化させない。
      - 判断したインポートの対象がExport targetと違う場合、
          アラートが表示され、以下のメッセージを表示する。また、「次へ」ボタンが活性化しない。
          - 日本語：選択された登録対象テーブルとインポートファイルの形式が違います。
          - 英語：The selected target table and the import file format are different.

      - 判断したインポートの対象がExport targetと一致する場合、
          「次へ」ボタンが活性化する。
  
  - 「次へ」ボタンを押下すると、「インポート(Import)」タブへ移動する。

「インポート(Import)」タブ

  - 本タブは、読み込んだインポート用ファイルの内容をチェックし、登録して良いかの確認を促すものである。画面構成は以下の通り

| # | ボタン | 概要 |
|:---:|---|---|
| 1 | インポート(Import) | ボタンを押下すると、読み込んだ著者DBのインポート用ファイルの内容を登録する。ボタン押下後は、「インポート(Import)」タブへ自動遷移する。<br />読み込んだ著者DBのインポート用ファイルの内容にエラーがある場合は、本ボタンは非活性となる。 |
| 2 | ダウンロード(Download) | ボタンを押下すると、画面に表示されている著者のリストをTSV形式でダウンロードできる。<br />・文字コードはBOM無しUTF-8、改行コードはCR+LFとする。<br />BOM付きのファイルのダウンロードを行うと、先頭についているBOMを文字列として取り込むため、正しく情報のダウンロードが行われない場合がある。<br />・ファイル名は「{target}_Check_yyyymmdd.tsv」とする。<br />・画面上トリミングされている情報があっても、ファイルにはすべて出力される |

  - 画面に読み込んだインポート用ファイルの「サマリー(Summary)」を以下のように表示する

    <table>
    <thead>
    <tr>
    <th>#</th>
    <th>項目名</th>
    <th>概要</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td>1</td>
    <td>総計(Total)</td>
    <td>読み込んだファイルの著者の数</td>
    </tr>
    <tr>
    <td>2</td>
    <td>New Creator</td>
    <td>読み込んだファイルの内、新規登録となる著者の数</td>
    </tr>
    <tr>
    <td>3</td>
    <td>Update Creator</td>
    <td>読み込んだファイルの内、更新の著者の数</td>
    </tr>
    <tr>
    <td>4</td>
    <td>Delete Creator</td>
    <td>読み込んだファイルの内、削除となる著者の数</td>
    </tr>
    <tr>
    <td>5</td>
    <td>Result Error</td>
    <td>内容のチェックでエラーとなった著者の数</td>
    </tr>
    </tbody>
    </table>

  - 画面に表示される著者DBの詳細情報は以下の通り

| # | 項目名 | 概要 |
|:---:|---|---|
| 1 | No. | 読み込んだファイルの著者の通し番号を表示する。 |
| 2 | WEKOID | 読み込んだ著者のWEKO著者IDを表示する。 |
| 3 | Full_Name | 読み込んだ著者の姓と名を表示する。<br />姓と名の間はカンマ＋スペース「姓, 名」で表示する。 |
| 4 | Mail Address | 読み込んだ著者のメールアドレスを表示する。 |
| 5 | チェック結果(Check Result) | 読み込んだファイルの各著者について、インポートが可能かバリデーションチェックを実施する。<br />・エラーが無く、新規の著者の場合：「登録(Register)」と表示する<br />・エラーが無く、更新の著者の場合：「更新(Update)」と表示する<br />・削除する著者の場合：「削除(Delete)」と表示する<br />・バリデーションエラーがある場合：「エラー: XXXXX (ERROR: XXXXX)」とエラー内容を表示する<br />・登録は可能であるが、何らかの問題があるときは「警告（Warning）」と表示する。 |

  - 画面に表示される識別子の詳細情報は以下の通り

| # | 項目名 | 概要 |
|:---:|---|---|
| 1 | No. | 読み込んだファイルのデータの通し番号を表示する。 |
| 2 | Scheme | 読み込んだデータのスキーマを表示する。 |
| 3 | Scheme_Name | 読み込んだデータのスキーマ名を表示する。 |
| 4 | url |  |
| 5 | チェック結果(Check Result) | 読み込んだファイルの各データについて、インポートが可能かバリデーションチェックを実施する。<br />・エラーが無く、新規の識別子スキーマの場合：「登録(Register)」と表示する<br />・エラーが無く、既存の識別子スキーマの場合：「更新(Update)」と表示する<br />・削除する識別子の場合：「削除(Delete)」と表示する<br />・バリデーションエラーがある場合：「エラー: XXXXX (ERROR: XXXXX)」とエラー内容を表示する<br />・登録は可能であるが、何らかの問題があるときは「警告（Warning）」と表示する。 |

  - 結果タブへ遷移する際は、[インポート（Import）]ボタンを押下することで自動的に遷移し、それ以外の方法で遷移することはできない。　

  - [インポート（Import）]ボタンは一度押下すると、ファイルを変更するまでは非活性となる。

「結果(Result)」タブ

  - 本タブは、インポートファイルで登録・更新・削除した著者の登録結果を表示する。画面構成は以下の通り　

| # | ボタン | 概要 |
|:---:|---|---|
| 1 | サマリー(Summary) | ・ 著者DBの場合のみ表示される。<br />・ 表示されるのは以下の4つ<br />・「総計」<br />・「成功」<br />・「失敗」<br />・「処理待ち」<br /> |
| 2 | ダウンロード(Download) | ボタンを押下すると、画面に表示されている著者のリストをTSV形式でダウンロードできる。<br />・文字コードはBOM無しUTF-8、改行コードはCR+LFとする<br />・ファイル名は「{target}_List_Download_yyyymmdd.tsv」とする |

  - 画面に表示される著者のインポート結果は以下の通り

| # | 項目名 | 概要 |
|:---:|---|---|
| 1 | No. | 読み込んだファイルの著者の通し番号を表示する。 |
| 2 | 開始日(Start Date) | 1著者に対して登録処理を開始した日時を表示する。<br />フォーマット：YYYY-MM-DD hh:mm:ss |
| 3 | 終了日(End Date) | １著者に対して登録処理が完了した日時を表示する。<br />フォーマット：YYYY-MM-DD hh:mm:ss |
| 4 | WEKOID | 読み込んだ著者のWEKO著者IDを表示する。 |
| 5 | Full_name | 読み込んだ著者の姓と名を表示する。<br />姓と名の間はカンマ＋スペース「姓, 名」で表示する。 |
| 6 | ステータス(Status) | 登録した結果を表示する。<br />・「Register Success」：新規登録が完了した場合に表示<br />・「Update Success」：変更・更新登録が完了した場合に表示<br />・「Delete Success」：削除が完了した場合に表示<br />・「ERROR: XXXXX」：エラーが発生した場合に表示 |

  - 画面に表示される識別子インポート結果は以下の通り

| # | 項目名 | 概要 |
|:---:|---|---|
| 1 | No. | 読み込んだファイルのデータの通し番号を表示する。 |
| 2 | 開始日(Start Date) | １データに対して登録処理を開始した日時を表示する。<br />フォーマット：YYYY-MM-DD hh:mm:ss |
| 3 | 終了日(End Date) | １データに対して登録処理が完了した日時を表示する。<br />フォーマット：YYYY-MM-DD hh:mm:ss |
| 4 | Scheme | 読み込んだデータのスキーマを表示する。 |
| 5 | Scheme_Name | 読み込んだデータのスキーマ名を表示する。 |
| 6 | ステータス(Status) | 登録した結果を表示する。<br />「Register Success」：新規登録が完了した場合に表示<br />「Update Success」：変更・更新登録が完了した場合に表示<br />「Delete Success」：削除が完了した場合に表示<br />「ERROR: XXXXX」：エラーが発生した場合に表示 |

  - 登録処理は、バックグラウンドで実行し、１データ毎にコミットしながら処理を進める

  - 著者の登録情報は、著者のテーブルとElasticSearchに登録する

  - 識別子の登録情報は、以下の場合で登録先を分ける。
      - インポート時にtarget importプルダウンが「ID prefix」の場合は、  
          authors_prefix_settingsテーブルに登録する。
      - インポート時にtarget importプルダウンが「Affiliation ID」の場合は、  
        authors_affiliation_settingsテーブルに登録する。

  - 本タブを開いた状態で画面をリロードすることで、登録状況が更新されるものとする

  - 「選択(Select)」タブ，「インポート(Import)」タブへの遷移は可能とする。ただし、登録処理実行中は、各ボタンは非活性とする

(2-1) 著者情報の入力ファイル

  - 入力ファイルはtsv形式で出力される

  - 著者情報のtsvファイルの構成は以下の通り
    - ヘッダ行
    - ラベル(英語)
    - ラベル(日本語)
    - データ行（著者１）
    - データ行（著者２）
    - …

      - 文字コードはUTF-8(BOM無し)，改行コードはCR+LFとする

      - １行目はヘッダ行とし、システム管理するものである。先頭に"#"が付いている

      - ２行目と３行目はラベルを表示し、TSV入力の補助をする。先頭に"#"が付いている

      - ４行目以降に著者の情報を入力する。１行１著者となる


  - 著者情報の各ヘッダの情報は以下の通り

| # | ヘッダ項目 | ラベル(日本語) | ラベル(英語) | 概要 |
|:---:|---|---|---|---|
| 1 | pk_id | WEKO ID | WEKO ID | WEKO3の著者ID(author_link)を入力する |
| 2 | authorNameInfo[0...n].familyName | 姓 | Family Name | 著者の姓を入力する |
| 3 | authorNameInfo[0...n].firstName | 名 | Given name | 著者の名を入力する |
| 4 | authorNameInfo[0...n].language | 言語 | Language | 著者の言語を入力する |
| 5 | authorNameInfo[0...n].nameFormat | フォーマット | name Format | 著者の姓名のフォーマットを入力する<br />※現状(SP67時点)は「familyNmAndNm」固定 |
| 6 | authorNameInfo[0...n].nameShowFlg | 姓名・言語 表示／非表示 | Name Display | 著者の姓名と言語の表示／非表示を入力する<br />表示する: "Y"<br />表示しない: "N" |
| 7 | authorIdInfo[0...n].idType | 外部著者ID 識別子 | Identifier Scheme | 外部著者IDの識別子を入力する |
| 8 | authorIdInfo[0...n].authorId | 外部著者ID URI | Identifier URI | 外部著者IDの値を入力する |
| 9 | authorIdInfo[0...n].authorIdShowFlg | 外部著者ID 表示／非表示 | Identifier Display | 外部著者IDの表示／非表示を入力する<br />表示する: "Y"<br />表示しない: "N" |
| 10 | emailInfo[0...n].email | メールアドレス | Mail Address | 著者のメールアドレスを入力する |
| 11 | is_deleted | 削除フラグ | Delete Flag | 著者を削除する場合に "D" と入力する |
| 12 | authorAffiliationInfo[0...n].affiliationId[0...n].idtype | 外部所属機関ID 識別子 | Affiliation Identifier Scheme | 外部所属機関IDの識別子を入力する |
| 13 | authorAffiliationInfo[0...n].affiliationId[0...n].uri | 外部所属機関ID URI | Affiliation Identifier URI | 外部所属機関IDの値を入力する |
| 14 | authorAffiliationInfo[0...n].authorIdShowFlg | 外部所属機関ID 表示／非表示 | Affiliation Identifier Display | 外部所属機関IDの表示／非表示を入力する<br />表示する: "Y"<br />表示しない: "N" |
| 15 | authorAffiliationInfo[0...n].affiliationNameInfo[0...n].affiliationName | 外部所属機関名 | Affiliation Name | 外部所属機関名を入力する |
| 16 | authorAffiliationInfo[0...n].affiliationNameInfo[0...n].language | 言語 | Language | 外部所属機関名の言語を入力する |
| 17 | authorAffiliationInfo[0...n].affiliationNameInfo[0...n].nameShowFlg | 外部所属機関名・言語 表示／非表示 | Affiliation Name Display | 外部所属機関名と言語の表示／非表示を入力する<br />表示する: "Y"<br />表示しない: "N" |
| 18 | authorAffiliationInfo[0...n].affiliationPeriodInfo[0...n].periodStart | 外部所属機関 所属期間 | Affiliation Period |  |
| 19 | authorAffiliationInfo[0...n].affiliationPeriodInfo[0...n].periodEnd | 外部所属機関 所属期間 | Affiliation Period |  |
| 20 | communityIds[0...n] | コミュニティID | Community ID |  |

　【補足】  
  - 繰り返し項目とする場合はヘッダ行の各項目名の後ろに [1], [2], ..., [N] と入力する。  
  ※1つ目の項目名には [0] が記載されている。  
  - WEKO ID, Delete Flagは繰り返し記載することはできない。
  - 姓名のフォーマットの値が空欄の場合は「familyNmAndNm」の値を固定でシステムが登録する。
  - WEKO IDが空欄の場合、著者DBに新規登録する。  
      また、存在するIDの場合、該当のIDの著者データを更新する。  

(2-2) 識別子情報の入力ファイル

  - 入力ファイルはtsv形式で出力される

  - 著者識別子、機関識別子のtsvファイルの構成は以下の通り
    - テーブル情報
    - ヘッダ行
    - ラベル(英語)
    - ラベル(日本語)
    - データ行（識別子1）
    - データ行（識別子2）
    - …

    - 文字コードはUTF-8(BOM付き)，改行コードはCR+LFとする。
    - 1行目はテーブルを表す文字列とする。先頭に"#"が付いている。
        authors_prefix_settings、または、authors_affiliation_settingsが入る。
    - 2行目はヘッダ行とし、システム管理するものである。先頭に"#"が付いている。
    - 3行目と4行目はラベルを表示し、TSV入力の補助をする。先頭に"#"が付いている。
    - 5行目以降に情報を出力する。

- 著者識別子、機関識別子の各ヘッダの情報は以下の通り

| # | ヘッダ項目 | ラベル(日本語) | ラベル(英語) | 概要 |
|:---:|---|---|---|---|
| 1 | scheme | スキーマ | Scheme | スキーマを入力する |
| 2 | name | 名前 | Name | スキーマに対応する識別子名を入力する |
| 3 | url | URL | URL | スキーマに応じるURLを入力する |
| 4 | is_deleted | 削除フラグ | Delete Flag | 識別子を削除する場合に "D" と出力する<br />エクスポートの場合は全て空欄である。 |
| 5 | community_ids[0...n] | コミュニティID | Community Id | 識別子に関連づけるコミュニティのIDを入力する |

(3) エラーチェック

  - 本画面で著者情報のチェックをしているエラー内容は以下の通り

| # | チェックするタブ | チェック内容 | 処理 | エラーメッセージ(日) | エラーメッセージ(英) | 備考 |
|:---:|---|---|---|---|---|---|
| 1 | 選択(Select) | tsvファイルの形式のチェック<br />#1: 選択したファイルがtsvファイルでは無い、またはtsvファイルの文字コードがUTF-8では無い<br />#3: tsvファイルの形式のエラー(タブ無し, ヘッダ行無し) | ERROR | TSVファイルを読み込めませんでした。ファイル形式がTSVであること、またそのファイルがUTF-8でエンコードされているかを確認してください。 | The TSV file could not be read. Make sure the file format is TSV and that the file is UTF-8 encoded. |  |
| 2 | 選択(Select) | ヘッダ行だけの空レコードになっている | ERROR | インポートのデータがありません。 | There is no data to import. |  |
| 3 | 選択(Select) | ヘッダの間違いからメタデータキーが重複している | ERROR | 以下のメタデータキーが重複しています。<br />{1} | The following metadata keys are duplicated.<br />{1} | {1}: メタデータキー名 |
| 4 | 選択(Select) | tsvに指定された項目とDBの項目が一致していない | ERROR | 指定された項目とDBの項目が一致しません。<br />{1} | Specified item does not consistency with DB item.<br />{1} | {1}: 項目名 |
| 5 | 選択/インポート<br />(Select/Import) | Celeryが動いていない状態 | ERROR | Celeryは動いていません。 | Celery is not running. |  |
| 6 | 選択/インポート<br />(Select/Import) | 自分の端末にインポートを実行しているうちに、インポートを実行する | ERROR | インポートを実行中です。 | Import is in progress. |  |
| 7 | 選択/インポート<br />(Select/Import) | 他の端末でインポートを実行している | ERROR | 他の端末でインポートを実行中です。 | Import is in progress on another device. |  |
| 8 | インポート(Import) | 著者情報、機関情報で他の情報を入力されたが、idTypeとauthorIdのいずれかを入力されていない状態 | ERROR | {}は必須項目です。 | {} is required item. |  |
| 9 | インポート(Import) | #4 著者が一意に定まらない(存在しないAuthor ID (author_link))<br />#5 削除対象の著者がDBに存在しない | ERROR | 指定されたAuthor IDが存在していません。 | Specified Author ID does not exist. |  |
| 10 | インポート(Import) | #6 言語の指定でDBに存在しない言語を入力する<br />#8 ヘッダ項目#7の姓名・言語 表示／非表示で"Y","N"以外を入力する<br />#9 ヘッダ項目#10の外部著者識別子 表示／非表示で"Y","N"以外を入力する<br />ヘッダ項目#13の外部所属機関識別子 表示／非表示で"Y","N"以外を入力する<br />ヘッダ項目#16の外部所属機関名・言語 表示／非表示で"Y","N"以外を入力する | ERROR | {1}は{2}のいずれかを設定してください。 | {1} should be set by one of {2}. | {1}: language, nameShowFlg, authorIdShowFlg<br />{2}: 言語の一覧、"Y","N" |
| 11 | インポート(Import) | #10 ヘッダ項目#20の削除フラグで"D"以外を入力する<br />#13 姓名のフォーマットの値が「familyNmAndNm」以外の値 | ERROR | {1}は{2}を設定してください。 | {1} should be set by one of {2}. | {1}: is_deleted, nameFormat<br />{2}: "D"、"familyNmAndNm" |
| 12 | インポート(Import) | ID PrefixでDBに存在しない識別子を入力する | ERROR | 指定された外部著者ID 識別子'{1}'が存在していません。 | Specified Identifier Scheme '{1}' does not exist. | {1}:外部著者ID 識別子 |
| 13 | インポート(Import) | Affiliation IDでDBに存在しない識別子を入力する | ERROR | 指定された外部所属機関ID 識別子'{1}'が存在していません。 | Specified Affiliation Identifier Scheme '{1}' does not exist. | {1}:外部所属機関ID 識別子 |
| 14 | インポート(Import) | TSVファイルの中に重複するデータがある | ERROR | TSVファイルの中に重複するデータがあります。 | There is duplicated data in the TSV file. | 各レコードがマルチタスクで実行されているので、後勝ちで2番目のデータを上書きするのが難しい(重複する場合にどのレコードで更新されるか定まらない)。WARNING→ERRORに変更し、2つ目以降は更新されないようにする |
| 15 | インポート(Import) | 外部著者識別子がDBに存在している | WARNING | 外部著者識別子がDBに存在しています。<br />{1} | External author identifier exists in DB.<br />{1} | {1}:外部著者識別子 |
| 16 | インポート(Import) | 外部所属機関所属期間が日付の形式になっていない | ERROR | 外部所属機関所属期間が形式にあっていません。<br />yyyy-MM-dd、または空白であるようにしてください。<br />{1} | Affiliation Period must be in the format:<br />yyyy-MM-dd, blank<br />{1} | {1}:外部所属期間 |
| 17 | インポート(Import) | 所属期間終了日が開始日より早い | ERROR | 所属期間終了日は開始日より後の日付にしてください | Period end must be after Period start. |  |
| 18 | 選択/インポート/結果<br />(Select/Import/Result) | サーバ内部エラー（ネットワークの問題、予期しない例外など）が発生した | ERROR | サーバ内部エラー | Internal server error |  |
| 19 | 結果(Result) | 登録成功 | INFO | 登録成功 | Register Success |  |
| 20 | 結果(Result) | 更新成功 | INFO | 更新成功 | Update Success |  |
| 21 | 結果(Result) | 削除成功 | INFO | 削除成功 | Delete Success |  |
| 22 | 結果(Result) | エラーが発生したため、インポートに失敗した | ERROR | インポートに失敗しました。 | Failed to import. |  |
| 23 | インポート(Import) | 削除済みの著者について、tsvに該当の著者情報を指定して更新した | WARNING | 指定された著者は削除済です。tsvの内容で著者情報を更新しますが、著者は削除されたままです。 | The specified author has been deleted. Update author information with tsv content, but author remains deleted as it is. |  |
| 24 | インポート/結果<br />(Import/Result) | アイテムに紐づいている著者を削除した | ERROR | アイテムがリンクしているため、指定された著者は削除できません。 | The author is linked to items and cannot be deleted. | 英語のメッセージが既存<br />日本語のメッセージを新規追加 |
| 25 | インポート(Import) | コミュニティIDに許可されていない記号や制御文字等を入力した | ERROR | 無効なコミュニティID形式です。 | Invalid community ID format. |  |
| 26 | インポート(Import) | communityIdsでDBに存在しないコミュニティのIDを入力した | ERROR | 指定されたコミュニティID「{1}」は存在しません。 | Community ID(s) {1} does not exist. | {1}: コミュニティID |
| 27 | インポート(Import) | コミュニティ管理者で管理対象外のコミュニティのIDを入力した<br />または、コミュニティ管理者で管理対象外のコミュニティの紐づけを解除した | ERROR | 著者IDに紐づく、コミュニティ「{1}」の管理権限がありません。 | You do not have permission for this Author’s communities: {1}. | {1}: コミュニティID |
| 28 | インポート(Import) | コミュニティ管理者で管理対象外のコミュニティのみに紐づく著者のpk_idを入力した | ERROR | このレコードを操作することはできません。 | You cannot manage this record. |  |
| 29 | インポート(Import) | コミュニティ管理者でcommunityIdsが空欄 | ERROR | 少なくとも1つの管理対象コミュニティを含める必要があります。 | You must include at least one managed community. |  |

  - 本画面で識別子のチェックをしているエラー内容は以下の通り

| # | チェックするタブ | チェック内容 | 処理 | エラーメッセージ(日) | エラーメッセージ(英) | 備考 |
|:---:|---|---|---|---|---|---|
| 1 | 選択(Select) | tsvファイルの形式のチェック<br />#1: 選択したファイルがtsvファイルでは無い、またはtsvファイルの文字コードがUTF-8では無い<br />#3: tsvファイルの形式のエラー(タブ無し, ヘッダ行無し, テーブル名の指定がない) | ERROR | TSVファイルを読み込めませんでした。ファイル形式がTSVであること、またそのファイルがUTF-8でエンコードされているかを確認してください。 | The TSV file could not be read. Make sure the file format is TSV and that the file is UTF-8 encoded. |  |
| 2 | 選択(Select) | ヘッダ行だけの空レコードになっている | ERROR | インポートのデータがありません。 | There is no data to import. |  |
| 3 | 選択(Select) | ヘッダの間違いからキーが重複している | ERROR | キーが重複しています。 | The keys are duplicated. |  |
| 4 | 選択(Select) | tsvに指定された項目とDBの項目が一致していない | ERROR | 指定された項目とDBの項目が一致しません。<br />{1} | Specified item does not consistency with DB item.<br />{1} | {1}: 項目名 |
| 5 | 選択/インポート<br />(Select/Import) | Celeryが動いていない状態 | ERROR | Celeryは動いていません。 | Celery is not running. |  |
| 6 | 選択/インポート<br />(Select/Import) | 自分の端末にインポートを実行しているうちに、インポートを実行する | ERROR | インポートを実行中です。 | Import is in progress. |  |
| 7 | 選択/インポート<br />(Select/Import) | 他の端末でインポートを実行している | ERROR | 他の端末でインポートを実行中です。 | Import is in progress on another device. |  |
| 8 | 選択/インポート<br />(Select/Import) | 自分の端末でインポートを実行しているうちに、インポートを実行する | ERROR | インポートを実行中です。 | Import is in progress. |  |
| 9 | インポート(Import) | Schemeが記述されていない | ERROR | schemeを設定してください。 | Scheme is required item. |  |
| 10 | インポート(Import) | Nameが記述されていない | ERROR | nameを設定してください。 | Name is required item. |  |
| 11 | インポート(Import) | urlがURLの形式でない | ERROR | urlをURLの形式にしてください。 | URL is not URL format. |  |
| 12 | インポート(Import) | 削除対象の識別子が存在しない | ERROR | 指定された識別子が存在していません。 | The specified identifier does not exist. |  |
| 13 | インポート(Import) | TSVファイルの中に重複するデータがある | ERROR | TSVファイルの中に重複するデータがあります。 | The specified scheme is duplicated. | 各レコードがマルチタスクで実行されているので、後勝ちで2番目のデータを上書きするのが難しい(重複する場合にどのレコードで更新されるか定まらない)。WARNING→ERRORに変更し、2つ目以降は更新されないようにする |
| 14 | インポート(Import) | schemaに「WEKO」が入力されている。 | ERROR | 著者識別子WEKOは編集できません。 | The scheme WEKO cannot be used. |  |
| 15 | 選択/インポート/結果<br />(Select/Import/Result) | サーバ内部エラー（ネットワークの問題、予期しない例外など）が発生した | ERROR | サーバ内部エラー | Internal server error |  |
| 16 | 結果(Result) | 登録成功 | INFO | 登録成功 | Register Success |  |
| 17 | 結果(Result) | 更新成功 | INFO | 更新成功 | Update Success |  |
| 18 | 結果(Result) | 削除成功 | INFO | 削除成功 | Delete Success |  |
| 19 | 結果(Result) | エラーが発生したため、インポートに失敗した | ERROR | インポートに失敗しました。 | Failed to import. |  |
| 20 | インポート/結果<br />(Import/Result) | 著者DBに紐づいている識別子を削除した | ERROR | 著者DBで使用されているため、指定された識別子は削除できません。 | The specified scheme is used in the author ID. |  |
| 21 | インポート(Import) | コミュニティIDに許可されていない記号や制御文字等を入力した | ERROR | 無効なコミュニティID形式です。 | Invalid community ID format. |  |
| 22 | インポート(Import) | community_idsでDBに存在しないコミュニティのIDを入力した | ERROR | 指定されたコミュニティID「{1}」は存在しません。 | Community ID(s) {1} does not exist. | {1}: コミュニティID |
| 23 | インポート(Import) | コミュニティ管理者で管理対象外のコミュニティのIDを入力した<br />または、コミュニティ管理者で管理対象外のコミュニティの紐づけを解除した | ERROR | 著者IDに紐づく、コミュニティ「{1}」の管理権限がありません。 | You do not have permission for this Author’s communities: {1}. | {1}: コミュニティID |
| 24 | インポート(Import) | コミュニティ管理者で管理対象外のコミュニティのみに紐づく識別子のschemeを入力した | ERROR | このレコードを操作することはできません。 | You cannot manage this record. |  |
| 25 | インポート(Import) | コミュニティ管理者でcommunity_idsが空欄 | ERROR | 少なくとも1つの管理対象コミュニティを含める必要があります。 | You must include at least one managed community. |  |
   
  - 処理の「エラー」は登録不可、「ワーニング」は登録可能とする。

(4) その他

  - バックグラウンドでインポート処理を実行する。

  - 著者情報は論理削除とする。

  - 著者DBのインポート機能により、著者DBを更新／削除した際は、紐づくアイテムの著者情報までは更新を行わない。

## 関連モジュール

- weko-authors

## 処理概要

  - **インポート対象の判定**
      - TSV ファイルの **1行目** に記載された情報をもとに、インポート対象を判定する。

          <table>
          <thead>
          <tr>
          <th><strong>1行目の内容</strong></th>
          <th><strong>インポート対象</strong></th>
          </tr>
          </thead>
          <tbody>
          <tr>
          <td>記載なし</td>
          <td>著者 (<code>authors</code> テーブル)</td>
          </tr>
          <tr>
          <td><code>authors_prefix_settings</code></td>
          <td>著者識別子 (<code>authors_prefix_settings</code> テーブル)</td>
          </tr>
          <tr>
          <td><code>authors_affiliation_settings</code></td>
          <td>機関識別子 (<code>authors_affiliation_settings</code> テーブル)</td>
          </tr>
          </tbody>
          </table>

      - フロントエンドで **「次へ」ボタン** を押せるのは、TSV の形式が Export target の値と一致した場合のみ。

  - **インポート前のチェック**  
      「次へ」を押した際、`check_import_file` メソッドを実行し、以下のチェックを行う。

      **(1) Import target の検証**
      - **TSV の 1行目** が `Import target`(author_db, id_prefix, affiliation_id) に対応するものかを確認。
      - 一致しない場合、エラーメッセージを表示し、選択タブに戻す。

      **(2) Redis キーの確認**
      - `WEKO_AUTHORS_IMPORT_CACHE_KEY` が既に存在する場合、前回のインポート処理が完了していないと判断し、インポートを許可しない。

      **(3) Celery ワーカーの確認**
      - Celery ワーカー (`celery worker`) が稼働していない場合、インポートを許可しない。
      

      **(4) ファイルフォーマットの検証**  
      各 TSV ファイルの **各行のデータチェック** を行う。  
      以下では識別子の場合のチェック項目のみとする。

      <table>
      <thead>
      <tr>
      <th><strong>チェック項目</strong></th>
      <th><strong>エラー条件</strong></th>
      </tr>
      </thead>
      <tbody>
      <tr>
      <td><strong>TSV フォーマット</strong></td>
      <td>列の数が不足または過剰</td>
      </tr>
      <tr>
      <td><strong>name 列</strong></td>
      <td>空欄の場合</td>
      </tr>
      <tr>
      <td><strong>scheme 列</strong></td>
      <td>空欄の場合</td>
      </tr>
      <tr>
      <td><strong>scheme の重複</strong></td>
      <td>同一ファイル内に重複がある場合</td>
      </tr>
      <tr>
      <td><strong>URL の形式</strong></td>
      <td><code>http://</code> または <code>https://</code> で始まっていない場合</td>
      </tr>
      <tr>
      <td><strong>削除対象の識別子</strong></td>
      <td>DB内に対象が存在しない場合</td>
      </tr>
      <tr>
      <td><strong>コミュニティID列</strong></td>
      <td>DB内に対象が存在しない、またはコミュニティ管理者の管理対象外のコミュニティの場合</td>
      </tr>
      </tbody>
      </table>

      - schemeの値が対象となるDBに既存で存在する場合、更新とする。
      - schemeの値が対象となるDBに存在しない場合、新規登録となる。

  - **インポート処理**  
  チェックを通過し、インポートボタンを押下するとインポートタスクが非同期で実行される。
      1. `check_import_data` メソッドを実行し、Redisのキー `author_import_cache`（定数WEKO_AUTHORS_IMPORT_CACHE_KEYの値）に取り込み情報（group_task_id / tasks / records）を保存する。
      2. **「インポート」ボタン** を押すと、非同期タスク (`Celery`) が開始する。
      3. `import_type` に応じて、適切なインポートメソッドを呼び出す。

          <table>
          <thead>
          <tr>
          <th><strong>import_type の値</strong></th>
          <th><strong>実行する処理</strong></th>
          </tr>
          </thead>
          <tbody>
          <tr>
          <td><code>author_db</code></td>
          <td>著者DB用のインポート (<code>authors</code> テーブル)</td>
          </tr>
          <tr>
          <td><code>id_prefix</code></td>
          <td>著者識別子用のインポート (<code>authors_prefix_settings</code> テーブル)</td>
          </tr>
          <tr>
          <td><code>affiliation_id</code></td>
          <td>機関識別子用のインポート (<code>authors_affiliation_settings</code> テーブル)</td>
          </tr>
          </tbody>
          </table>

  - **インポートステータスの管理**
      - 各インポートタスクの ID を Redis (`WEKO_AUTHORS_IMPORT_CACHE_KEY`) に保存。
      - `check_import_status` メソッドが定期的に実行され、処理が完了したタスクに関して **結果タブの画面が自動更新** される。
      - すべてのタスクが完了した時点で、Redis の `WEKO_AUTHORS_IMPORT_CACHE_KEY` を削除。

  - **エラーハンドリング**

      <table>
      <thead>
      <tr>
      <th><strong>エラー発生箇所</strong></th>
      <th><strong>対応</strong></th>
      </tr>
      </thead>
      <tbody>
      <tr>
      <td><strong>TSV のフォーマット不一致</strong></td>
      <td>エラーメッセージを表示し、次のステップへ進めない</td>
      </tr>
      <tr>
      <td><strong>Celery ワーカーが停止</strong></td>
      <td>エラーメッセージを表示し、インポートを禁止</td>
      </tr>
      <tr>
      <td><strong>Redis キーが既に存在</strong></td>
      <td>前回の処理が完了していないため、インポートを禁止</td>
      </tr>
      <tr>
      <td><strong>DB エラー (SQLAlchemyError)</strong></td>
      <td>リトライ（最大 <code>5回</code>）、失敗した場合はスキップ</td>
      </tr>
      <tr>
      <td><strong>Redis エラー (RedisError)</strong></td>
      <td>リトライ（最大 <code>5回</code>）、失敗した場合はエラーを表示</td>
      </tr>
      </tbody>
      </table>

  - **著者DBのインポートについて**
      - 著者DBのインポートについては著者の量によっては処理が重くなるためバッチ処理を行う。
      - 関係メソッド：
          - ImportView.check_import_file  
          - ImportView.check_pagination
          - ImportView.check_file_download
          - ImportView.import_authors
          - ImportView.result_file_download

      - 定数は以下 =右はデフォルト値
          - `WEKO_AUTHORS_IMPORT_CACHE_USER_TSV_FILE_KEY`= 'authors_import_user_file_key'
              - インポート時にユーザーからのファイルを一時ファイルとして取り込んだ際のパスをredisに保存する目的
          - `WEKO_AUTHORS_IMPORT_CACHE_BAND_CHECK_USER_FILE_PATH_KEY` = "authors_import_band_check_user_file_path"
              - インポートタブにてチェック結果tsvのパスをredisに保存する目的
          - `WEKO_AUTHORS_IMPORT_CACHE_RESULT_OVER_MAX_FILE_PATH_KEY` = "authors_import_result_file_of_over_path"
              - 最大表示数を超えた分のインポート結果tsvのパスをredisに保存する目的
          - `WEKO_AUTHORS_IMPORT_CACHE_RESULT_FILE_PATH_KEY` = "authors_import_result_file_path"
              - 全てのインポート結果をまとめたtsvのパスをredisに保存する目的
          - `WEKO_AUTHORS_IMPORT_CACHE_OVER_MAX_TASK_KEY` = "authors_import_over_max_task"
              - 最大表示数を超えた分のインポートタスクのtaskIDをredisに保存する目的
          - `WEKO_AUTHORS_IMPORT_CACHE_RESULT_SUMMARY_KEY` = "authors_import_summary"
              - 最大表示数を超えた分のタスクの成功数、失敗数をredisに保存する目的
          - `WEKO_AUTHORS_IMPORT_BATCH_SIZE` = 100
              - インポートタスクのバッチサイズ
          - `WEKO_AUTHORS_IMPORT_MAX_NUM_OF_DISPLAYS` = 1000
              - 結果タブにおける最大表示数
          - `WEKO_AUTHORS_BULK_IMPORT_MAX_RETRY` = 5
              - インポート処理時の最大リトライ数
          - `WEKO_AUTHORS_BULK_IMPORT_RETRY_INTERVAL` = 5
              - インポート処理時のリトライ間隔
      1. **インポートチェック結果・インポート結果について**

          - **ページネーションの仕様**
              - フロント側で表示レコード数の制限を行う
              - ページネーションの流れ
                  1. ユーザーがページを選択すると、フロント側で `page` パラメータを API に渡す  
                  2. サーバサイドは以下の処理を実行  
                      - 指定された TSV ファイルを開く  
                      - `page` パラメータに基づいてデータを抽出  
                      - フロントへ返却  
                  3. フロントは取得したデータを表に表示する
              - なお、結果タブの方ではcelorytaskの進捗管理の兼ね合いで表示数をWEKO_AUTHORS_IMPORT_MAX_NUM_OF_DISPLAYSまで制限する。  
                表示されていないものの進捗確認はサマリーをページ上部に追加することで対応、結果はダウンロードボタンからtsvで確認するものとする。


          -  **一時ファイルの管理**
              -  **保存ディレクトリ**
                  - `/var/tmp/authors_import`

              - **生成される一時ファイル**
                  - インポートでユーザーから埋め込まれたtsvファイルは一時ファイルとして以下のようなファイル名で保存するものとする。  
                      import_author_{yyyymmddhhmm}.tsv 
                  - インポートチェック結果を一時ファイルとして保存する。
                      - データ数が定数`WEKO_AUTHORS_IMPORT_BATCH_SIZE`を超える場合、分割してチェック結果を一時ファイルとして保存する。  
                          ファイル名は**定数WEKO_AUTHORS_IMPORT_TMP_PREFIX+_{yyyymmddhhmm}_part{}** として保存する。
                      - ダウンロードする際には分割したファイルを合体させ、ファイル名としては**import_author_check_result_{yyyymmddhhmm}.tsv**とする。
                          インポートチェック結果のtsvで保存する情報としては以下
                          - No.
                          - WEKOID
                          - full_name
                          - Mail Address
                          - チェック結果
                  - インポート結果を一時ファイルとしてtsvファイルで保存する。
                      - ファイル名としては**import_author_result_{yyyymmddhhmm}.tsv**とする。
                          インポート結果のtsvで保存する情報としては以下
                          - NO.
                          - Start Date
                          - End Date
                          - WEKOID
                          - full_name
                          - status

              - **ファイル削除のタイミング**

                  <table>
                  <thead>
                  <tr>
                  <th>ファイル</th>
                  <th>削除条件</th>
                  </tr>
                  </thead>
                  <tbody>
                  <tr>
                  <td><code>import_author_{yyyymmddhhmm}.tsv</code></td>
                  <td>インポートチェック完了時 / 保存期間24 時間経過時</td>
                  </tr>
                  <tr>
                  <td><code>import_author_check_result_{yyyymmddhhmm}.tsv</code></td>
                  <td>別インポートチェック時 / 保存期間24 時間経過時</td>
                  </tr>
                  <tr>
                  <td><code>import_author_result_{yyyymmddhhmm}.tsv</code></td>
                  <td>別インポート開始時 / インポート完了後 24 時間経過時（Celery タスクで削除）</td>
                  </tr>
                  </tbody>
                  </table>

              - 保存期間は `WEKO_AUTHORS_IMPORT_TEMP_FILE_RETENTION_PERIOD`（デフォルト: 24時間）で管理
              - 削除処理は Celery タスクが定期的に実行

          - **インポートタブでの表示処理の流れ**
              1. **フロント側**
                  - ユーザーがページを選択
                  - `GET /admin/authors/import/check_pagination?page_number={page}` のリクエストを送信（`WEKO_AUTHORS_IMPORT_ENTRYPOINTS['check_pagination']`）

              2. **サーバ側**
                  - `page_number` に基づき、該当ページのチェック結果の一時ファイルを読み込む
                  - 以下のファイル（JSON）の内容を返却（`weko_authors.admin.ImportView.check_pagination`）
                      - **インポートタブ**: 一時ディレクトリ（`WEKO_AUTHORS_IMPORT_TMP_DIR`）の `{アップロードしたファイル名（拡張子なし）}-check-part{page_number}`

              3. **フロント側**
                  - 取得したデータを表に表示

          - **インポート処理**
              - 定数`WEKO_AUTHORS_IMPORT_MAX_NUM_OF_DISPLAYS`までのデータは既存の処理通り、フロントにtaskidを渡し、都度更新する。
                  - 定数`WEKO_AUTHORS_IMPORT_MAX_NUM_OF_DISPLAYS`以降のデータは先に処理しているタスクが終了後バックエンド側で  
                      定数`WEKO_AUTHORS_IMPORT_BATCH_SIZE`分ずつインポートタスクを実行する。  
                      - インポートタスクが終了するごとに以下の処理を行う。
                          - 一時ファイルに結果を書き込んでいく。  
                              なお、パスは定数`WEKO_AUTHORS_IMPORT_CACHE_RESULT_OVER_MAX_FILE_PATH_KEY`を用いてRedisに保存する。
                          - 成功数、失敗数をカウントし、定数`WEKO_AUTHORS_IMPORT_CACHE_RESULT_SUMMARY_KEY`を用いてRedisに保存する。
                              - 結果タブでのサマリーはこれを用いて表示する。

          - **ダウンロード機能**
              - **インポートタブの「ダウンロード」ボタン**  
                  - `import_author_check_result_{yyyymmddhhmm}.tsv` が既にあればダウンロード
                  - ない場合、partごとに分けられているインポートチェック結果の一時ファイルからそれらを合体させ、  
                      `import_author_check_result_{yyyymmddhhmm}.tsv`を生成し保存する。
              - **結果タブの「ダウンロード」ボタン**  
                  - `import_author_result_{yyyymmddhhmm}.tsv` が既にあればダウンロード
                  - ない場合、`WEKO_AUTHORS_IMPORT_CACHE_RESULT_OVER_MAX_FILE_PATH_KEY`でredisから取得したファイルパスのファイルと
                      フロントで表示されている分のインポート結果を合体させ、`import_author_result_{yyyymmddhhmm}.tsv`を生成し、保存する。


      2. **エラー時のリトライ機能**

          - **リトライ対象のエラー**
              - 以下の例外が発生した場合にリトライ対象とする：
                  - `SQLAlchemyError`（DB 接続エラー、タイムアウトエラー）
                  - `OpenSearchException`（検索エンジン（OpenSearch）の接続エラー、タイムアウトエラー。【v2.2.0以降】ElasticsearchException から変わった）
                  - `RedisError`（Redis 接続エラー、タイムアウトエラー）
                  - `TimeoutError`（システムタイムアウトエラー）

          - **リトライのルール**
              - DB のセッションについて、エラー発生時に必ずロールバックする
              - 最大リトライ回数: `WEKO_AUTHORS_BULK_IMPORT_MAX_RETRY`（デフォルト 5 回）
              - リトライ間隔: `WEKO_AUTHORS_BULK_IMPORT_RETRY_INTERVAL`（デフォルト 5 秒）

          - **エラー発生時の処理フロー**
              - リトライ可能なエラーの場合
                  1. 指定回数 (`WEKO_AUTHORS_BULK_IMPORT_MAX_RETRY`) までリトライを実行する。
                  2. リトライで成功した場合 → 通常通り処理を継続
                  3. 指定回数リトライしても解決しなかった場合：
                      - そのデータを処理対象から除外
                      - エラーとなったデータは `FAILURE` ステータスを設定
                      - 次のデータの処理へ進む

              - リトライ不可のエラー（例外）発生時
                  - 予期しないエラー（例: プログラムエラー、致命的なシステム障害）が発生した場合：
                      - そのデータを処理対象から除外
                      - 該当タスクのステータスを `FAILURE` とする
                      - エラーログに詳細を記録し、復旧対応が可能なようにする

          - ログ・エラーハンドリング
              - リトライ回数をログに記録
              - リトライ失敗時にはエラーログにエラー内容を出力

## 実装補足（v2.0.2 実装との突き合わせ）

- 画面/ハンドラ：`weko_authors.admin.ImportView`（`check_import_file`/`check_pagination`/`check_file_download`/`import_authors`/`check_import_status`/`result_file_download`）＋ Celery `import_author`/`import_id_prefix`/`import_affiliation_id`/`import_author_over_max`。1行目のテーブル名（`authors_prefix_settings`/`authors_affiliation_settings`/無記載＝著者）で対象を判定。
- 補足：対象値は `author_db` / `id_prefix` / `affiliation_id`。取り込み情報は Redis `author_import_cache`（group_task_id/tasks/records）に保持。強制変更モードあり。所属期間ヘッダは `periodStart` / `periodEnd`。24時間クリーンアップは `tasks.check_tmp_file_time_for_author`。

## 詳細リファレンス（v2.0.2 実装：検証エラー・分岐・データモデル）

対象：`weko-authors`（`utils.py` / `contrib/validation.py` / `admin.py`(ImportView) / `tasks.py` / `config.py` / `models.py` / `api.py`）。

### 1. 取込対象の判定と処理分岐

対象（`target`）はファイル1行目（テーブル名行）で判定する。

| 1行目 | 対象 | 検証関数 | Celeryタスク | 登録関数 | 反映先 |
| --- | --- | --- | --- | --- | --- |
| `#author_prefix_settings` | id_prefix | `check_import_data_for_prefix` | `import_id_prefix` | `import_id_prefix_to_system`→`AuthorsPrefixSettings.create/update/delete` | authors_prefix_settings |
| `#author_affiliation_settings` | affiliation_id | `check_import_data_for_prefix` | `import_affiliation_id` | `import_affiliation_id_to_system`→`AuthorsAffiliationSettings.*` | authors_affiliation_settings |
| 上記以外 | author_db | `check_import_data`（行検証 `validate_import_data`） | `import_author` | `import_author_to_system`→`WekoAuthors.create/update` | Authors + ES |

- 著者DBは `WEKO_AUTHORS_IMPORT_BATCH_SIZE`（100件）単位で JSON パートに分割し検証。画面表示上限 `WEKO_AUTHORS_IMPORT_MAX_NUM_OF_DISPLAYS`（1000件）まで `prepare_import_data`→`import_author`、超過分は `import_author_over_max`。
- 状態 `status`（`set_record_status`）：`is_deleted='D'`→deleted、`pk_id` あり既存→update、`pk_id` なし→new、`pk_id` あり未存在→エラー。

### 2. 検証エラー種別（代表例）と結果記録

著者DB（`validate_import_data` / `contrib/validation`。定義は `WEKO_AUTHORS_FILE_MAPPING`）：

- 必須欠落（`validate_required`）：条件付き必須（`authorId`⇔`idType`、所属は `affiliationId`⇔`affiliationIdType`）。「{} is required item.」
- 識別子スキーム（`validate_identifier_scheme`／`validate_affiliation_identifier_scheme`）：`authors_prefix_settings`/`authors_affiliation_settings` に無ければ「Specified Identifier Scheme '{}' does not exist.」等。所属期間は `yyyy-MM-dd` 形式・`periodStart>periodEnd` 逆転チェック。
- WEKO（内部 `idType='1'`）は入力スキームとして使用不可（`create`/`update` が WEKO ID エントリを自動先頭挿入）。
- 許容値（`validate_map`）：language／nameFormat／表示フラグ（Y/N）／`is_deleted`（D）。範囲外は「{} should be set by one of {}.」
- コミュニティ権限（`validate_community_ids`）：形式（`^[a-zA-Z0-9_-]+$`）・存在（無ければ「Community ID(s) {} does not exist.」）・権限（スーパーロール以外は自管理コミュニティに限定、最低1つ包含必須）。
- 重複：同一 `pk_id` が2回で「There is duplicated data in the {} file.」。
- 無効行・削除不可：`is_deleted='D'` で `pk_id` 未指定/未存在は「Specified WEKO ID does not exist.」。アイテムリンクあり（`get_count_item_link>0`）は「The author is linked to items and cannot be deleted.」。
- ヘッダ整合（`unpackage_and_check_import_file`）：キー重複・DB不整合（`handle_check_consistence_with_mapping`）・0件・UTF-8不可。
- 警告：既存外部著者IDと一致（`validate_external_author_identifier`）「External author identifier exists in DB.」等（登録は阻止しない）。

Prefix/所属機関（`validate_import_data_for_prefix`）：`scheme`/`name` 必須、`url` は http 始まり必須（空可）、id_prefix で `scheme=="WEKO"` 禁止（「The scheme WEKO cannot be used.」）、scheme 重複・削除時の未存在/使用中チェック。

結果ファイル：チェック結果 `import_author_check_result_YYYYMMDDHHMM.tsv`（No./WEKO ID/full\_name/MailAddress/Check Result。Result は Error:… または Register/Update/Delete）。実行結果 `import_author_result_YYYYMMDDHHMM.tsv`（No./Start Date/End Date/WEKO ID/full\_name/Status）。一時ファイルはキャッシュ（`WEKO_AUTHORS_IMPORT_CACHE_*_KEY`、TTL=`WEKO_AUTHORS_CACHE_TTL`＝1日）で受け渡し、`check_tmp_file_time_for_author` が定期削除。

### 3. データモデル

- 主テーブル：`authors`（`Authors`。`id` / `gather_flg` / `is_deleted` / `json`(JSONB)。氏名・外部ID・メール・所属は `json`）／`authors_prefix_settings`（`name`/`scheme`(unique)/`url`）／`authors_affiliation_settings`（同）。
- 中間テーブル（コミュニティ多対多、FK CASCADE）：`author_community_relations`／`author_prefix_community_relations`／`author_affiliation_community_relations`。各モデルは `add_communities`/`update_communities` を持つ。
- Elasticsearch：index `WEKO_AUTHORS_SEARCH_INDEX_NAME`（`{prefix}-authors`。【v2.2.0以降】`WEKO_AUTHORS_ES_INDEX_NAME` から改名。doc type の設定 `WEKO_AUTHORS_ES_DOC_TYPE` は無くなった）。`create` は DB追加後 `RecordIndexer().client.index`、`update` は `pk_id` で検索し `client.update`/`index`。更新後は `weko_deposit.tasks.update_items_by_authorInfo` でアイテム側メタデータへ反映。
- 論理削除：著者は `Authors.is_deleted=True`（ES も同期）。アイテムリンクありは削除不可。Prefix/所属スキームは物理削除だが使用中は不可。


## 更新履歴

|日付|GitHubコミットID|更新内容|
|:---:|:---:|:---:|
|2023/08/31|353ba1deb094af5056a58bb40f07596b8e95a562|初版作成|
|2023/11/11|V0.9.27| |
|2025/03/27|-|v1.1.0対応|
|2025/11/27|-|WEKO ID対応|
