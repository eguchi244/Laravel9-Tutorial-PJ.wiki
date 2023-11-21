# Laravel入門 - Laravelを使ってみよう!

## 概要
Laravel9のチュートリアル（Laravel入門 - Laravelを使ってみよう!）の開発をするレポジトリーです。  
具体的な開発内容は下記のZennの書籍をご覧ください。  
[Laravel入門 - Laravelを使ってみよう!](https://zenn.dev/eguchi244_dev/books/laravel-tutorial-books)

## 目的＆内容
開発中の ToDoApp(ToDoListアプリ) を Docker による Laravel9 の環境構築を実施します。  
この README は Github から環境構築するための手順を記載したものです。

## システム構成
【システム構成】
* フレームワーク ： Laravel Framework 9.x.x(LaravelMix)
* データベース ： MYSQL 5.7.36
* DB管理ツール ： phpMyAdmin latest
* PHP ： PHP 8.0.x
* Nginx ： Nginx latest
* Node.js ： node 14.18-alpine
* mail ： mailhog latest

【ディレクトリ構成】
```
Laravel9-Tutorial-PJ（ルートディレクトリ）
├── docker-compose.yml
├── docker 
│   ├── php 
│   │   ├── Dockerfile 
│   │   └── php.ini 
│   └── nginx 
│       └── default.conf 
├── phpMyAdmin
└── src 
    └──  Laravel9TaskList
```

## 前提条件
PCに下記がインストールと設定がされていること。

* Linux/Unix開発環境
   * Windows ： WSL2（Ubuntu）, Curl
   * Mac ： HomeBrew
* Docker, Docker-compose
* PHP
  * デフォルトでインストールされる7.x.xでOK（8.0以上推奨）
  * WSL2の場合は php-domライブラリ, php-mysqlライブラリ もインストールする
  ```
  # WindowsでWSL2の場合は下記をインストールしておく
  # インストールコマンド
  sudo apt install -y php php-dom php-curl php-mysql
  ```
* composer
* npm 

## 環境構築
任意の作業フォルダ内で下記を実施してください。

1. GitHubよりプロジェクトをダウンロードする
```
$ git clone https://github.com/eguchi244/Laravel9-Tutorial-PJ.git
$ cd Laravel9-Tutorial-PJ
```
2. Dockerをビルドする
```
$ docker-compose up -d
```
3. Laravel(PHP)のセットアップをする
```
# PHPコンテナにログインする
$ docker-compose exec php bash
root@~# cd Laravel9TaskList
# Composer（PHPパッケージ）をインストールしてVenderフォルダを作成する
root@~# composer install
# .env.example ファイルをコピーして .env ファイルを生成する
root@~# cp .env.example .env
# キージェネレートする
# これを行わないと起動時に「No application encryption key has been specified.」エラーが表示される
root@~# php artisan key:generate
# インストールの確認をする
root@~# php artisan --version
# 念の為に権限を与える
# PermissionDeniedエラーがでる場合の対処方法
root@~LaravelReactProject # chown www-data ./ -R
# PHPコンテナからログアウトする
root@~# exit
```
4. ポートが競合する場合は 必要に応じて .env ファイルを編集する
- ポートが競合する場合は下記のような書き方で競合しないポートに書き換えてください
```
APP_URL=http://localhost:8880
APP_PORT=8880
```
- .env を書き換えてる場合は再度ターミナルでキージェネレートする
```
# PHPコンテナにログインする
$ docker-compose exec php bash
root@~# cd Laravel9TaskList
# キージェネレートする
root@~# php artisan key:generate
# PHPコンテナからログアウトする
root@~# exit
```
5. JSモジュールのセットアップをする
```
# nodeコンテナにログインする
$ docker-compose exec node /bin/sh
root@~# cd Laravel9TaskList
# 各種loaderをインストールするために npm をビルドする
root@~# npm install && npm run dev
# インストールされたJSモジュールを全部消す
root@~# rm -rf node_modules
# インストールされたJSモジュールのバージョン情報を消す
root@~# rm -rf package-lock.json
# npmのキャッシュをクリアする
root@~# npm cache clear --force
# npm(jsモジュール)を再インストールして実行する
root@~# npm install && npm run dev
# nodeコンテナからログアウトする
root@~# exit
```
5. migrationとSeeederを実行する
```
# PHPコンテナにログインする
$ docker-compose exec php bash
root@~# cd Laravel9TaskList
# migrationを実行する
root@~# php artisan migrate:fresh
# Seeederを実行する
root@~# php artisan db:seed
# PHPコンテナからログアウトする
root@~# exit
```
6. データーベースを確認する
```
# DBコンテナにログインする
$ docker-compose exec db bash
# MySQLにログインする(.envでアカウントを確認する)
root@~# mysql -u <ユーザー名> -p -p --default-character-set=utf8mb4
Enter password: <DBのパスワードを入力> 
# DBを確認する
mysql> show databases;
# DBを選択する
mysql> use mysql_test_db;
# テーブルを確認する
mysql> SHOW TABLES;
# foldersテーブルのデータを確認する
mysql> SELECT * FROM folders;
# tasksテーブルのデータを確認する
mysql> SELECT * FROM tasks;
# MySQLからログアウトする
mysql>quit
# DBコンテナからログアウトする
root@~# exit
```

## 動作確認
1. ブラウザでLaravelのデフォルトページの表示を確認する  
ブラウザに [http://localhost/](http://localhost/) でアクセスして表示されればOKです。
2. ToDoAppのログインテスト  
ブラウザに [http://localhost/login](http://localhost/login) でアクセスしてログインする
- Seeder または 会員テストデータ（Zenn記事）のユーザーアカウントを確認してログインしてください
3. phpMyAdmin（DB管理ツール）　の表示を確認する  
ブラウザに [http://localhost:8080](http://localhost:8080) でアクセスして表示されればOKです。
4. Mailhog（メールテストサーバ）の表示を確認する   
ブラウザに [http://localhost:8025](http://localhost:8025) でアクセスして表示されればOKです。

## 今後の作業について
Laravelの導入トレーニングである Zenn の記事に沿って作業を実施してください。  
[Laravel入門 - Laravelを使ってみよう!](https://zenn.dev/eguchi244_dev/books/laravel-tutorial-books)