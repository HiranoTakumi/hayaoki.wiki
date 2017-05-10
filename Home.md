# テーブル  
### Userテーブル　　
| カラム名 | id | name | win | lose | draw | score |
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| カラムの意味 | 主キー | ユーザー名(NOT NULL) | 勝ち数 | 負け数 | 分け数 | スコア |
| カラムの型 | integer | string | integer | integer | integer | integer |


| アクション | URL | 実行内容 |　BODY | RETURN(成功時) | RETURN(失敗時) |
|:--:|:--|:--|:--|:--|:--|
| GET | [host]/<br>users.json | Userテーブルのname, scoreを、scoreの降順に取得 | | {<br>"name":"ABC", <br> "score":9<br>}... | NULL |
| GET | [host]/<br>users/<br>show/<br>[:name].json | 指定したnameを持つユーザーのname, win, lose, draw, scoreを取得 | | {<br>"name": "ABC",  <br>"win":10,<br> "lose":5,<br> "draw":1,<br> "score":9<br>} | "The user "ABC" was not found." |
| GET | [host]/<br>users/<br>search/<br>ABC.json | nameカラムに"ABC"という文字列を含むユーザーのname, scoreを取得 | | {<br>"name":"ABC", <br>"score":9<br>}... | NULL |
| POST | [host]/<br>users.json | ユーザー名とパスワードを指定して新しいアカウントを作成 | {<br>"name":"ABC"<br>} | {<br>"id":4, <br>"name":"ABC"<br>} | "Create failed!" |
| PATCH | [host]/<br>users/<br>[:id].json | 指定したidのユーザー名、パスワードを変更 | {<br>"name": "ABC"<br>} | {<br>"id":4, <br>"name":"ABC"<br>} | "Update failed!" |
| DELETE | [host]/<br>users/<br>[:id].json | 指定したidのユーザーアカウントを削除 | | "User deleted!" | "Delete failed!" |






### Battleテーブル
| カラム名 | id | applicant_id | authorizer_id | result | getup |
|:--:|:--:|:--:|:--:|:--:|:--:|
| カラムの意味 | 主キー | 申込者id(NOT NULL) | 受取者id(NOT NULL) | 対戦結果 | 起床時刻(NOT NULL) |
| カラムの型 | integer | reference | reference | integer | datetime |

* applicant_id: Userテーブルのidカラムを外部キーとする
* authorizer_id: Userテーブルのidカラムを外部キーとする
* ユーザーが削除されると、そのidを保持するBattleレコードは自動で削除される
* result: 初期値はnil、applicantの勝利で1、authorizerの勝利で-1、引き分けで0
* getup: 対戦時刻。日付型で扱う。

| アクション | URL | 実行内容 |　BODY | RETURN(成功時) | RETURN(失敗時) |
|:--:|:--|:--|:--|:--|:--|
| GET | [host]/<br>battles.json | 全対戦レコードを新しいものから取得 | | {<br>"id":90,<br> "applicant":"ABC",<br> "authorizer":"CBA",<br> "result":1,<br> "getup":"2017-05-05T20:06:00.000+09:00",<br> "created_at":"2017-04-19T18:29:17.000+09:00",<br> "updated_at":"2017-04-19T18:29:17.000+09:00"<br>}... | NULL |
| GET | [host]/<br>battles/<br>show/<br>[:name].json | 指定したnameのユーザーの対戦履歴を取得 | | {<br>"id":90,<br> "applicant":"ABC", <br>"authorizer":"CBA",<br> "result":1,<br> "getup":"2017-05-05T20:06:00.000+09:00",<br> "created_at":"2017-04-19T18:29:17.000+09:00",<br> "updated_at":"2017-04-19T18:29:17.000+09:00"<br>}... | NULL |
| POST | [host]/<br>battles/<br>wake.json | 起床アクション | {<br>"id":90(対戦レコードid),<br> "winner_id":4(ユーザーid)<br>} | "You win!"(勝ち) or<br> "You lose."(負け) or<br> "Draw game!"(引き分け) | "You got up too earlier."<br>(起床時刻よりも早い時) |


### Recruitテーブル
| カラム名 | id | applicant_id | authorizer_id | getup |
|:--:|:--:|:--:|:--:|:--:|
| カラムの意味 | 主キー | 申込者id(NOT NULL) | 受取者id | 起床時刻(NOT NULL) |
| カラムの型 | integer | references | integer | integer | datetime |

