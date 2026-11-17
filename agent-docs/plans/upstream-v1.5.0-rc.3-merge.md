# Upstream v1.5.0-rc.3 の取り込み

## 目的と範囲

- 本家 `THU-MAIC/OpenMAIC` のタグ `v1.5.0-rc.3` (`8b160bfc`) をフォークにマージする。タグより後のコミットは取り込まない。
- 開始時点の main は `b1d9346d`。作業ツリーに変更なし。
- rc.2 以降は 26 コミット、291 ファイル。主な変更は DeepSeek の TTS・ASR・OCR、MiniCPM-OCR、自前 MinerU での長い PDF の分割解析と章立て、ワークベンチの推奨回答の自動送信、初回ツアーやフォントや PBL v3 の修正。
- パッケージの変更は `@openmaic/renderer` 0.2.1 → 0.2.2 だけ。DB の移行ファイルの追加・変更はない (`git diff --name-only` で確認)。
- ポート 3000 で動いていたのは別リポジトリ (`textbooklm-ai`) の vite で、OpenMAIC の開発サーバーではない。

## 統合方針

- スクラッチパッドの worktree の作業ブランチで `git merge --no-ff v1.5.0-rc.3` を行い、検証してから main を早送りする。
- 本家とフォークの両方が変更したファイルは 7 つ (`lib/audio/constants.ts`、`lib/audio/tts-providers.ts`、`lib/audio/types.ts`、`lib/export/use-export-classroom.ts`、`lib/server/agent-runtime/generation-tools.ts`、`lib/server/generation/steps/outline.ts`、`openmaic.example.yml`)。すべて自動マージで、衝突なし。
- 新しい DeepSeek TTS は本文から言語を判定し、言語の引数を持たない。フォークの `TTSModelConfig.language` と `voiceSetsLanguage` は任意項目なので、追加の対応は不要。

## 手順

- [x] タグ・リリースノート・差分・動作中のサーバーを確認する。
- [x] worktree でマージする (衝突なし)。
- [x] 本家タグとの差からフォーク独自変更が保たれたことを確認する。
- [x] 依存、版番号、書式、lint、型、テスト、ビルドを確認する。
- [x] マージコミットを作る (`74260c25`)。
- [x] main を早送りし、`pnpm install --frozen-lockfile` を流して origin/main に push する。

## 検証結果

- `git diff --numstat v1.5.0-rc.2 main` (取り込み前) と `git diff --numstat v1.5.0-rc.3` (マージ後) は、`agent-docs` を除いて完全一致した。
- `pnpm install --frozen-lockfile`: 成功。
- `pnpm check`、`pnpm lint` (エラー 0 件、警告 19 件は前回と同じ)、`tsc --noEmit`、開始時点の main を基準とした版番号チェック (renderer 0.2.1 → 0.2.2) は成功。
- 単体テスト全体 (Node 24.22.3、`openmaic.yml` なし): 17,007 件中 16,191 件成功、771 件スキップ、45 件失敗。失敗は既知のものだけ: `tests/quiz/runtime.test.ts` (4)、`tests/runtime/chat-storage.test.ts` (37)、`tests/utils/course-thumbnail-cache.test.ts` (3) は IndexedDB、`tests/pbl/v3/application-command.test.ts` (1) は JDK なし、`tests/api/export-video-render-mixed-pool.test.ts` は render-service の依存なしでファイルごと失敗。件数と内訳は rc.2 の取り込み時と同じ。今回は本家タグの worktree での再実行は省いた。
- フォーク独自のテスト: DSL の `language-code` 22 件、generation の `outline-generator` と `outline-prompt` 22 件、`tests/audio` 61 ファイル 628 件がすべて成功。
- `pnpm build`: 成功 (Turbopack の警告 64 件。エラーなし)。
- 未実施: E2E、PG テスト、Docker イメージのビルド、DeepSeek などの実サービスへのリクエスト、音声の聞き取り、実機での画面確認。

## 戻し方

- マージコミットは `74260c25`、第一親は開始時点の `b1d9346d`。コードを戻す場合は `git revert -m 1 74260c25`。
- DB の移行は増えていないので、DB を戻す必要はない。
