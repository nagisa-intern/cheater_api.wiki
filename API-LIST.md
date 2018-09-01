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
sample:https://api.myjson.com/bins/gmx7o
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
      "episode_number": 1
    }
  ]
}
```

## GET /episodes/:id

対応するidのエピソードを返す

### res

type: episode
sample:https://api.myjson.com/bins/xb25g
```json
{
    "id": 1,
    "comic_id": 1,
    "title": "第1話",
    "episode": 1,
    "page_number": 36,
    "pages": [
        {
            "id": 1,
            "page_number": 0,
            "episode": 1,
            "comic": 1,
            "time": 2
        },
        {
            "id": 2,
            "page_number": 1,
            "episode": 1,
            "comic": 1,
            "time": 5
        },
        {
            "id": 3,
            "page_number": 2,
            "episode": 1,
            "comic": 1,
            "time": 0
        },
        {
            "id": 4,
            "page_number": 3,
            "episode": 1,
            "comic": 1,
            "time": 0.8
        },
        {
            "id": 5,
            "page_number": 4,
            "episode": 1,
            "comic": 1,
            "time": 0
        },
        {
            "id": 6,
            "page_number": 5,
            "episode": 1,
            "comic": 1,
            "time": 0
        },
        {
            "id": 7,
            "page_number": 6,
            "episode": 1,
            "comic": 1,
            "time": 0
        },
        {
            "id": 8,
            "page_number": 7,
            "episode": 1,
            "comic": 1,
            "time": 3
        },
        {
            "id": 9,
            "page_number": 8,
            "episode": 1,
            "comic": 1,
            "time": 0
        },
        {
            "id": 10,
            "page_number": 9,
            "episode": 1,
            "comic": 1,
            "time": 0
        },
        {
            "id": 11,
            "page_number": 10,
            "episode": 1,
            "comic": 1,
            "time": 0
        },
        {
            "id": 12,
            "page_number": 11,
            "episode": 1,
            "comic": 1,
            "time": 0
        },
        {
            "id": 13,
            "page_number": 12,
            "episode": 1,
            "comic": 1,
            "time": 0
        },
        {
            "id": 14,
            "page_number": 13,
            "episode": 1,
            "comic": 1,
            "time": 0
        },
        {
            "id": 15,
            "page_number": 14,
            "episode": 1,
            "comic": 1,
            "time": 0
        },
        {
            "id": 19,
            "page_number": 18,
            "episode": 1,
            "comic": 1,
            "time": 0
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