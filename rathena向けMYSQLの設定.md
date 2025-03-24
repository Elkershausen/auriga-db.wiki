1 MYSQLアプリインストール<br>
![001](https://github.com/user-attachments/assets/c69dec33-f711-4c52-8399-7024d0c4a481)<br>
wampserver3.2.3_x64.exeを使います[リンク]<br>
![002](https://github.com/user-attachments/assets/be7fd812-c48c-453e-befa-4e8e7b9fe5fc)<br>
![003](https://github.com/user-attachments/assets/640f858d-f682-4e47-9154-1345500e25a8)<br>

全部 [NEXT] で進めて下さい<br>
![004](https://github.com/user-attachments/assets/0c5e9539-8064-4bbe-b975-48b9bde4122c)<br>
![005](https://github.com/user-attachments/assets/93413bd4-c72c-45d8-ac4a-659fee72654c)<br>
インストールが終わる間際にブラウザとテキストエディタの指定がありますが標準指定の[エッジ]と[メモ帳]を使うので [いいえ]選択<br>
![008](https://github.com/user-attachments/assets/5c8597a1-7dfb-48e0-96e1-9cf411ed5ae0)<br>
インストール完了です<br><br>

2 MYSQL起動<br>
![009](https://github.com/user-attachments/assets/99639a62-0bf7-48e2-8a22-5db2c2b81ac6)<br>

Wampserver64アイコンが作られますので[管理者権限]で実行してください<br>
デスクトップに何回かコマンドプロンプトの黒画面が点滅します<br>
![010](https://github.com/user-attachments/assets/35c5b593-0e04-4b20-9380-3baab654ac98)<br>

通知トレイにバンザイをしているようなアイコンが現れ、緑色になれば起動状態です<br>
![011](https://github.com/user-attachments/assets/738de289-6809-48cb-bacf-5ca4eee449bd)<br>

右クリックするとメニューが出てくるので[phpMyAdmin]を選んで下さい<br><br>
3 ユーザーアカウント設定<br>
![012](https://github.com/user-attachments/assets/cfd16f8b-998b-4532-a149-16ed20700055)<br>
初回起動時はパスワードが設定されていません<br>
<br>
[ユーザー名 root]<br>
[パスワード 空欄]<br>

右下の実行<br>
![013](https://github.com/user-attachments/assets/7be432c4-734f-4e13-9871-3fc5926d1d28)<br>
上部にメニューが表示されますので[ユーザーアカウント]選択<br>
![014](https://github.com/user-attachments/assets/558a59ea-678f-4a4b-b0c5-a2ebc6a47e1f)<br>

[ユーザーアカウントを追加する]をクリック<br>
ここで[inter_athena.conf]の設定を使います<br>

[ログイン情報]<br>
ユーザー名	rathenaen<br>
パスワード	ragnarok<br>
再入力		ragnarok<br>

[ユーザーアカウント専用データベース]<br>
![015](https://github.com/user-attachments/assets/54a1d644-3286-4253-95d8-39c8e57071d2)<br>

[X] 同名のデータベースを作成してすべての特権を与える。<br>
[X] ワイルドカード(ユーザー名_%)に該当するデータベースにすべての特権を与える。<br>
グローバル特権 [X] すべてをチェックする<br>

ここまで確認したら右下の実行で反映<br>
![016](https://github.com/user-attachments/assets/655cf087-260c-4c8d-aae3-0b37d05572f0)<br>
[X] 新しいユーザーを追加しました<br>。
CREATE USER 'rathenaen'@'%' IDENTIFIED WITH ---<br>
これで操作する人間用のユーザーアカウントが作成されました<br><br>

4 サーバー用アカウント設定<br>
左上の矢印のついている扉アイコンでログアウトします<br>
![017](https://github.com/user-attachments/assets/e8941260-5a48-4361-a4db-e808e020e2a4)<br>

[ユーザー名 root]<br>
[パスワード 空欄]<br><br>
ログイン実行<br>
![018](https://github.com/user-attachments/assets/53956afb-6359-49ff-a190-8728e805b1c9)<br>

左上の[パスワードを変更する]<br>

サーバー用のアカウントにパスワードを設定します<br>
![019](https://github.com/user-attachments/assets/78672c85-778d-4749-ac64-851aae7bb4d8)<br>
[パスワードを変更する]<br>
パスワード	ragnarok<br>
再入力		ragnarok<br><br>
実行<br><br>
[X] プロファイルを更新しました。<br>
ALTER USER 'root'@'localhost'  IDENTIFIED WITH ---<br>
これでサーバー用のアカウントが作成されました<br>

左上の矢印のついている扉アイコンでログアウトします<br><br>
5 サーバー設定<br>
[ユーザー名 root]<br>
[パスワード ragnarok]<br>

ログイン実行<br>

左のテーブルメニューに最初に作ったrathenaenが表示されています<br>

log用のテーブルを作成[データベース]クリック<br>

[データベースを作成する]<br>

 [log] と入力して作成<br>

作成されたら[インポート]クリック<br>

ファイルの選択<br>
rathena-master\sql-files\logs.sql<br>

実行<br>

ずらっと出てきてテーブルメニューに出現したら完了<br>

左の[rathenaen]のテーブルクリック<br>

[インポート]クリック<br>

ファイルの選択<br>
rathena-master\sql-files\main.sql<br>

実行<br>

インポートは正常に完了しました<br>

これで起動可能状態になります<br><br>
6 アカウント作成<br>
[rathenaen]テーブルの[login]選択<br>

上にある[挿入]クリック<br>
userid		abcdefg<br>
user_pass 	abcdefg<br>
group_id	99	<- GMレベル<br>
<br>
実行<br>
<br>
[X] 1行挿入しました<br>

これでアカウント作成完了<br><br>
7 サーバー起動<br>

runserver.bat で起動します<br>

map-server char-server login-server web-server が起動します<br>

テスト環境実行(packetver は自動選択されます)<br>
ログイン完了<br>

補足事項<br>
2024年環境はログインできますがパケットが未実装なので表示不具合が出ます<br>
イズルードマップがローカルとグローバルでは違うのでスタックが発生します(百尺竿頭セットに対応データが入っているのでエラーは回避できます)<br>
NPC処理を調整するか新しいマップに入れ替える必要があります<br>
他所でリリースしている5 min セットに msgstringable.txt skillinfoz stateicon をdataフォルダの優先読み込みでローカライズされます<br>
iteminfoはそのまま使えますが実装アイテムが違うので差分追加が必要です(iteminfo_makerで定義だけ追加できます)<br>
<br>
