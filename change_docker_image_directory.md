# docker image保存先を外部ストレージに変更する

## はじめに

通常、docker imageは`/var/lib/docker`以下に保存されますが、Dockerの使い方によっては容量に余裕がある別ストレージに保存したいということもあります。ここではdocker image保存先を外部ストレージに変更する方法をまとめます。

## 動作確認環境

筆者は以下の環境で動作確認しました。

- OS : Ubuntu 22.04 64 bit
- Docker Engine : v23.0.4

## dockerサービス停止

設定変更を行う前にdockerのサービスを停止させます。

```shell
$ sudo service docker stop
$ sudo systemctl stop docker.socket
```

## /var/lib/dockerのデータ退避

これまでのデータは`/var/lib/docker`に残っているので外部ストレージにデータを退避します。  
以降の説明では`/mnt/extra`に外部ストレージがマウントされていることとします。

```shell
$ sudo mkdir /mnt/extra/docker
$ sudo rsync -aXS /var/lib/docker/. /mnt/extra/docker/
```

## 設定変更

`/etc/docker/daemon.json`に設定を記述することでdocker imageのデータ保存先を`/mnt/extra/docker`に設定します。  
Docker Engineのバージョンによって設定方法が異なる点に注意が必要です。

### Docker Engine 20.10以前

`/etc/docker/daemon.json`に以下のような記述を行い、docker imageのデータ保存先を`/mnt/extra/docker`に設定します。

```json
{
  "graph": "/mnt/extra/docker"
} 
```

### Docker Engine 23.0以降

`/etc/docker/daemon.json`に以下のような記述を行い、docker imageのデータ保存先を`/mnt/extra/docker`に設定します。  
<https://docs.docker.com/engine/release-notes/23.0/#removed>に

> Remove the `-g` and `--graph` daemon options in favor of `--data-root`.

とあるようにgraphオプションが削除されたため、`graph`ではなく`data-root`を指定する必要があります。

```json
{
  "data-root": "/mnt/extra/docker"
} 
```

## 設定の反映

これまでの設定を反映するために以下のコマンドを実行し、デーモンをリロードしてdockerサービスを起動します。

```shell
$ sudo systemctl daemon-reload
$ sudo service docker start
```

## 動作確認

```shell
$ docker info | grep "Docker Root Dir"
```

と実行して

```shell
Docker Root Dir: /mnt/extra/docker
```

となっていれば設定が正しく反映できていることがわかります。

## 不要ファイルの削除

これまでの設定で`/var/lib/docker`は不要になったので削除しておきます。

```shell
$ sudo rm -rf /var/lib/docker
```

## 参考URL

- http://blog.callas1900.net/2017/01/varlibdocker.html
- https://sandro-keil.de/blog/docker-daemon-tuning-and-json-file-configuration/
- https://docs.docker.com/engine/release-notes/23.0/#removed