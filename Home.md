# テーブル  
### Userテーブル　　
| id | name | password | win | lose | draw | score |
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| 主キー | ユーザー名(NOT NULL) | パスワード(NOT NULL) | 勝ち数 | 負け数 | 分け数 | スコア |

* passwardは使用しない可能性があります

| アクション | URL | 実行結果 |　body |
|:--:|:--|:--|:--|
| GET | [host]/users.json | Userテーブルのid, name, scoreを、scoreの降順に取得 | |
| GET | [host]/users/show/[:name].json | 指定した:nameを持つユーザーのname, win, lose, draw, scoreを取得 | |
| GET | [host]/users/search/ABC.json | nameカラムに"ABC"という文字列を含むユーザーのname, scoreを取得 | |
| POST | [host]/users.json | ユーザー名とパスワードを指定して新しいアカウントを作成 | {"name":"ABC", "password":"CBA"} |
| PATCH | [host]/users/[:id].json | 指定したidのユーザー名を変更 | {"name": "ABC"} |
| DELETE | [host]/users/[:id].json | 指定したidのユーザーアカウントを削除 | |






### Battleテーブル
| id | applicant | authorizer | wanted | winner | getup |
|:--:|:--:|:--:|:--:|:--:|:--:|
| 主キー | 申込者id(NOT NULL) | 受取者id | 募集中 | 勝者id | 起床時刻(NOT NULL) |

* wanted: trueなら対戦相手募集中、falseなら募集終了
* winner: 初期値はnil、先にアクセスしたユーザーが自分のidを入れる、引き分けなら-1
* getup: 対戦時刻、文字列で扱う。am7時->7:00, pm6時45分->18:45

| アクション | URL | 実行結果 |　body |
|:--:|:--|:--|:--|
| GET | [host]/battles.json | 全対戦レコードを取得 | |
| GET | [host]/battles/show/[:name].json | 指定したnameのユーザーの対戦履歴を取得 | |
| GET | [host]/battles/search/[:time].json | 指定した時刻で対戦相手募集中のレコードを取得 | |
| GET | [host]/battles/fetch/[:name].json | 自分に対して対戦申し込みが来ていないかをチェック | |
| POST | [host]/battles.json | 新規対戦レコードを追加 | {"applicant":"ABC", "getup":"7:00"} |
| POST | [host]/battles/wake.json | 起床アクション | {"id":対戦レコードid, "winner":ユーザーid} |
| DELETE | [host]/battles/[:id].json | 指定したidの対戦レコードを削除 | |