* 対戦募集レコードを管理するテーブル。対戦が成立すればBattleテーブルにレコードが追加され、Recruitテーブルのレコードは削除される
* applicant_id: Userテーブルのidカラムを外部キーとする

| アクション | URL | 実行結果 |　BODY | RESULT(成功時) | RESULT(失敗時) |
|:--:|:--|:--|:--|:--|:--|
| GET | [host]/<br>recruits.json | 対戦相手を指定していない募集をみる | | {<br>"id":3,<br>"applicant":"ABC",<br>"getup":"2017-05-05T20:18:00.000+09:00",<br>"created_at":"2017-04-13T13:18:50.000+09:00"<br>,"updated_at":"2017-04-13T13:18:50.000+09:00"<br>}... | NULL |
| GET | [host]/<br>recruits/<br>fetch/<br>[:name].json | 自分に対戦申し込みが来ていないかをチェック | | {<br>"id":3,<br>"applicant":"ABC"<br>,"getup":"2017-05-05T20:18:00.000+09:00"<br>,"created_at":"2017-04-13T13:18:50.000+09:00"<br>,"updated_at":"2017-04-13T13:18:50.000+09:00"<br>}... | NULL |
| GET | [host]/<br>recruits/<br>check/<br>[:id].json | 自分が対戦を申し込んだかをチェック | | ある時:<br>true | ない時:<br>false |
| POST | [host]/<br>recruits/<br>show.json | 対戦申し込みが成立したかどうかを見る | {<br>"id":3(募集レコードid),<br> "applicant_id":1<br>} | 対戦成立時:対戦レコードを返す<br>{<br>"id":93,<br> "applicant":"ABC",<br> "authorizer":"CBA",<br> "result":NULL,<br> "getup":"2017-05-05T20:06:00.000+09:00",<br> "created_at":"2017-04-19T18:29:17.000+09:00",<br>"updated_at":"2017-04-19T18:29:17.000+09:00"<br>} | 募集中:<br>"still recruiting..." |
| POST | [host]/<br>recruits/<br>search.json | 対戦時刻で検索、「時」単位で抽出する |　｛<br>"getup":<br>{"year":2017,<br> "month":5,<br> "day":5,<br> "hour":7<br>}<br>} | {<br>"id":6,<br>"applicant":"ABC",<br>"getup":"2017-05-05T7:30:00.000+09:00",<br>"created_at":"2017-04-13T13:18:50.000+09:00",<br>"updated_at":"2017-04-13T13:18:50.000+09:00"<br>}... | NULL |
| POST | [host]/<br>recruits.json | 募集レコードを作成する | {<br>"applicant": "ABC",<br> "authorizer": "CBA",<br> "getup":<br>{"year":2017,<br> "month":5,<br> "day":5,<br> "hour":8,<br> "min":0<br>}<br>} | {<br>"id":14,<br>"applicant":"ABC",<br>"authorizer":"CBA",<br>"getup":"2017-05-05T08:00:00.000+09:00",<br>"created_at":"2017-04-25T11:26:55.000+09:00",<br>"updated_at":"2017-04-25T11:26:55.000+09:00"<br>} | "Save failed!" |
| POST | [host]/<br>recruits/<br>accept.json | 対戦を受け入れる。その後、保存されたBattleレコードをユーザーに渡す | {<br>"id":1(募集レコードid),<br>"authorizer": "CBA"<br>} | {<br>"id":93,<br> "applicant":"ABC",<br> "authorizer":"CBA",<br> "result":NULL,<br> "getup":"2017-05-05T20:06:00.000+09:00",<br> "created_at":"2017-04-19T18:29:17.000+09:00",<br>"updated_at":"2017-04-19T18:29:17.000+09:00"<br>} | "Acception failed!" |
| PATCH | [host]/<br>recruits/<br>[:id].json | 募集レコードを編集する | {<br>"authorizer":"CBA",<br> "getup":<br>{"year":2017,<br> "month":5,<br> "day":5,<br> "hour":8,<br> "min":30<br>}<br>} | {<br>"id":14,<br>"applicant":"ABC",<br>"authorizer":"CBA",<br>"getup":"2017-05-05T08:30:00.000+09:00"<br>,"created_at":"2017-04-25T11:26:55.000+09:00",<br>"updated_at":"2017-04-25T11:26:55.000+09:00"<br>} | "Update failed!" |
| DELETE | [host]/<br>recruits/<br>[:id].json | 募集レコードを削除する | | "Recruit deleted!" | "Delete failed!" |


[リンク](http://github.com/HiranoTakumi/hayaoki/wiki/test1)