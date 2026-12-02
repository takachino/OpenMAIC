# Upstream v1.6.0 の取り込み

## 目的と範囲

- 本家 `THU-MAIC/OpenMAIC` のタグ `v1.6.0` (`acdcf4e00`) をフォークにマージする。開始時点の main は `a7987f829`。
- v1.5.0 以降は 45 コミット、764 ファイル。主な変更は PBL v3 のチューターコンパニオン・説明ボード・ロール音声、PostgreSQL 永続ビデオ書き出しキュー (`RENDER_DURABLE_QUEUE`)、レガシープロバイダー設定経路の廃止 (#2423)、アプリ内旧スライドレンダラーの削除 (#2442)、MiniMax 音声管理 (#2361)、ワークベンチ音声入力 (#2418)、ChatGPT サインイン (プレビュー、#2437)。
- パッケージ: editor 0.0.14、generation 0.3.35 (本家) → 0.3.36 (フォーク)、renderer 0.2.5、storage 0.39.5。
- DB 移行の追加 (5 件、すべて追加のみ):
  - `asset` v5 (`prefixed_bytes`: `asset_prefixed_bytes` テーブル追加)
  - `pbl-v3` v12 (`retire-reset-studies`: `pbl_v3_studies.is_reset` カラム追加)
  - `render-jobs` v1 (`baseline`、`RENDER_DURABLE_QUEUE` 使用時のみ)
  - `chatgpt-plan` v1 (`baseline`)、v2 (`sign-in-outcomes`、Sign in with ChatGPT 使用時のみ)
- ポート 3000 で動いていたプロセス (PID 45165) は別リポジトリ (`/Users/takachi/repos/textbooklm-ai`) で、OpenMAIC の開発サーバーではない。

## 衝突と解決

両側が変更したファイルは 20 ファイル、うち衝突は 6 ファイル (残る 14 ファイルは自動マージ)。

- `lib/audio/narration-tts.ts`: 本家が削除した未使用定数 `MAX_NARRATOR_VOICE_FALLBACK_HOPS` を落とし、フォークの `language` 引数の JSDoc コメントを保持。`ttsLanguage` の送信は自動マージ。
- `lib/hooks/use-discussion-tts.ts`: 本家が削除した `agentBindingKeysRef` を落とし、フォークの `stage` / `scenes` / `courseLang` を保持 (`getSettings`・`resolveAgentVoiceOptions`・`ttsLanguage` 送信は自動マージ)。
- `lib/server/generation/run/narration-voice.ts`: 本家が `allowAccountVoice` を返せるよう省略した戻り値型注釈を採り、フォークの `language?: string` 引数と `courseLanguageVoice` を保持。
- `packages/@openmaic/generation/package.json`: 本家の `description` を採り、フォークのアウトライン言語コード変更を区別するため版番号を `0.3.35` の次の `0.3.36` に上げた。
- `tests/hooks/use-discussion-tts.test.ts`: フォークの `discussion TTS in the course language` と本家の `PBL tutor voices` の両方を保持。
- `tests/server/generation-runs.pg.test.ts`: フォークの講座言語ナレーションテストと本家のアカウント音声フォールバックテストの両方を保持。

## 検証結果

- フォーク独自差分の保全: 取り込み前の `git diff --numstat v1.5.0 a7987f82` とマージ後の `git diff --numstat v1.6.0 e4da6836f` が全 77 ファイルで行数まで完全一致した。`git diff --check v1.6.0` も問題なし。
- `pnpm install --frozen-lockfile`: 作業用ワークツリーで成功 (全ワークスペースパッケージの再ビルドを含め追跡ファイルの変更なし)。
- 版番号チェック (`scripts/check-package-version-bumps.mjs`): `v1.6.0` 基準 (`dsl` 0.13.0 → 0.13.1、`generation` 0.3.35 → 0.3.36) と開始時点の main (`a7987f82`) 基準 (`generation` 0.3.34 → 0.3.36、`storage` 0.39.4 → 0.39.5、`renderer` 0.2.4 → 0.2.5、`editor` 0.0.13 → 0.0.14) の両方で合格。
- `tsc --noEmit`、`prettier . --check`、`eslint` (エラー 0 件、警告 19 件は前回と同じ)、`check-i18n-keys.mjs` (12 ロケール)、`check-node-engine-contract.mjs`: すべて合格。
- フォーク関連テスト: 音声・フック・再生・生成・エクスポート/インポートの 77 ファイル 904 件、`@openmaic/dsl` の `language-code.test.ts` 22 件、`@openmaic/generation` の `outline-generator.test.ts` と `outline-prompt.test.ts` 計 22 件がすべて合格。
- 単体テスト全体 (Node 24、`openmaic.yml` なし): 1,324 ファイル中、16,959 件成功、907 件スキップ、6 ファイル 46 件失敗。失敗のうち 5 ファイル 45 件は既知のもの (`tests/quiz/runtime.test.ts` 4 件、`tests/runtime/chat-storage.test.ts` 37 件、`tests/utils/course-thumbnail-cache.test.ts` 3 件は IndexedDB、`tests/pbl/v3/application-command.test.ts` 1 件は JDK なし、`tests/api/export-video-render-mixed-pool.test.ts` は render-service の依存なし)。残る 1 件 (`tests/workflows/app-pg-contract.test.ts`) はマージ未ステージ時の `git ls-files` の重複検出によるもので、ステージ後に単独再実行し 1/1 件合格を確認。
- `pnpm build`: 成功 (Turbopack の警告 43 件、エラーなし)。
- 未実施: E2E、PG 契約テスト、実機での画面・読み上げ確認。

## 運用上の注意

- `asset` v5 と `pbl-v3` v12 の DB 移行が追加されている。新しいコードで開発サーバーを起動して移行が当たった後は、v1.5.0 以前のサーバーはその DB で起動できない (`SchemaVersionAheadError`)。必要であれば起動前に DB のバックアップ (`pg_dump -Fc`) を取得すること。
- 本体の `.env.local` に `.env.example` 由来の `*_BASE_URL` の既定値 (例: `MINIMAX_BASE_URL` 等) が残っているため、#2423 により起動時に `Deprecated provider settings detected` のエラーログが出力される場合がある (`openmaic.yml` の設定自体はそのまま読み込まれ、起動は継続する)。

## 戻し方

- マージコミットは `e4da6836f`、第一親は `a7987f829`。コードを戻す場合は `git revert -m 1 e4da6836f` (push 前であれば `git reset --hard a7987f829`)。
- 新しいコードで起動して DB 移行が当たった後に v1.5.0 へ戻す場合は、起動前に取得した DB バックアップから復元する必要がある。
