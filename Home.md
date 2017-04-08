# テーブル  
### Userテーブル　　
| カラム名 | id | name | password | win | lose | draw | score |
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| カラムの意味 | 主キー | ユーザー名(NOT NULL) | パスワード(NOT NULL) | 勝ち数 | 負け数 | 分け数 | スコア |
| カラムの型 | integer | string | string | integer | integer | integer | integer |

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
| カラム名 | id | applicant_id | authorizer_id | winner_id | getup |
|:--:|:--:|:--:|:--:|:--:|:--:|
| カラムの意味 | 主キー | 申込者id(NOT NULL) | 受取者id | 勝者id | 起床時刻(NOT NULL) |
| カラムの型 | integer | reference | reference | integer | datetime |

* applicant_id: Userテーブルのidカラムを外部キーとする
* authorizer_id: Userテーブルのidカラムを外部キーとする
* ユーザーが削除されると、そのidを保持するBattleレコードは自動で削除される
* winner_id: 初期値はnil、先にアクセスしたユーザーが自分のidを入れる、引き分けなら-1
* getup: 対戦時刻。日付型で扱う。

| アクション | URL | 実行結果 |　body |
|:--:|:--|:--|:--|
| GET | [host]/battles.json | 全対戦レコードを取得 | |
| GET | [host]/battles/show/[:name].json | 指定したnameのユーザーの対戦履歴を取得 | |
| POST | [host]/battles/wake.json | 起床アクション | {"id":対戦レコードid, "winner_id":ユーザーid} |


### Recruitテーブル
| カラム名 | id | applicant_id | authorizer_id | getup |
|:--:|:--:|:--:|:--:|:--:|
| カラムの意味 | 主キー | 申込者id(NOT NULL) | 受取者id | 起床時刻(NOT NULL) |
| カラムの型 | integer | integer | integer | integer | datetime |

対戦募集レコードを管理するテーブル。対戦が成立すればBattleテーブルにレコードが追加され、Recruitテーブルのレコードは削除される


| アクション | URL | 実行結果 |　body |
|:--:|:--|:--|:--|
| GET | [host]/battles.json | 全ての募集をみる | |
| GET | [host]/battles/fetch/[:name].json | 自分に対戦申し込みが来ていないかをチェック | |
| POST | [host]/battles/search/[:name].json | 対戦時刻で検索、「時」単位で抽出する |　｛"getup":{"year":, "month":, "day":, "hour":, "min":, "sec":}} |
| POST | [host]/battles.json | 募集レコードを作成する | {"applicant": "ABC", "authorizer": "CBA", "getup":{"year":, "month":, "day":, "hour":, "min":, "sec":}} |
| POST | [host]/battles/accept.json | 対戦を受け入れる。その後、保存されたBattleレコードをユーザーに渡す | {"applicant": "ABC", "authorizer": "CBA", "getup":{"year":, "month":, "day":, "hour":, "min":, "sec":}} |
| PATCH | [host]/battles/[:id].json | 募集レコードを編集する | {"authorizer": "CBA", "getup":{"year":, "month":, "day":, "hour":, "min":, "sec":}} |
| DELETE | [host]/battles/[:id].json | 募集レコードを削除する | |