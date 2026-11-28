# auth.su9ai.net

Google Auth Platform（OAuth 同意画面）の本番審査に必要な **アプリケーションのホームページ**、**プライバシーポリシー**、**利用規約** を公開するための GitHub Pages リポジトリです。

このサイトは Jekyll で構築されています。

## ディレクトリ構成

```text
content/              # サイト本文（Markdown）
  index.md
  privacy-policy.md
  terms-of-service.md
  contact.md
_includes/            # 共通パーツ
_layouts/             # レイアウト
assets/               # CSS などの静的ファイル
_config.yml
Gemfile
Gemfile.lock
```

## 公開サイト

<https://auth.su9ai.net/>

## 主なページ

| ページ | URL |
|---|---|
| ホームページ | `/` |
| プライバシーポリシー | `/privacy-policy/` |
| 利用規約 | `/terms-of-service/` |
| お問い合わせ | `/contact/` |

## ローカルでの確認

Ruby/Bundler が入っている場合：

```bash
bundle install
bundle exec jekyll serve
```

Ruby が入っていない場合は Docker でビルドできます：

```bash
docker run --rm -v "$PWD":/app -w /app \
  -v auth_su9ai_bundle:/usr/local/bundle \
  ruby:3.1 bundle install

docker run --rm -p 4000:4000 -v "$PWD":/app -w /app \
  -v auth_su9ai_bundle:/usr/local/bundle \
  ruby:3.1 bundle exec jekyll serve --host 0.0.0.0
```

## カスタマイズが必要な箇所

`_config.yml` と各 Markdown ファイル内のプレースホルダーを、実際のアプリ・運営者情報に置き換えてください。

- `_config.yml`：サイト名・説明・運営者名・問い合わせメールアドレス
- `content/index.md`：サービスの具体的な概要
- `content/privacy-policy.md`：取得するデータ・保存期間など
- `content/terms-of-service.md`：準拠法・管轄など
