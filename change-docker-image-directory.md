docker image保存先を外部ストレージに変更する

-----

## はじめに

## 動作確認環境

## dockerサービス停止
```shell
$ sudo service docker stop
```

## /var/lib/dockerのデータ退避

```shell
$ sudo mkdir /mnt/extra/docker
$ sudo rsync -aXS /var/lib/docker/. /mnt/extra/docker/
```

## 設定変更
`/etc/docker/daemon.json` でデータ保存先を`/mnt/extra/docker`に設定します．

```json
{
  "graph": "/mnt/extra/docker"
} 
```

## 設定の反映
```shell
$ sudo systemctl daemon-reload
$ sudo service docker start
```

## 動作確認
```shell
$ docker info
```

## 参考URL
- http://blog.callas1900.net/2017/01/varlibdocker.html
- https://sandro-keil.de/blog/docker-daemon-tuning-and-json-file-configuration/