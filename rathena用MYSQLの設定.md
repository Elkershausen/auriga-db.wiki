1 MYSQLアプリインストール<br>
wampserver3.2.3_x64.exeを使います[リンク](https://mega.nz/file/qjwSjbhJ#BztyEPXgAJUcP052nyqair2i9m-qgyRAEzBapmSfJY4)<br>
![001](https://github.com/user-attachments/assets/32a6cd68-71ac-4288-ad2e-2e2ab1d53f27)<br>
![002](https://github.com/user-attachments/assets/8ae9a250-736a-491a-a4e5-a27712ae262a)<br>
全部 [NEXT] で進めて下さい<br>
![003](https://github.com/user-attachments/assets/d3a65d47-1b1b-4c2e-a5f5-2dd6e3b452f6)<br>
インストールが終わる間際にブラウザとテキストエディタの指定がありますが標準指定の[エッジ]と[メモ帳]を使うので [いいえ]選択<br>
![004](https://github.com/user-attachments/assets/324a4120-1c76-49d5-afa6-95d076006ad2)<br>
![005](https://github.com/user-attachments/assets/0c5e3001-7905-49a6-b599-fb1bb7ce94db)<br>
インストール完了です<br>
![007](https://github.com/user-attachments/assets/165e1644-3767-4caa-b79e-c0d7f4858a40)<br>
![008](https://github.com/user-attachments/assets/95994f92-5ab5-4400-b8c9-93debf2f0dce)<br>
2 MYSQL起動<br>
![009](https://github.com/user-attachments/assets/adf5de75-2de2-400d-8420-0ccd1443adeb)<br>
Wampserver64アイコンが作られますので[管理者権限]で実行してください<br>
デスクトップに何回かコマンドプロンプトの黒画面が点滅します<br>
![010](https://github.com/user-attachments/assets/90e89f57-76ce-4821-88d9-80947828121e)<br>
通知トレイにバンザイをしているようなアイコンが現れ、緑色になれば起動状態です<br>
![011](https://github.com/user-attachments/assets/9d897062-a0ba-49cb-9235-57de22dbedc9)<br>
右クリックするとメニューが出てくるので[phpMyAdmin]を選んで下さい<br><br>
3 ユーザーアカウント設定<br>
![012](https://github.com/user-attachments/assets/af0f5c20-be0c-43b8-b284-1a5736f93649)<br>
初回起動時はパスワードが設定されていません<br>
[ユーザー名 root]<br>
[パスワード 空欄]<br>
右下の実行<br>
![013](https://github.com/user-attachments/assets/9fed1eb3-60a8-4909-8a76-6686b6ec0201)<br>
上部にメニューが表示されますので[ユーザーアカウント]選択<br>
![014](https://github.com/user-attachments/assets/02283273-4b27-4722-a8af-252f8d3430f6)<br>
[ユーザーアカウントを追加する]をクリック<br>
ここで[inter_athena.conf]の設定を使います<br><br>
[ログイン情報]<br>
ユーザー名	rathenaen<br>
パスワード	ragnarok<br>
再入力		ragnarok<br><br>
[ユーザーアカウント専用データベース]<br>
![015](https://github.com/user-attachments/assets/23b2419f-af7d-44dd-82cd-d071275fddd2)<br>
[X] 同名のデータベースを作成してすべての特権を与える。<br>
[X] ワイルドカード(ユーザー名_%)に該当するデータベースにすべての特権を与える。<br>
グローバル特権 [X] すべてをチェックする<br>
ここまで確認したら右下の実行で反映<br>
![016](https://github.com/user-attachments/assets/d999a890-8218-4884-bdba-4c83d4f0f29f)<br>
[X] 新しいユーザーを追加しました<br>。
CREATE USER 'rathenaen'@'%' IDENTIFIED WITH ---<br>
これでユーザーアカウントが作成されました<br>
<br>
4 サーバー用アカウント設定<br>
左上の矢印のついている扉アイコンでログアウトします<br>
![017](https://github.com/user-attachments/assets/bc55ece0-c84c-49b7-b632-4e6cdf9f4c91)<br>
[ユーザー名 root]<br>
[パスワード 空欄]<br>
ログイン実行<br>
![018](https://github.com/user-attachments/assets/7ddb6f4a-b3b9-4ca0-abe6-21b29cec8cc6)<br>
左上の[パスワードを変更する]<br>
サーバー用のアカウントにパスワードを設定します<br>
![019](https://github.com/user-attachments/assets/27145ff1-aeef-43aa-bd88-c00e7b6972dc)<br>
[パスワードを変更する]<br>
パスワード	ragnarok<br>
再入力		ragnarok<br>
実行<br>
[X] プロファイルを更新しました。<br>
![020](https://github.com/user-attachments/assets/1aa2ce0e-d3b6-4d35-8690-9375be0abaca)<br>
ALTER USER 'root'@'localhost'  IDENTIFIED WITH ---<br>
これでサーバー用のアカウントが作成されました<br>
左上の矢印のついている扉アイコンでログアウトします<br><br>

5 サーバー設定<br>
![021](https://github.com/user-attachments/assets/54ac2ea7-2338-4626-ae47-8058b5b3048d)<br>
[ユーザー名 root]<br>
[パスワード ragnarok]<br>
ログイン実行<br>
![022](https://github.com/user-attachments/assets/78d40716-5160-4629-a4c8-a1d214824c53)<br>
左のテーブルメニューに最初に作った[rathenaen]テーブルが表示されていて、[log]テーブルが追加で必要なので作成<br>
[データベース]クリック<br>
![023](https://github.com/user-attachments/assets/3406e100-7242-49d5-a18b-1f671539f1c2)<br>
[log] と入力して作成<br>
![024](https://github.com/user-attachments/assets/e576d822-ead6-40d3-9efd-3581f40b2ed0)<br>
作成されたら[インポート]クリック<br>
![025](https://github.com/user-attachments/assets/da8e902b-fcd0-4865-85c0-1662ad8e322c)<br>
ファイルの選択<br>
rathena-master\sql-files\logs.sql<br>
![026](https://github.com/user-attachments/assets/9518f6ba-524c-4af6-b583-79413a130dc5)<br>
実行<br>
![027](https://github.com/user-attachments/assets/f6df498d-0fa2-434a-9936-698988647e90)<br>
ずらっと出てきてテーブルメニューに出現したら完了<br><br>
![028](https://github.com/user-attachments/assets/c1c60db2-1cf9-4b1a-adb8-d2daa150de50)<br>
左の[rathenaen]のテーブルクリック<br>
[インポート]クリック<br>
![029](https://github.com/user-attachments/assets/f50ee514-d741-4697-a939-ff6237509a8a)<br>
ファイルの選択<br>
rathena-master\sql-files\main.sql<br>
実行<br>
![031](https://github.com/user-attachments/assets/be747490-fcaa-4526-b9c9-e6aa4005998e)<br>
インポートは正常に完了しました<br>
これで起動可能状態になります<br><br>

6 アカウント作成<br>
![032](https://github.com/user-attachments/assets/c74c7c79-338d-42fa-ae0f-e25867c5bee9)<br>
[rathenaen]テーブルの[login]選択<br>
上にある[挿入]クリック<br><br>
userid		abcdefg<br>
user_pass 	abcdefg<br>
group_id	99	<- GMレベル<br><br>
実行<br>
![033](https://github.com/user-attachments/assets/3e4fd63c-e16f-47ff-8f26-3d77a29f9c8e)<br>
[X] 1行挿入しました<br>
これでアカウント作成完了<br><br>
<br>
7 サーバー起動<br>
![034](https://github.com/user-attachments/assets/a2fa79a0-d1f9-4891-950d-e8f745ac9fc9)<br>
runserver.bat で起動します<br>
map-server char-server login-server web-server が起動します<br>
![035](https://github.com/user-attachments/assets/4e88331d-e7e7-4a6f-b59a-efd230345e85)<br>
テスト環境実行(packetver は自動選択されます)<br>
![036](https://github.com/user-attachments/assets/663fa1fc-4b2d-4f1a-bdad-e70e2ae8d50e)<br>
![037](https://github.com/user-attachments/assets/7e40a15d-48da-4bca-addd-ce3b530d379e)<br>
ログイン完了<br>
<br>
補足事項<br>
2024年環境はログインできますがパケットが未実装なので表示不具合が出ます<br>
イズルードマップがローカルとグローバルでは違うのでスタックが発生します(百尺竿頭セットに対応データが入っているのでエラーは回避できます)<br>
NPC処理を調整するか新しいマップに入れ替える必要があります<br>
他所でリリースしている5 min セットに msgstringable.txt skillinfoz stateicon をdataフォルダの優先読み込みでローカライズされます<br>
iteminfoはそのまま使えますが実装アイテムが違うので差分追加が必要です(iteminfo_makerで定義だけ追加できます)<br>
<br>