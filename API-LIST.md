# endpoints

## GET /rankings

ページについて、見られた秒数が多い順に数を返す

### params

- number:int ほしい個数。デフォルトで5個。

### res

type:[page]

sample:https://api.myjson.com/bins/r9xsk

```json
[
  {
    "id": 1,
    "page_number": 1,
    "episode": {
      "id": 1,
      "episode_number": 1,
      "title": "城之内死す"
    },
    "comic": {
      "id": 1,
      "title": "遊戯王",
      "summary": "言わずとしれたやつ",
      "authors": [
        {
          "id": 1,
          "name": "忘れた",
          "info": "プロフ"
        }
      ]
    }
  }
]
```

## GET /comics_list

普通のマンガ一覧

### params

- number:int 個数。デフォルトで6個。

### res

type:[comic]
sample:https://api.myjson.com/bins/rvdec
```json
[
  {
    "id": 1,
    "title": "遊戯王",
    "summary": "言わずとしれたやつ",
    "authors": [
      {
        "id": 1,
        "name": "忘れた",
        "info": "プロフ"
      }
    ]
  }
]
```

## GET /comics/:id

対応するidのマンガを返す

### res

type:comic
sample:https://api.myjson.com/bins/15kcb8
```json
{
  "id": 1,
  "title": "遊戯王",
  "summary": "言わずとしれたやつ",
  "authors": [
    {
      "id": 1,
      "name": "忘れた",
      "info": "プロフ"
    }
  ],
  "episodes": [
    {
      "id": 1,
      "title": "はじまり",
      "episode_number": 1,
      "pages": [
        {
          "id": 1,
          "page_number": 1
        }
      ]
    }
  ]
}
```

## POST /pages/:id

対応するidのページの秒数を増やす

### data

time(integer) millisecond単位の整数

この時間が追加される

### res

- 200 OK -> {}(空のJSON)

# models

?ってのが、あったりなかったりするキーです。
コロンの右側のが型です

## page

- id:int ページの固有ID
- page_numeber:int 対応するエピソードの何ページ目なのか。ゼロからスタートすることに注意！
- ?_episode:episode 対応するエピソード
- ?_comic:comic 対応するマンガ

## episode

- id:int エピソードの固有id
- episode_number:int 対応するマンガの何話目なのか(comic_dataテーブルのepisodeがnullなら-1)
- title:string エピソードのタイトル
- ?comic:comic 対応するマンガ
- ?pages:[page] エピソードに存在するページの一覧

## comic

- id:int マンガの固有id
- title:string マンガのタイトル
- summary:string マンガの紹介文
- ?episodes:[episode] 対応するエピソード
- ?authors:[author] 対応する著者

## author

- id:int 作者の固有id
- name:string 作者名
- info:string 作者紹介文
- ?comics:[comic] 対応するマンガ