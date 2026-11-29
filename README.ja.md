# Django REST Framework Blog API

[English](README.md) | **日本語**

Django REST Framework と SQLite で作った、読み取り専用のブログ API です。Next.js(TypeScript)のブログのバックエンドとして作りました。
記事は Django の管理画面で書き、JSON で返します。このリポジトリには API だけが入っています。

| | 技術 |
|---|---|
| API | Django 4.1 / Django REST Framework 3.14 / django-cors-headers |
| データベース | SQLite |
| 画像 | Pillow(`ImageField`。デバッグ時は `/media/` から配信) |

## API

| メソッド | パス | 内容 |
|---|---|---|
| GET | `/api/post/` | 記事の一覧 |
| GET | `/api/post/{id}/` | 記事を1件取得 |

各記事は `title`・`description`・`image`・`content`・`created_at`・`updated_at` を持ちます。
CORS は Next.js の開発サーバー(`http://localhost:3000`)を許可しています。

## 起動方法

```bash
python -m venv env
source env/bin/activate   # Windows: env\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver   # http://127.0.0.1:8000
```

`http://127.0.0.1:8000/admin/` から記事を追加します。

## 設定

| 環境変数 | 内容 |
|---|---|
| `DJANGO_SECRET_KEY` | シークレットキー。`DJANGO_DEBUG` が `True` でない時は必須。デバッグ時に未設定ならランダムなキーを使う |
| `DJANGO_DEBUG` | `True`(既定)または `False` |
