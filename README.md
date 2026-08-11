# 公開サイト（grandpama-site）の中身

App Store Connect が**必須**として求める2つの URL の中身。**このディレクトリの中身をそのまま公開リポジトリへ置く。**

| ページ | 想定 URL | 用途 |
|---|---|---|
| `privacy/index.html` | `https://yuuichi-nemoto-h.github.io/grandpama-site/privacy` | プライバシーポリシー URL（**必須**） |
| `support/index.html` | `https://yuuichi-nemoto-h.github.io/grandpama-site/support` | サポート URL（**必須**） |
| `index.html` | `https://yuuichi-nemoto-h.github.io/grandpama-site/` | 入口。2ページへのリンクだけ |

## 公開のしかた（統制セッション／オーナー）

**公開リポジトリの作成と Pages の設定は D の担当外**（外部公開のためオーナー確認が要る）。

1. 公開リポジトリ `grandpama-site` を作る（**Public**。Private では Pages が無料で使えない）
2. このディレクトリの中身（`index.html` / `privacy/` / `support/`）をリポジトリ直下に置く
3. Settings → Pages → Source を `main` ブランチの `/ (root)` にする
4. 数分後に上表の URL が開くことを確認する

> **`.nojekyll` を置いてある。** 素の HTML なので Jekyll のビルドを通す必要がなく、通すと `_` 始まりのファイル名などで意図しない除外が起きうる。ビルドを挟まない方が事故が少ない。

## なぜ Markdown ではなく素の HTML か

- **URL が確定する。** Jekyll で `privacy.md` を置くと `/privacy.html` になり、`/privacy` にするには front matter で `permalink` を指定するなどの追加設定が要る。`privacy/index.html` なら**設定なしで `/privacy` が出る**。App Store Connect には登録後に URL を入れるので、先に確定させておきたい。
- **審査担当者と利用者の両方が見る。** 高齢の利用者が開く可能性があるので、文字サイズ・コントラスト・折り返しを自分で決められる方がよい。外部の CSS/フォントは読み込まない（アプリ本体が完全オフラインなのに、サイトが外部を叩くのは筋が通らない）。

## 中身を直すとき

- **本文の正本は [docs/legal/privacy-policy.md](../../legal/privacy-policy.md)**。先にそちらを直し、`privacy/index.html` へ反映する。
- 文言は [copy-guide §2](../../design/copy-guide.md) の NG ワード規制がかかる。**効能を断定しない**（「認知症予防」「脳が若返る」等は書かない）。
- 連絡先は `g.s.nemoto@gmail.com`（[appstore-connect-setup §1-3](../appstore-connect-setup.md)。コミット identity の `g.y.` とは別）。
