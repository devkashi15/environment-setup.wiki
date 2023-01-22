# 環境構築のゴールの確認

![image](https://user-images.githubusercontent.com/86753910/213894529-83b21bea-b82a-4055-9d49-bee19fac7011.png)

# 環境構築の手順

## 1．Docker, Nodeのインストール

* Dockerのインストール
   * https://www.docker.com/
   * Dockerはコンテナ型の仮想環境。Dockerをインストールして、Dockerの環境の中で開発をすることになる。
* Nodeのインストール
   * https://nodejs.org/ja/download/
   * Dockerで環境構築したり、ライブラリをインストールする為にnodeが必要になる。

## ２．Dockerfile, docker-compose.ymlの作成

```
docker-react-app（プロジェクトフォルダ）
  └┬─ Dockerfile
   └─ docker-compose.yml
```

上記のフォルダ構成を参考に、ファイルを作成する。

* Dockerfile
```
FROM node:14.17.5
WORKDIR /usr/src/app/
```

※ターミナルで「node -v」を実行することでnodeのバージョンを確認できる。バージョンを「FROM node:○○.○○.○」という形で指定する。

* docker-compose.yml

```
version: '3'
services:
  node:
    build:
      context: .
    tty: true
    environment:
      - NODE_ENV=development
    volumes:
    - ./:/usr/src/app
    command: sh -c "cd reactapp && npm start"
    ports:
    - "3000:3000"
```

## ３．ビルド

Dockerfileが存在するディレクトリで以下のコマンドを実行する。
```
docker-compose build
```

※buildコマンドはimageを作成する、コンテナは作成しない。

## ４．Reactアプリの作成

```
docker-compose run --rm node sh -c "npm install -g create-react-app && create-react-app reactapp"
```

## ５．コンテナの実行

```
docker-compose up
```

ここまで完了したらWebブラウザで「 http://localhost:3000/ 」へアクセスする。以下のようにReactのページが起動すれば環境構築完了となる。

![image](https://user-images.githubusercontent.com/86753910/213895159-0fb1c163-e282-4cc9-a980-78d5bcd0157d.png)


