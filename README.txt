Home CAD (PWA)
■ 使い方: HTTPS(または localhost)で配信すると「ホーム画面に追加/インストール」できます。
  ローカル確認: このフォルダで  npx serve  または  python3 -m http.server 8000
  公開: GitHub Pages / Netlify / Cloudflare Pages にフォルダごとアップロード
■ 操作: 家具を長押し(約0.3秒)→ドラッグで移動 / 白い丸のハンドル=サイズ変更 / 鉛筆ボタン=編集 / 白い角=部屋サイズ拡張
■ UI: Lucideアイコン使用（lucide.min.js を同梱・オフライン動作可）。デザインは DESIGN.md 準拠（背景 #ffffff / 文字 #1d2330 / アクセント #006aff）
■ データは端末のlocalStorageに保存。「書出」でJSONバックアップ。
