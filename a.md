HelloMapp.データ管理
======================
[HelloMapp.Scraping](https://github.com/iwasawamanabu/hellomapp.scraping)で取得したデータを登録・管理  
そのほか、ユーザ、各種情報の登録・管理

管理データ一覧
------
・チェーン店  
・チェーン店.各店舗  
・ユーザ  
・API用トークン

タスク
------
- [x] ユーザ登録
- [x] 新規データ確認＆登録
- [x] 更新データ確認＆登録
- [ ]更新情報比較 
- [ ] 更新対象アラート表示
- [ ] 登録済みデータ確認＆修正
- [ ] データ削除1
- [ ] 登録時メール配信
- [x] 登録店舗リスト返却API
- [ ] 緯度経度付リクエスト返却API（アプリから呼び出し）
- [ ] 画面レイアウト調整（いわタスク）
- [ ] 登録画面チェックボックスJS処理（いわタスク）

テスト用id, pass, token
------
id : test@test.test  
pw : test  
token : def4a0c67c2eaeb71767a76c97520432


URL一覧
------
ユーザ登録  
[http://hellomapp.t39.jp/App/users/signup](http://hellomapp.t39.jp/App/users/signup)  
  
ログアウト  
[http://hellomapp.t39.jp/App/users/logout](http://hellomapp.t39.jp/App/users/logout)  
  
データアップロード  
[http://hellomapp.t39.jp/App/work_stores/upload_json](http://hellomapp.t39.jp/App/work_stores/upload_json)  
  
登録店舗リスト返却API  
[http://hellomapp.t39.jp/App/apis/store_list.json?msid=1&t=def4a0c67c2eaeb71767a76c97520432](http://hellomapp.t39.jp/App/apis/store_list.json?msid=1&t=def4a0c67c2eaeb71767a76c97520432)
