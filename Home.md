Welcome to the pytwitter wiki!

# 環境構築
## pyenv install
EC2ユーザにログイン後pyenvをgitから取得

```
cd ~
git clone git://github.com/yyuu/pyenv.git ~/.pyenv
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
pytwitter/conf/pip_requirements.txtを利用して一括インストール

```
pip install --require pip_requirements.txt 
```