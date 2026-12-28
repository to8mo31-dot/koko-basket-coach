# 高校バスケ監督物語 (v5.2)

弱小の汐見高校バスケ部の監督となり、名声を上げて名門校へ育て、全国優勝を目指す育成シミュレーションゲームです。

## ▶ ブラウザで遊ぶ
- **Cloudflare Pages 公開URL**: https://koko-basket-kantoku.pages.dev/
- **GitHub Pages 公開URL**: https://to8mo31-dot.github.io/koko-basket-kantoku/

## フォルダ構成
```text
.
├── wrangler.jsonc               # Cloudflare Workers (Static Assets) 設定
├── .github/workflows/pages.yml  # GitHub Pages 自動公開設定
├── .gitignore
├── README.md
├── patches/
└── site/                        # 公開ルートディレクトリ
    ├── index.html               # ゲーム本体
    ├── manifest.webmanifest     # PWAマニフェスト
    ├── sw.js                    # PWA Service Worker
    ├── icons/                   # アプリアイコン (192x192 / 512x512)
    ├── privacy.html
    ├── 404.html
    └── _headers
```

## セーブデータ
- ブラウザの `localStorage`（キー：`shiomi1`）に自動保存されます。
