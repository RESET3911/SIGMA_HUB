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
