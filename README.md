# 鍵守カナタ ―鈴と封印の扉― / Kanata the Keykeeper ―The Bell and the Sealed Door―

武器そのものが鍵になる、謎解き×ハクスラのブラウザゲーム。
A puzzle × hack-and-slash browser game where your weapons are the keys.

- 磁力ハンマー／凍結の弓／影渡りの短剣——3つの武器で3つのダンジョンの謎を解く
- 敵が落とすルーンで戦闘ビルドを組み立てるハクスラ要素
- ルーンポイントで育つ鍵守の里と、祭りの屋台ミニゲーム『開かずの小箱』（30秒スコアアタック）
- 日本語／English対応、スマホ・キーボード対応、無料・登録不要

## 遊び方 / How to play

ブラウザで `index.html` を開くだけで遊べます。進行状況はブラウザ（localStorage）に自動保存されます。
Just open `index.html` in a browser. Progress is saved automatically in your browser (localStorage).

| 操作 | キー |
|---|---|
| 移動 Move | WASD / 矢印キー / 画面スティック |
| 攻撃 Attack | J / Z |
| ダッシュ・影渡り Dash | K / X |
| 武器切替 Weapon | Q / 1–4 |
| ルーン切替 Rune | F |
| 調べる・開ける Examine | E |
| スズにヒント Hint | T |
| ステータス Status | I / Tab |

## 構成 / Structure

```
index.html      ゲーム本体（単一HTML）
privacy.html    プライバシーポリシー
404.html        404ページ
favicon.png     ファビコン
og-image.png    SNS共有用画像
robots.txt      クローラー向け設定
```

## デプロイ / Deployment

このリポジトリを Cloudflare Pages に接続すると、`main` ブランチへの push で自動公開されます。
ビルドコマンドは不要（静的サイト）、出力ディレクトリはルート（`/`）です。

## ライセンス / License

© 鍵守カナタ制作。本作の無断転載・再配布を禁じます。
All rights reserved. Redistribution is not permitted.
