# SiGMa HUB

SiG シリーズの公開ツールを集めるランチャーページ。

- 黒地×白文字のミニマルデザイン、ロゴは Σ
- 静的な `index.html` 1枚のみ（ビルド不要）
- Vercel にそのままインポートしてデプロイ

## ツールの追加方法

`index.html` 内の `TOOLS` 配列にオブジェクトを1つ追加するだけ:

```js
{
  name: 'SiG NEXT TOOL',
  desc: 'ツールの説明',
  url: 'https://example.vercel.app/',
  viewUrl: 'https://example.vercel.app/view', // 任意（閲覧専用URL）
  tags: ['TAG1', 'TAG2'],
  status: 'LIVE',
},
```

## 収録ツール

| # | ツール | URL |
|---|--------|-----|
| 01 | SiG GANTT Scheduler（閲覧専用） | https://gantt-public.vercel.app/view |
| 02 | SiG INVOICE FORM（提出トークン制） | https://sigma-invoice.vercel.app/ |

## ドキュメント置き場（`docs/`）

`index.html` の `DOCS` 配列 + `docs/` フォルダのファイルで管理。HTML版とPDF版を並置する。

| # | ドキュメント | ファイル |
|---|---|---|
| D01 | SiG_Dailies ハンドブック（制度） | `docs/dailies-handbook.html` / `SiG_Dailies_Handbook.pdf` |
| D02 | SiG_Dailies 操作マニュアル | `docs/dailies-manual.html` / `SiG_Dailies_Manual.pdf` |

※ 原稿のマスターは `_Claude/DAILIES/docs/` にある。改訂したらそちらを編集し、
ここへコピーし直して（HTMLはdoctypeラップ済みなので上書きに注意）`vercel --prod` で再デプロイ。
