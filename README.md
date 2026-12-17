# Laravel (Todolist)

## 概要

CRUD 操作に慣れることを目的として作成した Laravel の TODO リストアプリです。

## 主な機能

- タスクの追加・編集・削除
- 完了 / 未完了の切り替え
- 目標日の設定

## 使用技術

- Laravel 10
- MySQL
- HTML / CSS（Blade）

## 動作環境

- PHP 8.1 以上（拡張機能 `pdo_mysql` が必要）
- Composer
- MySQL 8.0

※ PHP 8.4.27 / MySQL 8.0.46 で動作確認しています。

## セットアップ

1. リポジトリを clone する

   ```bash
   git clone https://github.com/green-penguin753/Portfolio-Laravel.git
   cd Portfolio-Laravel
   ```

2. 依存パッケージをインストールし、`.env` を作成する

   ```bash
   composer install
   cp .env.example .env
   php artisan key:generate
   ```

3. MySQL にデータベースを作成する

   ```bash
   mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS todolist CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
   ```

4. `.env` の `DB_USERNAME` と `DB_PASSWORD` を、自分の MySQL のユーザー名とパスワードに書き換える

5. テーブルを作成する

   ```bash
   php artisan migrate
   ```

6. 起動する

   ```bash
   php artisan serve
   ```

7. ブラウザで http://localhost:8000 を開いて動作を確認する
