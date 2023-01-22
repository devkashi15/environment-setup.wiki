# 開発するアプリについて

* 家計簿アプリ
* CRUD機能は「表示」「追加」「削除」のみ
* ユーザは「支出 or 収入」「年月日」「取引内容」「金額」を入力して「＋」ボタンを押下することでデータが登録される
* 支出、収入それぞれ月単位で折れ線グラフ化する(折れ線グラフ 上:支出 下:収入)
* 見た目は特に装飾していないので各自CSSでカスタマイズすること
* 折れ線グラフはReactライブラリ「Recharts」で各自カスタマイズすること

![image](https://user-images.githubusercontent.com/86753910/213902777-8b1bc93b-87b5-43aa-adc4-a8a4db088cd3.png)

![image](https://user-images.githubusercontent.com/86753910/213902790-9335ada5-cd9e-4010-8a41-41c8d05bc399.png)

# 開発言語/フレームワーク

* フロントエンド
   * React.js
   * TypeScript
* バックエンド
   * Firebase
   * Node.js

※ちなみに今回はFirebaseの無料プランを選択

# 開発手順

## 準備：Node.jsのインストール（まだNode.jsをインストールしていない方のみ）

こちらからNode.jsをインストールする
https://nodejs.org

## 準備：React+TypeScriptアプリの雛形を作成する

* ターミナルにて下記コマンドを実行して、React+TypeScriptアプリの雛形を作成する

※プロジェクト名が「kashikojin1」 の場合

```
npx create-react-app kashikojin1 --template typescript
```

* ターミナルにて、上記で作成したkashikojin1配下のpackage.josnのあるディレクトリで、下記コマンドを実行して、FirebaseのSDKとルーティング用のパッケージをインストールする

```
npm install firebase react-router-dom @types/react-router-dom
```

* React + TypeScriptのアプリを立ち上げてみる

ターミナルにて、package.josnのあるディレクトリで、下記コマンドを実行するとChromeでアプリが起動する。

```
npm run start
```

![image](https://user-images.githubusercontent.com/86753910/213903208-2898fe3e-8d64-4567-84cc-e89c3c935e0e.png)

## 準備：Reactライブラリのインストール

* Material-UIのインストール
```
npm install @mui/material material-ui/core
```

* Rechartsのインストール
```
npm install recharts
```

## 準備：Firebaseのプロジェクトを作成する

* Firebase公式HPからアカウントを作成する
   * https://firebase.google.com/
* Firebaseのプロジェクトを作成する
   * 赤で囲った部分をクリックしてプロジェクトを作成する

![image](https://user-images.githubusercontent.com/86753910/213903507-6a8e8730-c7d0-40cd-9497-12c049df1d64.png)

* Authenticationメニューから認証機能を有効化する（不要かも）
   * 作成したプロジェクトの「Authentication」メニューから「Sign-in method」タブを選択して「メール/パスワード」と「Google」の認証を有効にする。

![image](https://user-images.githubusercontent.com/86753910/213903602-7f7555de-a27a-43eb-933b-b2e2251c7ef6.png)

* ウェブアプリを追加する
   * プロジェクトのホーム画面で「アプリを追加」ボタンをクリックしてWebアプリを追加する。アプリを追加するとFirebaseに接続するためのAPIキー等の情報を取得できる。これらの情報は次に作成するReactアプリで利用する。

![image](https://user-images.githubusercontent.com/86753910/213903887-52004977-ff51-4aab-92db-2dfe5bb5d9ee.png)

![image](https://user-images.githubusercontent.com/86753910/213903907-3b3fc3e7-c7bd-4867-a690-5207ba5c60a2.png)

* Cloud Firestoreにてコレクションとドキュメントを作成する
   * https://reffect.co.jp/react/react-crud-firebase-9#Cloud_Firestore の「Cloud Firestoreのデータベースの作成」を参考にしながらデータベースを作成する

# 実装
