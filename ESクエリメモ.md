# Dev Toolsでいろいろ試せる
# Aggregationやrange、filterで役立ちそう
* https://dev.classmethod.jp/server-side/elasticsearch/kibana-support-pipeline-aggregation/
* https://qiita.com/NAO_MK2/items/650e4099ff1504b8a80f
* https://www.elastic.co/guide/jp/elasticsearch/reference/current/gs-executing-aggregations.html
* https://qiita.com/NAO_MK2/items/7cac185abe533b5d8ce4

# 現在から24時間以内の集計
* クエリ
```
GET pytwitter/_search
{
 "size": 0, 
  "query": {
    "range": {
      "created_at": {
        "gte": "now-24h",
        "lte": "now",
        "time_zone": "+09:00"
      }
    }
  },
  "aggs": {
      "by_user":{
        "terms":{
          "field": "user_name"
        }
      }
  }
}

```

* レスポンス
```
{
  "took": 4,
  "timed_out": false,
  "_shards": {
    "total": 5,
    "successful": 5,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": 206,
    "max_score": 0,
    "hits": []
  },
  "aggregations": {
    "by_user": {
      "doc_count_error_upper_bound": 0,
      "sum_other_doc_count": 39,
      "buckets": [
        {
          "key": "WIRED.jp",
          "doc_count": 48
        },
        {
          "key": "Fashion Press",
          "doc_count": 42
        },
        {
          "key": "C CHANNEL 女子のための1分動画",
          "doc_count": 22
        },
        {
          "key": "ITmedia NEWS",
          "doc_count": 15
        },
        {
          "key": "日経ビジネス",
          "doc_count": 12
        },
        {
          "key": "グラブル攻略＠GameWith",
          "doc_count": 7
        },
        {
          "key": "てつや【東海オンエア】",
          "doc_count": 6
        },
        {
          "key": "伊沢拓司",
          "doc_count": 6
        },
        {
          "key": "グランブルーファンタジー",
          "doc_count": 5
        },
        {
          "key": "トミー(水溜りボンド)",
          "doc_count": 4
        }
      ]
    }
  }
}
```