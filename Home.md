# テーブル  
### Userテーブル　　
| id | name | password | win | lose | draw | score |
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| 通し番号 | ユーザー名 | パスワード | 勝ち数 | 負け数 | 分け数 | スコア |

* passwardは使用しない可能性があります

| アクション | URL | 実行結果 |　body |
|:--:|:--|:--|:--|
| GET | [host]/users.json | Userテーブルのid, name, scoreを、scoreの降順に取得 | |
| GET | [host]/users/[:id].json | 指定したidを持つユーザーのid, name, win, lose, draw, scoreを取得 | |
| GET | [host]/users/search.json?q=ABC | nameカラムに"ABC"という文字列を含むユーザーのid, name, scoreを取得 | |
| GET | [host]/users/new.json | 新しいアカウントを作る際のテンプレートを取得 | |
| POST | [host]/users.json | 上記のテンプレートを編集したものをPOSTし、新しいアカウントを作成 | new.jsonで取得 |
| PATCH | [host]/users/[:id].json | 指定したidのユーザー名を変更 | {"name": "ABC"} |
| DELETE | [host]/users/[:id].json | 指定したidのユーザーアカウントを削除 | |






### Battleテーブル
| id | applicant | authorizer | condition | flag | result | getup |
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| 通し番号 | 申込者id | 受取者id | 試合状況 | フラグ | 勝者id | 起床時刻 |

* condition: trueなら試合終了もしくは試合中、falseなら申し込み中
* flag: 初期状態でfalse、先にtrueにしたほうが勝ち
* result: 勝った方のユーザーid、引き分けなら-1
* getup: 対戦時刻、文字列で扱う。am7時->7:00, pm6時45分->18:45

| アクション | URL | 実行結果 |　body |
|:--:|:--|:--|:--|
| GET | [host]/battles.json?q=[:id] | 指定したidのユーザーの対戦履歴を取得 | |
| GET | [host]/battles/search.json?q=[:time] | 指定した時刻で対戦相手募集中のカードを取得 | |
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |



