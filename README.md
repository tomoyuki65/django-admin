# Djangoによる管理画面のサンプル
Pythonのフレームワーク「Django」で管理画面を作成するサンプルです。  
  
<br />
  
## 要件
Python: 3.14.0  
Django: latest（6.0）  
psycopg[binary]: latest（3.3.2）  
  
### - 開発用 -  
ruff: latest  
  
<br />
  
## ローカル開発環境構築
### 1. 環境変数ファイルをリネーム
```
cp ./.env.example ./.env
```  
  
### 2. コンテナのビルドと起動
```
docker compose build --no-cache
docker compose up -d
```  
  
### 3. 管理画面用のマイグレーションを実行
```
docker compose exec django poetry run python ./src/manage.py migrate
```
> ※初回およびモデル追加時に実行必要
  
### 4. 管理画面用のスーパーユーザーを作成
```
docker compose exec django poetry run python ./src/manage.py createsuperuser
```
> ※コマンド実行後、ユーザー名パスワードを入力して作成して下さい。（メールアドレスは未入力でスキップOK）
  
### 5. ブラウザで管理画面を開く
ブラウザから「http://localhost:8000/admin 」で管理画面を開けます。  
  
### 6. コンテナの停止・削除
```
docker compose down
```  
> ※ボリュームも合わせて削除したい場合は、オプション「-v」を付けて実行して下さい。
  
<br />
  
## コード修正後に使うコマンド
ローカルサーバー起動中に以下のコマンドを実行可能です。  
  
### 1. フォーマット修正
```
docker compose exec django poetry run ruff format .  
docker compose exec django poetry run ruff check . --select I --fix  
```  
  
### 2. 静的コード解析
```
docker compose exec django poetry run ruff check .  
```  
  
<br />
  
## DBからスキーマを取得するコマンド
後からDBに新規テーブルを追加した際などは、以下のコマンドでDBスキーマ情報を取得し、既存のモデル用ファイル「src/myapp/models.py」に手動で追加して下さい。  
```
docker compose exec django poetry run python ./src/manage.py inspectdb > ./src/myapp/tmp_models.py
```
  
<br />
  
## 参考記事  
[・PythonのDjangoで管理画面を開発する方法まとめ](https://tomoyuki65.com/how-to-develop-an-admin-interface-using-django-in-python)  
  