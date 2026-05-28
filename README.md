# リサジュー曲線アニメ

- **タイトル**: リサジュー曲線アニメ
- **スラグ**: 75-lissajous-curve-anim
- **カテゴリ**: E:visual / バケット: visual
- **スコア**: F9 N7 V7 FUN9 R1 = 8.6

## 機能要旨

Canvas 上にリサジュー曲線 `x = A sin(at + δ), y = B sin(bt)` を描画。係数 a, b, 位相 δ, アニメ速度をスライダーで操作可能。軌跡の色は HSL で段階変化（時間 t に応じて色相回転）。再生 / 一時停止 / 軌跡クリア / プリセット保存に対応。

## 使い方

1. スライダーで a (1-10), b (1-10), δ (0-2π), 速度 (0.1x-3x) を調整
2. 「一時停止」ボタンで停止 / 再開
3. 「クリア」で軌跡を消して t=0 から再描画
4. 「プリセット保存」で現在の係数を保存・下部リストから読込 / 削除可

## localStorage キー

- `lissajous-curve-anim:presets` — 保存した係数プリセット配列 (`[{ a, b, d, savedAt }]`)

## ビジュアル要件

- 配色: zinc-900 ベース・暗い宇宙的グラデ背景
- 曲線色: HSL で時間に応じて色相回転（カラフル）
- タイトルは fuchsia → cyan → amber のグラデーションテキスト
- アニメ: Canvas で曲線が描かれる過程を requestAnimationFrame でループ + 先端に光点

## a11y

- 全 input/button に `aria-label`
- Canvas にも `aria-label="リサジュー曲線描画キャンバス"`
- 結果領域 `role="status"` `aria-live="polite"`
- プリセットリストも `aria-live="polite"`
- スライダーはキーボード操作可

## 外部依存

- Tailwind CDN のみ
- Google Fonts ゼロ・外部 API ゼロ

## 起動方法

`index.html` をブラウザで開くだけ。
