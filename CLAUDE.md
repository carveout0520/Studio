# Studio - LP制作プロジェクト

## 技術スタック
- **Framework**: Astro 6
- **Styling**: Tailwind CSS 4
- **Language**: TypeScript (strict)
- **Package Manager**: npm

## ディレクトリ構造
```
src/
  pages/        → ページ (.astro)
  layouts/      → レイアウト
  components/   → 再利用コンポーネント
  styles/       → グローバルCSS
  assets/images/→ 画像（Astro最適化対象）
public/         → 静的ファイル（そのままコピー）
```

## コマンド
- `npm run dev` - 開発サーバー起動
- `npm run build` - 本番ビルド
- `npm run preview` - ビルド結果プレビュー

## コーディング規約
- パスエイリアス: `@/` → `src/`
- 日本語コンテンツ: `lang="ja"` を使用
- レスポンシブ: モバイルファースト (Tailwindのmd:, lg:ブレークポイント)
- カスタムユーティリティ: `section-padding`, `container-lp` を `global.css` で定義
- コンポーネントはPascalCase、ファイル名もPascalCase.astro
