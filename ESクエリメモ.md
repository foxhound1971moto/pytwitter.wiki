# Aggregation
* https://dev.classmethod.jp/server-side/elasticsearch/kibana-support-pipeline-aggregation/
* https://qiita.com/NAO_MK2/items/650e4099ff1504b8a80f


# 現在から24時間以内の集計

* クエリ
```
GET pytwitter/_search
{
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
  "took": 1,
  "timed_out": false,
  "_shards": {
    "total": 5,
    "successful": 5,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": 206,
    "max_score": 1,
    "hits": [
      {
        "_index": "pytwitter",
        "_type": "docs",
        "_id": "2vsu92gBE8lJvr4_u46J",
        "_score": 1,
        "_source": {
          "tweet_id": "1096791338916315136",
          "user_name": "Fashion Press",
          "text": "「あいすまんじゅう 塩バニラ」沖縄県産海塩を使った塩バニラアイス×小豆あんの上品な味わい - https://t.co/miCGEEOS09 https://t.co/tym8sIGwto",
          "favorite_count": "919",
          "retweet_count": "280",
          "is_quote_status": "False",
          "in_reply_to_screen_name": "None",
          "created_at": "2019-02-16 15:20:07"
        }
      },
      {
        "_index": "pytwitter",
        "_type": "docs",
        "_id": "3vsu92gBE8lJvr4_u46J",
        "_score": 1,
        "_source": {
          "tweet_id": "1096786632546701312",
          "user_name": "WIRED.jp",
          "text": "欧米やアジアなど14カ国から集めた水道水を分析した結果、すべての国でマイクロプラスティックが検出された。米国の場合、毎日飲み続けると、1年で7,000個を超える粒子を摂取することになる。（アーカイヴ記事）https://t.co/q7YJ3xZiqU",
          "favorite_count": "61",
          "retweet_count": "48",
          "is_quote_status": "False",
          "in_reply_to_screen_name": "None",
          "created_at": "2019-02-16 15:01:25"
        }
      },
      {
        "_index": "pytwitter",
        "_type": "docs",
        "_id": "4fsu92gBE8lJvr4_u46J",
        "_score": 1,
        "_source": {
          "tweet_id": "1096781271470985216",
          "user_name": "Fashion Press",
          "text": "セサミストリートの「ケーブルバイト ビッグ」エルモが“噛みつく”iPhone用ケーブルアクセサリー - https://t.co/uJpadLJ5M4 https://t.co/2Aviv39bUA",
          "favorite_count": "1089",
          "retweet_count": "328",
          "is_quote_status": "False",
          "in_reply_to_screen_name": "None",
          "created_at": "2019-02-16 14:40:06"
        }
      },
      {
        "_index": "pytwitter",
        "_type": "docs",
        "_id": "4_su92gBE8lJvr4_u46J",
        "_score": 1,
        "_source": {
          "tweet_id": "1096778766611812352",
          "user_name": "WIRED.jp",
          "text": "医療の革新で「不死」を目指すシリコンヴァレーは、世界を本当に救えるかhttps://t.co/m3jOzSZJqr",
          "favorite_count": "18",
          "retweet_count": "6",
          "is_quote_status": "False",
          "in_reply_to_screen_name": "None",
          "created_at": "2019-02-16 14:30:09"
        }
      },
      {
        "_index": "pytwitter",
        "_type": "docs",
        "_id": "5fsu92gBE8lJvr4_u46J",
        "_score": 1,
        "_source": {
          "tweet_id": "1096775193807093760",
          "user_name": "ITmedia NEWS",
          "text": "500RT レジ待ちなし「ローソンスマホペイ」、全国展開へ https://t.co/RomGuWjPwp",
          "favorite_count": "15",
          "retweet_count": "10",
          "is_quote_status": "False",
          "in_reply_to_screen_name": "None",
          "created_at": "2019-02-16 14:15:57"
        }
      },
      {
        "_index": "pytwitter",
        "_type": "docs",
        "_id": "6fsu92gBE8lJvr4_u46J",
        "_score": 1,
        "_source": {
          "tweet_id": "1096771191401074689",
          "user_name": "WIRED.jp",
          "text": "「人種差別」は心身の健康を損なう。たとえ自分以外の人がそれを受けても：研究結果（2016）https://t.co/q6If3ezu1F",
          "favorite_count": "51",
          "retweet_count": "19",
          "is_quote_status": "False",
          "in_reply_to_screen_name": "None",
          "created_at": "2019-02-16 14:00:03"
        }
      },
      {
        "_index": "pytwitter",
        "_type": "docs",
        "_id": "6vsu92gBE8lJvr4_u46J",
        "_score": 1,
        "_source": {
          "tweet_id": "1096770755646443520",
          "user_name": "伊沢拓司",
          "text": """
RT @QuizKnock: 【新着動画】
ひらがなになりきれなかった「変体仮名」当てクイズに挑戦！！
東大生より多く正解できる？？

↓動画はこちら↓
https://t.co/bzaSf4E9eK https://t.co/UdSFAd5dZP
""",
          "favorite_count": "0",
          "retweet_count": "235",
          "is_quote_status": "False",
          "in_reply_to_screen_name": "None",
          "created_at": "2019-02-16 13:58:19"
        }
      },
      {
        "_index": "pytwitter",
        "_type": "docs",
        "_id": "8fsu92gBE8lJvr4_u46J",
        "_score": 1,
        "_source": {
          "tweet_id": "1096761139889766402",
          "user_name": "Fashion Press",
          "text": "「変わる廃墟展」東京・ 名古屋・広島で開催“美しい”廃墟作品＆会場限定グッズ - https://t.co/ULmvom9z3H https://t.co/NH9fZ1NAU1",
          "favorite_count": "2406",
          "retweet_count": "820",
          "is_quote_status": "False",
          "in_reply_to_screen_name": "None",
          "created_at": "2019-02-16 13:20:07"
        }
      },
      {
        "_index": "pytwitter",
        "_type": "docs",
        "_id": "-Psu92gBE8lJvr4_u46J",
        "_score": 1,
        "_source": {
          "tweet_id": "1096755768349487105",
          "user_name": "古川優香",
          "text": """
【超緊張】自分のなりすましに騙されて日本まで来た台湾人に手土産渡しに行ってきました https://t.co/Og0l7n7bzU @YouTubeさんから

情報量おおい動画🙃
""",
          "favorite_count": "2676",
          "retweet_count": "100",
          "is_quote_status": "False",
          "in_reply_to_screen_name": "None",
          "created_at": "2019-02-16 12:58:46"
        }
      },
      {
        "_index": "pytwitter",
        "_type": "docs",
        "_id": "-vsu92gBE8lJvr4_u46J",
        "_score": 1,
        "_source": {
          "tweet_id": "1096751071446237184",
          "user_name": "Fashion Press",
          "text": "映画『窮鼠はチーズの夢を見る』水城せとなの人気コミック実写化、大倉忠義×成田凌の切なく狂おしい恋 - https://t.co/rkMHkBMSDa https://t.co/aPd8F8nigA",
          "favorite_count": "993",
          "retweet_count": "349",
          "is_quote_status": "False",
          "in_reply_to_screen_name": "None",
          "created_at": "2019-02-16 12:40:06"
        }
      }
    ]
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