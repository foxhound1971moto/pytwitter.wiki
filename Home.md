```
本スクリプトは
AWS上に作成したEC2インスタンスからAmazon ElasticSearch Serviceで作成したElasticSearchインスタンスに対して実行/検証しております。
利用は自由ですが、利用に際していかなる責任を負いません。ご了承ください。

以下に動作環境を構築した際のメモ書きを記載します
```
# 環境構築

## gitプロジェクトダウンロード
EC2ユーザにログイン後本プロジェクトをgitから取得
```
cd ~/environment

■git ssh key登録している場合はgit cloneする
git clone -b develop git@github.com:foxhound1971moto/pytwitter.git

■していない場合はwgetでzipを取得して解凍
wget https://github.com/foxhound1971moto/pytwitter/archive/develop.zip
unzip develop.zip
```
## pyenv install
EC2ユーザにログイン後pyenvをgitから取得

```
cd ~

■git ssh key登録している場合はgit cloneする
git clone git://github.com/yyuu/pyenv.git ~/.pyenv

■していない場合はwgetでzipを取得して解凍
wget https://github.com/pyenv/pyenv/archive/master.zip
unzip master.zip -d .pyenv

■以降共通
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bash_profile
echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bash_profile
echo 'eval "$(pyenv init -)"' >> ~/.bash_profile

source ~/.bash_profile
```

## python 3.7.2 install
```
pyenv install --list
pyenv install 3.7.2
```
■Installing Python-3.7.2... 暫く待つ

以下は無視
```
WARNING: The Python bz2 extension was not compiled. Missing the bzip2 lib?
Installed Python-3.7.2 to /home/ec2-user/.pyenv/versions/3.7.2

■インストール完了後pyenvでインストールしたpythonを利用するように設定
pyenv global 3.7.2

```

## 各種pip install
pytwitter/pip_requirements.txtを利用して一括インストール

```
pip install --require ~/environment/pytwitter/pip_requirements.txt 
```

## 設定ファイル編集
* updateESfromTimeLine.org.confをリネームする

```
mv ~/environment/pytwitter/conf/updateESfromTimeLine.org.conf ~/environment/pytwitter/conf/updateESfromTimeLine.conf
```

* Twitterの認証情報およびAWS上でElastic Searchのアクセスポリシーに登録しているIAMの認証情報を以下項目にセットする
以下の****項目を埋める

```
# 共通設定を定義する
[common]
# デバッグフラグ
DEBUG=0

[twitter]
#
# Twitter APIを利用するための各種パラメータ
#
# max_count           : 一度に取得するTweetの最大数(max:200)
# api_key             : Twitter API Key(consumer_key)
# api_secret          : Twitter API Secret(consumer_secret)
# access_token        : Access Token
# access_token_secret : Access Token Secret
# check_last_updated  : 前回取得idを参照するかどうか(true/flse)
#
max_count=200
api_key=****
api_secret=****
access_token=****
access_token_secret=****
check_last_updated=True

[elasticsearch]
#
# ElasticSearchを利用するための各種パラメータ
#
# host                : AWS Elastic Search Service Host (search-*****)
# access_key          : AWS IAM Role Access Key
# access_key_secret   : AWS IAM Role Access Key Secret
# region              : AWS IAM Role Region
# index               : データ投入先インデックス名
# type                : データ投入先type名 (docs固定)
#

host=****
access_key=****
access_key_secret=****
region=us-east-2
index=pytwitter
type=docs
```

## ElasticSearchインデックス作成
* 上記設定が済んだあと、以下スクリプトを実行しインデックスを作成する
※インデックスのマッピングはconf/createTimeLineIndex.jsonに記載有

```
python3.7 ~/environment/pytwitter/bin/createTimeLineIndex.py

■ログ確認
less ~/environment/pytwitter/log/createTimeLineIndex.log
```
## Tweet収集スクリプトを実行
* 実行する。実行後kibana上のdiscoverで結果を確認する

```
python3.7 ~/environment/pytwitter/bin/updateESfromTimeLine.py

■ログ確認
less ~/environment/pytwitter/log/updateESfromTimeLine.log
```

## crontab設定
上記スクリプト実行が正常に完了したら定期バッジとして実行するためにcrontabを設定する

```
crontab ~/environment/pytwitter/conf/crontab_settings
```

定期バッジを止めたい場合は以下のようにコメントアウトして再実行
```
vi ~/environment/pytwitter/conf/crontab_settings

以下を記載してwq!

-----
MAILTO=""
# updateESfromTimeLineを毎分で定期実行するcron例
# /home/ec2-user/environment配下にpytwitterプロジェクトを配置した例

# */1 * * * * ~/.pyenv/shims/python3.7 ~/environment/pytwitter/bin/updateESfromTimeLine.py
-----

crontab ~/environment/pytwitter/conf/crontab_settings
```

## 以上で設定は完了です。お疲れ様でした。







