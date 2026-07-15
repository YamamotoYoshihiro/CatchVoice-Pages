# CLAUDE.md

このファイルは、本リポジトリで作業する際の Claude Code (claude.ai/code) 向けガイドです。

## 概要

**CatchVoice-Pages** は、iOS アプリ **CatchVoice**（音声メモ + AI 振り返り）の公式ウェブサイト。GitHub Pages でホストされる**静的サイト**で、ビルドステップ・フレームワーク・依存パッケージは一切ない。素の HTML + 1 つの共有 CSS だけで構成される。

- 公開 URL: `https://yamamotoyoshihiro.github.io/CatchVoice-Pages/`
- 役割: App Store 審査・ユーザー向けの **紹介（トップ）／サポート／プライバシーポリシー** の提供。プライバシーポリシーは日本語が原本で、英語版を併設。
- アプリ本体（Swift / iOS）はこのリポジトリには**含まれない**。ここはマーケ／法務ページ専用。

## ビルド・確認・デプロイ

ビルドは不要。ブラウザで HTML を直接開けばよい。

```sh
# ローカルでプレビュー（相対パスとlangリダイレクトを正しく動かすには
# file:// ではなく HTTP で配信するのが望ましい）
python3 -m http.server 8000
# → http://localhost:8000/ でトップ、/support/、/privacy/ を確認
```

- **デプロイは git push のみ**。`main` への push が GitHub Pages により自動公開される（リポジトリ設定で Pages のソースが構成済み。`.github/workflows` 等のカスタムビルドは無い）。
- Jekyll 素通し（`.nojekyll` も `_config.yml` も無し）。`CNAME` も無し＝デフォルトの `github.io` ドメインで配信。
- **作業ブランチ:** すべての変更は `claude/claude-md-docs-679xht` で行い、同ブランチへ push する（明示の許可なく他ブランチへ push しない）。

## ディレクトリ構成

```
index.html              トップ（紹介・主な機能・使い方・プラン・FAQ）  body.page-home
support/index.html      サポート（連絡先・不具合報告テンプレ・FAQ）     body.page-support
privacy/index.html      プライバシーポリシー（日本語＝原本）            body.page-privacy
privacy/en/index.html   Privacy Policy（英語版）                        body.page-privacy
assets/styles.css       全ページ共有のスタイル（唯一の CSS）
assets/CatchVoice_icon_1024.png   アプリアイコン（favicon / apple-touch / 本文ロゴ兼用）
```

## 規約・アーキテクチャ上の約束

### 1 つの共有 CSS と body-class スコープ
全ページが `assets/styles.css` 1 ファイルを読み込む。ページ固有の見た目は **`<body>` のクラスでスコープ**する（`page-home` / `page-support` / `page-privacy`）。新しいページ固有スタイルは、グローバルセレクタを書き換えず `body.page-xxx ...` の形で追加すること（他ページへの巻き込みを防ぐ）。共通の見た目（`.wrap` `.page-nav` `.hero` `.button` `.card` `.faq` `.section` `.footer` 等）は既存クラスを再利用する。

### 相対パスは階層ごとに正しく
ページの深さで CSS・アイコン・リンクの相対パスが変わる。**ファイルを追加・移動したらここを必ず合わせる**:
- ルート（`index.html`）: `./assets/...`、リンクは `./support/` `./privacy/`
- 1 階層下（`support/`, `privacy/`）: `../assets/...`、リンクは `../` `../support/` `./`
- 2 階層下（`privacy/en/`）: `../../assets/...`、リンクは `../../` `./`

### ナビゲーション（`.page-nav`）
各ページ冒頭に同じ 3 リンク（トップ／サポート／プライバシー）の `nav` を置き、現在ページのリンクに `class="current"` を付ける。ページを増減したら**全ページの nav を揃える**こと。

### 言語切り替え（プライバシーのみ）
日本語 `privacy/` と英語 `privacy/en/` は、`<head>` 内インラインスクリプトで自動振り分けする:
- 優先順位: URL の `?lang=ja|en` → `localStorage("catchvoicePrivacyLanguage")` → ブラウザ言語（`ja` 始まりなら ja、それ以外は en）。
- `?lang=` 指定時は localStorage に保存して次回以降も維持。日本語ページは en と判定したら `./en/` へ、英語ページは ja 指定なら `../?lang=ja` へ `location.replace` する。
- 両ページに `<link rel="alternate" hreflang="ja|en">` を入れて検索エンジンへ対応関係を明示。**hreflang の絶対 URL を変える場合は ja/en 両方を更新**する。

### ローカライズ方針
- サイト本文・コメントは**日本語が基本**（英語版プライバシーは例外で英語）。新しいユーザー向け文言は周囲の言語に合わせる。
- **プライバシーポリシーを変更したら ja と en を必ず両方更新し、内容を一致させる**（en は ja の忠実な訳。法務文書なので片方だけ直さない）。

### 日付・連絡先・事実情報
- プライバシー／サポート各ページに `施行日`・`最終更新日`（`最終更新日：YYYY-MM-DD`）が**本文へ直書き**されている。文面を実質変更したら該当日付を更新し、ja/en で揃える。
- 問い合わせ先メールは **`yoshihiro.app@gmail.com`**（`mailto:` リンク）。
- プラン構成・外部サービス・データの扱いはアプリの実装と整合させる必要がある（現状の記載: プラン **Free / Standard / Pro**、AI 要約は **Google Gemini API**（中継サーバー経由）、文字起こしは **Apple Speech Recognition / Apple Intelligence**、認証・課金は **Firebase（匿名認証・App Check）/ App Store・StoreKit**）。これらの記述を変えるときはアプリ側の挙動と矛盾しないか確認する。

## 変更時のチェックリスト

- [ ] 新規ページは既存ページを雛形にし、`<body class="page-...">`・`.page-nav`（current 付与）・favicon/apple-touch を踏襲したか
- [ ] CSS・アイコン・内部リンクの相対パスが、そのファイルの階層に正しいか
- [ ] ナビの 3 リンクを全ページで揃えたか
- [ ] プライバシーを触ったら ja と en の**両方**を更新し、`最終更新日`/`施行日` を合わせたか
- [ ] ローカルで HTTP 配信して、リンク・lang リダイレクト・レイアウト（スマホ幅含む）を目視確認したか
