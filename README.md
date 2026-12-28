# 天昇・三段立体詰将棋 三百選 — PWA版

元の単一HTML版を、インストール可能なPWAとしてまとめた配布パッケージです。ゲーム本体・Three.js・詰将棋データはHTMLに内蔵され、初回読み込み後はService Workerがアプリ一式を保存するため、オフラインでも遊べます。

## 公開方法

このフォルダー内のファイルをまとめて、HTTPS対応の静的ホスティング（GitHub Pages、Cloudflare Pages、Netlifyなど）へアップロードしてください。サブフォルダー配下にも置けるよう、相対パスで構成しています。インストール機能とService WorkerはHTTPS、またはlocalhostで動きます。`file://`でHTMLを直接開いた場合は、PWAとしてインストールできません。

公開URLをスマートフォンまたはPCのブラウザーで一度開くと、アプリがオフライン用に保存されます。対応ブラウザーではタイトル画面の「ホーム画面に追加」ボタン、またはブラウザーのインストール操作から追加できます。iPhone/iPadではSafariの共有メニューから「ホーム画面に追加」を選んでください。

## ファイル

- `index.html` — ゲーム本体とPWAインストール導線
- `manifest.webmanifest` — アプリ名、表示モード、アイコン設定
- `sw.js` — 初回キャッシュとオフライン起動
- `icons/` — Android/デスクトップ用、Apple用アイコン

## ローカル動作確認

Python 3があればこのフォルダーで `python3 -m http.server 8000` を実行し、`http://localhost:8000/` を開いてください。開発者ツールのApplication欄でManifestとService Workerを確認できます。
