# AI LP Showcase

AI と Codex で作成した、架空店舗向けランディングページのモック集です。

GitHub Pages で公開しやすいように、ルートの `index.html` を一覧ページにし、各LPを個別フォルダーに分けています。

## Pages

| デモ | 入口 |
| --- | --- |
| AI LP Showcase 一覧 | [`index.html`](index.html) |
| 地方パーソナルジム「KOMOREBI TRAINING」 | [`personal-gym-lp/index.html`](personal-gym-lp/index.html) |
| 地方ベーカリー「MUGI TO ASA」 | [`bakery-lp/index.html`](bakery-lp/index.html) |
| 和菓子屋「TSUKI NO KA」 | [`wagashi-lp/index.html`](wagashi-lp/index.html) |
| 月曜だけ開く地下カフェ「MONDAY BELOW」 | [`monday-below-lp/index.html`](monday-below-lp/index.html) |

## Local Preview

ビルド不要です。リポジトリ一式を取得し、フォルダ構成を保ったままブラウザで `index.html` を開くと一覧ページが表示されます。各LPで使う画像も表示するには、HTMLと画像を一緒に置きます。

## GitHub Pages

新規GitHubレポジトリにこのフォルダーをpushしたあと、GitHubの `Settings > Pages` で次のように設定します。

- Source: `Deploy from a branch`
- Branch: `main`
- Folder: `/root`

公開URLは通常、次の形式になります。

```text
https://<username>.github.io/<repository-name>/
```
