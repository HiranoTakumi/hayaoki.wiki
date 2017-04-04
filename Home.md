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
| id | applicant | authorizer | condition | flag | result | getup |
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| 主キー | 申込者id(NOT NULL) | 受取者id | 試合状況 | フラグ | 勝者id | 起床時刻(NOT NULL) |

* condition: trueなら試合終了もしくは試合中、falseなら申し込み中
* flag: 初期状態でfalse、起床時刻を迎えた後にクライアントはflagを確認し、falseならtrueにする。先にtrueにしたほうが勝ちで、すでにtrueになっていれば負け
* result: 勝った方のユーザーid、引き分けなら-1
* getup: 対戦時刻、文字列で扱う。am7時->7:00, pm6時45分->18:45

| アクション | URL | 実行結果 |　body |
|:--:|:--|:--|:--|
| GET | [host]/battles/show/[:name].json | 指定したnameのユーザーの対戦履歴を取得 | |
| GET | [host]/battles/search/[:time].json | 指定した時刻で対戦相手募集中のカードを取得 | |
| POST | [host]/battles.json | 新規対戦レコードを追加 | {"applicant":"ABC", "getup":"7:00"} |
| DELETE | [host]/battles/[:id].json | 指定したidの対戦レコードを削除 | |




