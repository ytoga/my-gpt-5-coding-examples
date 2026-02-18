# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 概要

GPT-5で生成されたコーディング例のショーケースギャラリー。Next.js 15フロントエンドが `/apps/` にある静的HTML/CSS/JSアプリを iframeで埋め込んで表示する。

## よく使うコマンド

すべてのコマンドは `front-end/` ディレクトリから実行する:

```bash
cd front-end

npm run dev      # Turbopack使用の開発サーバー起動 (localhost:3000)
npm run build    # プロダクションビルド (prebuildスクリプトも自動実行)
npm run lint     # ESLintによる静的解析
```

テストフレームワークは存在しない。

## アーキテクチャ

### データフロー

1. **メタデータ**: `/examples/*.yaml` にアプリのメタデータ（タイトル、プロンプト、タグ等）を定義
2. **ビルド前処理**: `front-end/scripts/copy-docs.mjs` が `/apps/` のサブディレクトリを `/front-end/public/` にコピー
3. **データ読み込み**: `front-end/lib/code-examples.ts` の `loadApps()` がYAMLを解析し `CodeExample[]` を返す（サーバーサイド実行）
4. **表示**: `app/page.tsx` → `AppGrid` → `AppCard` の順でアプリ一覧を表示、`AppModal` でiframeプレビュー

### 新しいアプリの追加方法

1. `/examples/<slug>.yaml` にメタデータファイルを作成
2. `/apps/<slug>/index.html` にアプリ本体を配置

YAMLフォーマット:
```yaml
title: アプリ名
prompt: |
  ここに使用したプロンプトを記載
tags:
  - game
camera: true   # 任意
microphone: true  # 任意
```

ポスター画像はCDN (`https://cdn.openai.com/devhub/gpt5prompts/<slug>.png`) から自動取得される。

### Next.js設定の注意点

`next.config.ts` は `output: "export"` で静的エクスポートモードになっている。`/front-end/public/` 配下に `index.html` を持つサブディレクトリを自動検出してリライトルールを生成するため、アプリのURLは `/<slug>` でアクセスできる。

### 主要ディレクトリ

| パス | 役割 |
|------|------|
| `/apps/` | 各アプリの静的ファイル（HTML/CSS/JS） |
| `/examples/` | アプリメタデータのYAMLファイル |
| `front-end/app/` | Next.js App Router |
| `front-end/components/` | Reactコンポーネント（Shadcn/ui + Radix UI） |
| `front-end/lib/` | データ読み込みユーティリティ |
| `front-end/public/` | ビルド時に `/apps/` からコピーされる（gitignore対象） |
