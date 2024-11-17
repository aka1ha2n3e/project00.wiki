# 概要
* サーバーの一種
* 環境のみを提供

# 動機
* 環境に合わせてパソコンをセットアップ -> 作業の二重化/リソースの消費
* VM -> 重い

# できること
パソコンとは別で実行環境を構築できる．

# 使い方
## docker
### 準備
1. 事前確認
    1. BIOSでvirtualizationが有効(Windows)
1. インストール
    1. WSLを起動
    1. シェルスクリプトで実行
        1. 下記のシェルスクリプトを.sh形式で作成
        1. chmod -x ${作成した.sh}
        1. sh ${作成した.sh}

```sh
#!/bin/bash

sudo apt install apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64/] https://download.docker.com/linux/ubuntu focal stable"
sudo apt update
apt-cache policy docker-ce
sudo apt install docker-ce

# sudoを求められないようにする
read -p "sudo無しでドッカーを使えるようにしますか？はい[y]いいえ[それ以外]" response
if [[ "$response" == y ]]; then
    sudo usermod -aG docker ${USER}
fi
```

### 操作方法
#### コンテナの作成
```sh
docker container run
```
|オプション|概要|使用例|
|-|-|-|
|--name|コンテナ名を指定|docker container run --name newContainer|
|-p|ポート番号の指定|docker container run -p 8080:80 httpd|
|-d|detach|docker run -d nginx|

#### コンテナの確認
```sh
docker container ls
```
|オプション|概要|使用例|
|-|-|-|
|-a|all|docker container ls -a|
```sh
docker ps
```
|オプション|概要|使用例|
|-|-|-|
|-a|all|docker ps -a|

#### コンテナの停止
```sh
# 例えばIDがc01234であった場合
docker container stop c0
```
|オプション|概要|使用例|
|-|-|-|
|-a|all|docker ps -a|

#### コンテナの削除
```sh
# 例えばIDがc01234であった場合
docker rm c0
```
#### 全コンテナの削除
```sh
docker rm $(docker ps -aq)
```

## DockerCompose
>もしかしたら先の手順でインストールされていないかもしれません.その場合は各自調べてください.

### compose.yamlの書き方

```yaml
services:
    container_name:
        services_type: value # 下図のようなサービスを指定
    # コンテナ内の保存先
    volumes:
        - volumeName: /path
volumes:
    - volumeName: # 保存先.コンテナ用に作成もできる
```
i

|サービス名|概要|
|-|-|
|image|実行環境？よくわからない|
|container_name|コンテナ名|
|enviroment|環境変数|
|working_dir|作業ディレクトリ|
|depends_on|作成に必要なコンテナ|
|volumes|保存用パス|


### 使い方

```sh
# 編集(VS CODE)
code compose.yaml

# コンテナの確認
docker compose ls
# コンテナの作成
docker compose up -d
# コンテナの停止
docker compose stop
# 起動
docker compose run ${イメージ名}
# コンテナの起動
docker compose start

# シェルの立ち上げ
docker cocmpose ${コンテナ名} /bin/bash

# シェルを立ち上げずにコマンド
docker compose exec ${コンテナ名} ${コマンド}
```
![pic](Docker/DockerComposeの使用例.png)
## Dockerfile
### 記法
|オペレート|概要|
|-|-|

# 参考
    Docker&仮想サーバー完全入門 Webクリエイター&エンジニアの作業がはかどる開発構築ガイド
    https://qiita.com/Ganbaruzoi/items/2def501bceb35b6b5863
    https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04-ja