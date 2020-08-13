APIの仕様をまとめておく．

## GET `/home_timeline`

### Parameter
- `count`: ツイート取得件数．最大200(これを超える値を指定した場合は200に設定される)．

### Response
`tweets` の各要素は [Twitter API/Get Tweet timelines](https://developer.twitter.com/en/docs/tweets/timelines/api-reference/get-statuses-home_timeline) の `Example Response` のオブジェクトが入っている．
```
{
    tweets: [
        {
            "created_at": "Wed Oct 10 20:19:24 +0000 2020",
            "id": 290170347321057,
            "id_str": "290170347321057",
            ...
        },
        {...},
        {...},
    ]
}
```

### Error Response
```
{
    "error": "count must be integer"
}
```
