# 商品管理（GitHub Pages版）

WanWan Select（Shopify）の商品をスマホから確認・編集するためのPWA。
ClickLedger と同じ方式：`data.json` を毎日自動で再生成して push し、
このページがそれを読み込んで表示する。

- 公開ページ: https://towachyo-cloud.github.io/wanwan-products/
- 商品データの正は Shopify。`data.json` は毎日 10:10 ごろに自動更新される。
- このページでの編集は端末内（localStorage）にだけ保存される。
- ⚙️設定に GitHub の Fine-grained token（このリポジトリの Contents Read/Write のみ）を
  登録すると、「Shopifyへ送信」で編集が `edits.json` に送られ、約30分ごとに動く
  ウォッチャーが Shopify へ自動反映する。鍵は端末内にだけ保存される。
- 「編集内容をコピー」でJSONとして取り出す方法も残してある。
- 再生成スクリプト: `sync.py`（ワークスペース側 `~/workspace/wanwan_products_app/`）
