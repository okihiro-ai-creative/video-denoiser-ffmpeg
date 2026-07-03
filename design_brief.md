# video-denoiser-ffmpeg 設計書

## 目的・役割
FFmpegの `afftdn` フィルタを使用して動画内の定常ノイズ（サー音やファン音等）を除去し、音声品質を向上させた動画を出力する。

## I/O Contract（入出力契約）
- **入力:** ノイズが含まれる動画ファイル
- **出力:** デノイズされた動画ファイル (`*_denoised.MP4`)
- **前提条件:** 対象ファイルが存在し、FFmpegがシステムにインストールされていること

## ファイル構成案（順次ロード型・原則18）
video-denoiser-ffmpeg/
├── SKILL.md（工程表と完了条件のみ）
├── steps/
│   ├── step1_setup.md（入力動画と保存先パラメータの確定）
│   └── step2_execute.md（FFmpegコマンドの組み立てと実行・結果確認）
├── resources/
│   └── KNOWN_MISTAKES.md（空ファイル）
└── design_brief.md

## 適用する原則
- 原則18: 順次ロード型（SKILL.mdは工程表に徹する）
- 原則4: 停止点は🛑マーク＋先行禁止
