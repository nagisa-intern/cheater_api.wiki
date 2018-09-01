# endpoints

## GET /rankings

ページについて、見られた秒数が多い順に5つ返す

## GET /comics_list

普通のマンガ一覧

## GET /comics/:id

対応するidのマンガを返す

## POST /pages/:id

対応するidのページの秒数を増やす

### data

time(integer) millisecond単位の整数

この時間が追加される

### res

- 200 OK -> {}(空のJSON)

# models