APIの仕様をまとめておく．

## Get Timeline
### METHOD
`GET`
### URL
`/home_timeline`

### Response
`tweets` の各要素は [Twitter API/Get Tweet timelines](https://developer.twitter.com/en/docs/tweets/timelines/api-reference/get-statuses-home_timeline) の `Example Response` のオブジェクトが入っている．
```
{
    tweets: [
        {...},
        {...},
        {...},
    ]
}
```