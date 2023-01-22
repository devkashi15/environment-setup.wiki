# 開発するアプリについて

* CRUDアプリ
* Webページ上で動作する
* ページを閉じてもデータは保持しておくことができる

# 開発言語/フレームワーク

* フロントエンド：React.js + TypeScript
* バックエンド：Firebase

# 開発手順

## React+TypeScriptアプリの雛形を作成する

* ターミナルにて下記コマンドを実行して、React+TypeScriptアプリの雛形を作成する

```
npx create-react-app kashikojin1 --template typescript
```

* ターミナルにて、上記で作成したkashikojin1配下のpackage.josnのあるディレクトリで、下記コマンドを実行して、FirebaseのSDKとルーティング用のパッケージをインストールする

```
npm install firebase react-router-dom @types/react-router-dom
```

* React + TypeScriptのアプリを立ち上げてみる

ターミナルにて、package.josnのあるディレクトリで、下記コマンドを実行するとChromeでアプリが起動する

```
npm run start
```

![image](https://user-images.githubusercontent.com/86753910/213899856-0c8790eb-8c0c-4fcb-9338-92740c8efeed.png)

## Firebaseのプロジェクトを作成する

* Firebaseのアカウントを作成する
* Firebaseのプロジェクトを作成する
* Authenticationメニューから認証機能を有効化する
   * 参考：https://btj0.com/blog/react/firebase-auth/


