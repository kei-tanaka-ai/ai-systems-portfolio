# kei tanaka｜AIシステムのポートフォリオ

Webディレクター／AIコーディネーターのkei tanakaです。  
生成AIを業務に組み込むシステムを設計し開発しています。

このリポジトリでは、2026年4月から12月までに手がけたAIシステム23件を紹介します。  
すべて個人で開発したものです。  
受託の実績ではありません。

## このリポジトリについて

- 掲載しているのは概要・仕組み・設計の考え方・担当範囲・使用技術です。ソースコードは公開していません。
- 動作にAIを使うシステムと、AIエージェントを動かすための仕組みを載せています。
- 試作や終了したものも状態をそのまま書いています。
- 実装にはClaude CodeなどのAIコーディングエージェントを使っています。何を作るかの判断・設計・検証・公開の責任は自分が持ちます。

## 設計で大切にしていること

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 400}}}%%
flowchart LR
  A["AIが処理"] --> B["プログラムが検査"]
  B --> C["人が決定"]
```

- **AIとプログラムの分担**: 文章の理解と生成はAIに任せ、計算・判定・記録はプログラムに任せます。
- **根拠の確認**: AIの答えに根拠を付けさせ、元の資料にあるかを機械で確かめます。
- **最小の権限**: AIに渡す道具とデータをその作業に要る分だけに絞ります。
- **人の決定**: 送信や公開のような取り消しにくい操作は、人が決めた条件の範囲に限ります。
- **止められる設計**: 自動で動き続けるシステムには費用の上限と停止の手段を用意します。

## 代表的なシステム

- [AIエージェントの業務運営基盤](systems/ai-operations-platform.md): 個人開発。毎日の業務で使いながら規則と検査を足しています。
- [自律開発ハーネス](systems/autonomous-dev-harness.md): 個人開発。計画・実装・評価を別々のAIに分けた開発の仕組みです。
- [公開情報の収集・選別・下書きのパイプライン](systems/information-triage-pipeline.md): 個人開発。規則による選別とAIの下書きを組み合わせています。

## システムの一覧

### 個人開発: AIエージェントの基盤と業務自動化（11件）

自分の業務で使うために作ったものです。

| システム | 内容・期間・主な技術 |
|---|---|
| [AIエージェントの業務運営基盤](systems/ai-operations-platform.md) | 営業から経理の補助までをAIエージェントと進めるための規則と自動検査<br>期間: 2026.4〜（毎日利用中）<br>技術: Claude Code、Codex、Python、Claude Code Hooks / Skills / Subagents、launchd |
| [自律開発ハーネス](systems/autonomous-dev-harness.md) | 計画・実装・評価の3役のAIが、上限の回数内で差し戻しながら進める開発の仕組み<br>期間: 2026.4〜（利用中）<br>技術: Claude Code、JavaScript、Python、Claude Code Subagents、ブラウザ操作の自動化 |
| [独立したAIによる品質検査](systems/independent-quality-gate.md) | 作者を知らない最大3体のAIが別々の観点で文章を同時に検査<br>期間: 2026.6〜（利用中）<br>技術: Claude Code、Python、Claude Code Subagents |
| [複数のAIによる合議ツール](systems/multi-llm-council.md) | 3社のAIの独立した回答を相互レビューと投票で結論にまとめる<br>期間: 2026.11〜12（試作）<br>技術: Claude Code、Codex、Antigravity、Python（標準ライブラリのみ） |
| [公開情報の収集・選別・下書きのパイプライン](systems/information-triage-pipeline.md) | 規則で絞り込んだ情報からAIが下書きを作り、別のAIが確かめる<br>期間: 2026.10〜（稼働中）<br>技術: Claude Code、TypeScript、Node.js、Hono、SQLite |
| [AIモデルの比較実験](systems/model-benchmark.md) | 採点基準を先に固定し、作者を伏せて2つのAIの開発力を比べる<br>期間: 2026.12（完了）<br>技術: Claude、GPT、Python |
| [並列AIエージェントの操縦アプリ](systems/parallel-agent-console.md) | 複数のAIエージェントを1つの画面で同時に動かすMacアプリ<br>期間: 2026.6（休止中）<br>技術: Claude Code、Codex、Tauri 2、Rust、React |
| [ローカルLLMの意味検索と資料の突合](systems/local-llm-search.md) | 社外に送れない文書の検索と照合をパソコンの中だけで行う<br>期間: 2026.9〜11（利用可能）<br>技術: Ollama、Qwen3、bge-m3、Python、NumPy、SQLite |
| [議事録の分解と事務作業のスキル群](systems/meeting-and-office-skills.md) | 会議の全発言をタスクに分解するスキルと、返信や見積の下書きを作るスキル<br>期間: 2026.6〜（利用中）<br>技術: Claude Code、Python、Claude Code Skills、Google Workspace API |
| [市場データの環境認識レポート](systems/market-briefing.md) | 読み取り専用の接続で相場データを集め、AIが根拠つきのレポートを書く<br>期間: 2026.9〜10（定期実行は終了）<br>技術: Claude Code、MCP、Python |
| [AIエージェントとの開発で使う道具](systems/agent-dev-tooling.md) | 進み具合の管理画面・作業の依頼パネル・デザイン比較の画面の3つ<br>期間: 2026.7〜（利用中）<br>技術: Claude Code（操作の対象）、React、Express、TypeScript、Python |

### 個人開発: AIを組み込んだアプリと制作ツール（12件）

学習と自分の制作のために作ったものです。  
試作や休止中のものも状態を明記して載せています。

| システム | 内容・期間・主な技術 |
|---|---|
| [日本語の歌詞を英語の歌詞にする支援アプリ](systems/lyric-translation-studio.md) | メロディに乗る音節の数を目安にAIが英詞を3案出す<br>期間: 2026.10〜（開発中）<br>技術: Claude Code、TypeScript、React、Hono、kuromoji |
| [経験をキャラクター画面にするWebアプリ](systems/experience-sorting-app.md) | 登録した経験をレーダーチャートとゲーム風の職業名で見せる<br>期間: 2026.10〜12（開発済み・未公開）<br>技術: Claude API、TypeScript、React、Hono、Anthropic SDK |
| [旅先を箱庭の絵にするウィジェットアプリ](systems/travel-memory-app.md) | 公開情報から端末内のAIが特徴をまとめ、画像生成AIが箱庭の絵にする<br>期間: 2026.11（開発版）<br>技術: Apple Foundation Models、Image Playground、OpenAIの画像API（任意）、Swift、SwiftUI |
| [話し言葉をタスクに分けるアプリ](systems/voice-task-splitter.md) | 端末内のAIで話した内容を作業に分け、外部のAIからも操作できる<br>期間: 2026.9〜12（運用終了）<br>技術: Apple Foundation Models、Swift、TypeScript、React、Hono |
| [英会話の練習アプリ](systems/english-conversation-lab.md) | 音声での会話の相手と言い回しの添削をAIが担う<br>期間: 2026.7（試作・終了）<br>技術: Gemini、Claude Code、TypeScript、React、Hono |
| [AI検索での見え方の診断ツール](systems/ai-search-visibility-audit.md) | AIに質問したときに自社サイトが引用されるかを調べ、報告書にする<br>期間: 2026.7（試作）<br>技術: Claude Code、Python、Node.js、Puppeteer |
| [動画の字幕・チャプター・サムネイルの作成支援](systems/video-publishing-assistant.md) | AIが作った字幕と概要欄を人の確認後に投稿先へ反映<br>期間: 2026.7〜8（利用可能）<br>技術: Whisper、Claude Code、Python、MLX、YouTube Data API |
| [レイヤー分けした素材画像の生成ツール](systems/layered-graphic-generator.md) | Claudeが考えた構成をCodexが描き、重ねられる部品の画像で書き出す<br>期間: 2026.6〜9（利用可能）<br>技術: Claude Code、Codex、Node.js |
| [ローカル画像生成によるデザイン素材づくり](systems/local-design-asset-generator.md) | 手元の画像生成AIから、拡大しても荒れないSVG素材まで自動で作る<br>期間: 2026.7（利用可能）<br>技術: Draw Things（ローカル画像生成）、rembg、Python、vtracer |
| [録画から解説動画を作るパイプライン](systems/commentary-video-pipeline.md) | 録画の文字起こしからAIが台本を書き、プログラムが動画に組み立てる<br>期間: 2026.8〜9（利用可能）<br>技術: faster-whisper、Claude Code、Python、YAML、音声合成 |
| [AIと共用するカンバンボード](systems/mcp-kanban.md) | 人は画面から、AIはMCPから同じ作業表を動かすデスクトップアプリ<br>期間: 2026.5（終了）<br>技術: Claude Code（MCPで接続）、Tauri 2、Rust、rmcp、React |
| [オープンソースのAIツールの改造](systems/oss-customization.md) | 公開されている執筆支援と音声入力の道具を、自分の使い方に合わせて拡張<br>期間: 2026.10〜11（利用中）<br>技術: Claude Code、音声認識AI、Swift、Python、Markdown |

## 使っている技術

| 分野 | 技術 |
|---|---|
| 生成AI | Claude（API・Claude Code）、Gemini、Codex、Apple Foundation Models、Ollama、Whisper |
| AIエージェント | MCP、スキル、サブエージェント、フックによる検査、構造化出力 |
| フロントエンド | TypeScript、React、Tailwind CSS、SwiftUI |
| サーバー・データ | Node.js、Hono、Python、Cloudflare Workers・KV、SQLite |
| デスクトップ | Tauri 2、Rust |
| 品質・運用 | Vitest、fast-check、Playwright、Puppeteer、launchd |

## 各ページの読み方

各ページは前半と後半に分けています。

- **前半（概要〜工夫した点）**: 何のために作り、何ができるかを短くまとめています。
- **後半（設計の詳細）**: 設計思想・構成・データの持ち方・AIの組み込み方・設計の判断と理由・失敗時の動作・検証をエンジニア向けに書いています。

AIに読み込ませるときは[systems.yaml](systems.yaml)から始めてください。  
全件の要点と設計の判断から各ページへたどれます。

件数や行数は2026年12月に数えたものです。

掲載内容は2026年12月時点のものです。
