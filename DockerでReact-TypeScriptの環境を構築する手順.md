# 環境構築のゴールの確認

![image](https://user-images.githubusercontent.com/86753910/213895264-2d83a7b4-974f-4945-a87f-43b22e3bf033.png)

# 環境構築の手順

## １．Docker, Nodeのインストール

* Dockerのインストール
   * https://www.docker.com/
* Nodeのインストール
   * https://nodejs.org/ja/download/

## ２．Dockerfile, docker-compose.ymlの作成

```
docker-react-ts-app（プロジェクトフォルダ）
 └┬─ Dockerfile
  └─ docker-compose.yml
```

上記のフォルダ構成を参考に、ファイルを作成する。

* Dockerfile

```
FROM node:14.17.5

ENV LANG=C.UTF-8
ENV TZ=Asia/Tokyo

WORKDIR /usr/src/app
```

※ターミナルで「node -v」を実行することでnodeのバージョンを確認できる。バージョンを「FROM node:○○.○○.○」という形で指定する。
※「ENV LANG=C.UTF-8」は環境変数LANGにC.UTF-8を設定することを意味する。Cは最低限の英語表記を表す。日本語を指定する場合はja_JPだが文字化けを起こすことがある。（参考 https://eng-entrance.com/linux-localization-lang ）
※ENV TZ=Asia/Tokyo」はタイムゾーンをAsia/Tokyoに設定する。

* docker-compose.yml

```
version: '3'

services:
  frontend:
    build: .
    environment:
      - NODE_ENV=development
    volumes:
      - ./:/usr/src/app
    command: sh -c 'cd frontend && yarn start'
    ports:
      - '3000:3000'
    tty: true
```

※version: '3' はdocker-composeで使用するバージョンを定義している。このバージョンによって、docker-compose.ymlの書き方が異なる。
※servicesはアプリケーションを動かすための各要素をネストさせて定義する。上記docker-compose.ymlの場合はfrontendというServiceを定義している。（参考 https://qiita.com/yuta-ushijima/items/d3d98177e1b28f736f04 ）
※commandは「docker-compose up -d」したとき、flontendディレクトリに移動してdevサーバーを起動する
※ttyはコンテナが起動してすぐ終了してしまうのを防ぐ。

## ３．ビルド

Dockerfileが存在するディレクトリで以下のコマンドを実行する

```
docker-compose build
```

※buildコマンドはimageを作成する。コンテナは作成しない。

## ４．TypeScriptで動くReactアプリの作成

```
docker-compose run --rm frontend sh -c 'npx create-react-app frontend --template typescript'
```

# ５．コンテナの実行

```
docker-compose up -d
```