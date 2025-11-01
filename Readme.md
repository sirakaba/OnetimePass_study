# 目標
dockerを使用して二段階認証のアプリケーションサイトを作成する
http://localhost:8080/

# 環境
PHP-FPM + Nginx + MariaDB + Composer + Node

# dockerの起動方法

## 1. コンテナの起動

```shell
$ docker-compose up -d --build
```

## 2. コンテナの停止

```shell
$ docker-compose down
```


##　履歴

2025/03/01 PHP導入
2025/09/06 認証機能の確認(TOTPのQRコード画面の表示まで学習)
2025/11/01 環境の作成

次回　環境の作成（2）


## 参考資料
https://blog.apar.jp/program/12741/
