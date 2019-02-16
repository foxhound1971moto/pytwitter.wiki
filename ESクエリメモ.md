# Dev Toolsでいろいろ試せる
# Aggregationやrange、filterで役立ちそう
* https://dev.classmethod.jp/server-side/elasticsearch/kibana-support-pipeline-aggregation/
* https://qiita.com/NAO_MK2/items/650e4099ff1504b8a80f
* https://www.elastic.co/guide/jp/elasticsearch/reference/current/gs-executing-aggregations.html
* https://qiita.com/NAO_MK2/items/7cac185abe533b5d8ce4

# (追記)採用クエリ
* クエリ
boolクエリで検索条件に任意の期間(例だと1日)とリツイート以外を指定し、aggs(aggregation)でuser_name単位で集計するようにしている
```
{
 "size": 0, 
  "query": {
    "bool":{
      "must":[
        {
          "range": {
            "created_at": {
              "gte": "now-24h",
              "lte": "now",
              "time_zone": "+09:00"
            }
          }
        },
        {
          "term": {
              "is_quote_status": "False"
          }
        }
      ]
    }
  },
  "aggs": {
      "user_name_aggs":{
        "terms":{
          "field": "user_name"
        }
      }
  }
}

* レスポンス
aggregations以降を使う。判定自体はスクリプトかまさないと無理っぽい
```
{
  "took": 7,
  "timed_out": false,
  "_shards": {
    "total": 5,
    "successful": 5,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": 199,
    "max_score": 0,
    "hits": []
  },
  "aggregations": {
    "user_name_aggs": {
      "doc_count_error_upper_bound": 0,
      "sum_other_doc_count": 34,
      "buckets": [
        {
          "key": "WIRED.jp",
          "doc_count": 47
        },
        {
          "key": "Fashion Press",
          "doc_count": 42
        },
        {
          "key": "C CHANNEL 女子のための1分動画",
          "doc_count": 23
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
          "key": "伊沢拓司",
          "doc_count": 6
        },
        {
          "key": "グランブルーファンタジー",
          "doc_count": 5
        },
        {
          "key": "てつや【東海オンエア】",
          "doc_count": 4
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

```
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

## 更に上記のtweet数 1以上20以下のユーザを抽出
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
      "user_name_aggs":{
        "terms":{
          "field": "user_name",
          "size":100
        },
        "aggs": {
          "user_name_bucket": {
            "bucket_selector": {
              "buckets_path": {
                "tweet_count": "_count"
              },
              "script": "params.tweet_count >= 1 && params.tweet_count <= 20 "
            }
          }
        }
        }
  }
}

```
* レスポンス
```
{
  "took": 20,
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
    "user_name_aggs": {
      "doc_count_error_upper_bound": 0,
      "sum_other_doc_count": 0,
      "buckets": [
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
        },
        {
          "key": "【公式】OVERHIT",
          "doc_count": 3
        },
        {
          "key": "どうぶつの森 ポケットキャンプ",
          "doc_count": 3
        },
        {
          "key": "はじめしゃちょー（hajime）",
          "doc_count": 3
        },
        {
          "key": "ゆきりぬ✌️🌷",
          "doc_count": 3
        },
        {
          "key": "ゆめまる[東海オンエア]",
          "doc_count": 3
        },
        {
          "key": "カンタ(水溜りボンド)",
          "doc_count": 3
        },
        {
          "key": "虫眼鏡【東海オンエア】",
          "doc_count": 3
        },
        {
          "key": "かわにしみき🐾",
          "doc_count": 2
        },
        {
          "key": "りょう【東海オンエア】",
          "doc_count": 2
        },
        {
          "key": "古川優香",
          "doc_count": 2
        },
        {
          "key": "牛沢",
          "doc_count": 2
        },
        {
          "key": "HIKAKIN😎ヒカキン 【YouTuber】",
          "doc_count": 1
        },
        {
          "key": "SEIKIN",
          "doc_count": 1
        },
        {
          "key": "あやなん♡",
          "doc_count": 1
        },
        {
          "key": "こばしり。",
          "doc_count": 1
        },
        {
          "key": "てんちむ†",
          "doc_count": 1
        },
        {
          "key": "としみつ【東海オンエア】",
          "doc_count": 1
        },
        {
          "key": "キヨ",
          "doc_count": 1
        },
        {
          "key": "寝る子",
          "doc_count": 1
        },
        {
          "key": "消滅都市0. 公式＠ギーク",
          "doc_count": 1
        },
        {
          "key": "＠小豆🐶🌷",
          "doc_count": 1
        }
      ]
    }
  }
}
```
