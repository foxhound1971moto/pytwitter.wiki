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
```

```