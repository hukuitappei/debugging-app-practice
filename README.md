# debugging-app-practice

## 概要

COACHTECH 教材 Tutorial 10-4「デバッグ ハンズオン演習」で作成した成果物です。  
Laravelを使用してユーザー登録機能を実装し、発生したエラーの原因調査と修正を行いました。

また、登録済みのメールアドレスが再入力された場合に、データベースの重複エラーが表示されないようバリデーションを追加しました。

## 使用技術

- PHP 8.x
- Laravel 10.x
- MySQL
- Laravel Blade
- Eloquent ORM
- Laravel バリデーション
- デバッグツール（`dd()`、`dump()`、`Log`ファサード）

## 実装・修正した内容

### Mass Assignmentエラーへの対応

`User::create()`で値を一括登録できるように、`app/Models/User.php`の`$fillable`へ必要な属性を追加しました。

```php
protected $fillable = [
    'name',
    'email',
    'password',
];
```

### メールアドレスの重複登録への対応

同じメールアドレスを登録した際、次のデータベースエラーが発生していました。

```text
SQLSTATE[23000]: Integrity constraint violation: 1062 Duplicate entry
```

登録処理のバリデーションへ`unique`ルールを追加し、データベースエラーが発生する前に入力エラーとして表示されるよう修正しました。

```php
$validated = $request->validate([
    'name' => ['required', 'string', 'max:255'],
    'email' => ['required', 'email', 'unique:users,email'],
    'password' => ['required', 'string', 'min:8'],
]);
```

これにより、登録済みのメールアドレスが入力された場合はSQLエラーではなく、メールアドレスの重複を知らせるバリデーションエラーが表示されます。

## 学んだこと

- `dd()`や`dump()`を使い、変数の値や処理の流れを確認する方法
- `Log`ファサードを使い、画面上では分からない処理状況をログから調査する方法
- `$fillable`によるMass Assignment対策
- バリデーションによるメールアドレスの重複登録防止

## 動作確認

1. 必要なパッケージをインストールします。

   ```bash
   composer install
   ```

2. `.env.example`をコピーして、`.env`を作成します。

   ```bash
   cp .env.example .env
   ```

3. アプリケーションキーを生成します。

   ```bash
   php artisan key:generate
   ```

4. `.env`にデータベースの接続情報を設定し、マイグレーションを実行します。

   ```bash
   php artisan migrate
   ```

5. 開発サーバーを起動します。

   ```bash
   php artisan serve
   ```

6. ブラウザで次のURLへアクセスします。

   ```text
   http://127.0.0.1:8000
   ```

## 確認項目

- 正しい入力内容でユーザー登録が完了すること
- 必須項目が空の場合にバリデーションエラーが表示されること
- 登録済みのメールアドレスを入力すると、重複を知らせるエラーが表示されること
- メールアドレスの重複時に`SQLSTATE[23000]`が表示されないこと
