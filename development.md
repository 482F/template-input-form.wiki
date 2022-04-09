# 開発
本稿ではこのリポジトリをクローンして開発を行うための手順を説明します ([参考](https://qiita.com/y-vectorfield/items/b955617712f3b66359f2))  
実際に本稿の手順を試してはいないのでうまくいかない部分に関しては issue 等で相談してください

## node, yarn のインストール
適当に検索して node と yarn をインストールしてください

## フォーク、クローン
GitHub 上でこのリポジトリをフォークし、下記コマンドでクローン、upstream の登録を行います  
ユーザ名 (YOUR-USER-NAME) は各自の GitHub ユーザ名に読み替えてください
```
git clone git@github.com:YOUR-USER-NAME/template-input-form.git
cd template-input-form
git remote add upstream https://github.com/482F/template-input-form.git
```

## 開発用ブランチの作成、移動
下記コマンドでブランチを作成し移動します  
ブランチ名 (BRANCH-NAME) は適当なものを付けてください
```
git checkout -b BRANCH-NAME
```

## ライブラリのインストール
下記コマンドでライブラリのインストールを行います
```
yarn install
```

## ローカルサーバの起動
下記コマンドでローカルサーバを起動します  
起動後に表示される URL (ex. http://localhost:3000) にアクセスすることでブラウザから確認することができます  
また、起動中は src 下のソースコードを変更することでホットリロードが走りブラウザ上にソースコードの内容がリアルタイムで反映されます (ブラウザをリロードしないと変更が反映されない場合もあります)
```
yarn dev
```

## 変更
ソースコードなどを変更し git で適宜 add & commit してください

## Pull Request の作成
変更がまとまったら GitHub 上で Pull Request を作成してください  
Pull Request の作成方法は各自調べてください