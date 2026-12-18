# Upstream v1.7.0 の取り込み

## 目的と範囲

- 本家 `THU-MAIC/OpenMAIC` のタグ `v1.7.0` (`a9f1023e2`) をフォークにマージする。開始時点の main は `1c1839f7c`。
- v1.6.1 以降は 70 コミット、874 ファイル。
- DB 移行: agent-session v5 (`agent_runner_workers` テーブルと索引の追加のみ)。
- パッケージ (本家 v1.6.1 → v1.7.0 / フォーク): dsl 0.13.1 → 0.14.0 / 0.13.2、generation 0.3.36 → 0.3.38 / 0.3.37、editor 0.0.14 → 0.0.16、geometry 0.1.0 → 0.1.1、importer 0.3.1 → 0.3.3、renderer 0.2.6 → 0.2.8、storage 0.39.5 → 0.39.8。新規 `@openmaic/exporter`。

## 手順

1. [x] スクラッチパッドの worktree で `v1.7.0` をマージし、衝突を解く (`git checkout --theirs` は使わず手で解く)
2. [x] フォーク独自差分の保全を確認 (`git diff --numstat v1.6.1 main` と `v1.7.0 マージ` を比べる)
3. [x] dsl / generation の版をフォーク用に引き上げる (本家の次の値)
4. [x] `pnpm install --frozen-lockfile`、tsc、lint、版番号チェック、単体テスト、build
5. [x] `data/` を `~/backups/openmaic/openmaic-data-dir-before-v1.7.0-2026-12-19.tgz` に退避 (開発用 Postgres は停止中で `pg_dump` もなく、DB は退避していない)
6. [x] main を早送り (ポート 3000 の dev サーバーは利用者に止めてもらう)、push
7. [x] 結果をこの文書に記録

## 衝突と解決

衝突は 10 ファイル。`git checkout --theirs` は使わず、本家の書き換えの上にフォークの変更を載せ直した。

- `packages/@openmaic/dsl/package.json`: 本家 0.14.0 の次の `0.14.1` に (フォークの `Stage.language` / `normalizeLanguageCode` を区別するため)。
- `packages/@openmaic/generation/package.json`: 本家 0.3.38 の次の `0.3.39` に (フォークのアウトライン `languageCode`)。
- `lib/ai/model-metadata.ts`: フォークの `ollamaEffort` と本家の `deepseekFlashEffort` を両方残した。
- `lib/server/generation/run/deadline.ts`: 本家が `sceneContent` を設定値 (`OPENMAIC_GENERATION_SCENE_CONTENT_DEADLINE_MS`、#2494) へ移したのに従って定数から削除し、フォークの `sceneActions: 180_000` は残した。
- `lib/export/use-export-classroom.ts`: 本家がマニフェスト組み立てを `@openmaic/exporter` (ロールアウトフラグ、既定オフ) と従来経路の二股にした (#2530)。従来経路の `manifestStage` に `languageCode` を足し、SDK 経路では SDK が返したマニフェストの `stage` に `languageCode` を足した (exporter パッケージ自体は変えない)。
- `lib/server/agent-runtime/course-edit/tools.ts`: フォークの `courseSpeechLanguage` の import と本家の型 import を両方残した。
- `lib/server/generation/steps/narration.ts`: 本家が `requestedProviderId` / `requestedModelId` を廃止 (#2522) し `retryConnectTimeout` を足した。本家の声の選び方 (要求の声か既定の声) の後に、フォークの `courseLanguageVoice` による講座言語の声への差し替えを載せた。
- `lib/hooks/use-discussion-tts.ts`: 本家が再生の観測まわりを大きく書き換えた (#2526, #2554, #2556, #2581)。フォークの `courseLang` (ステージから講座言語を求める部分) を残し、旧 `finishBrowserLine` は本家の新しい実装に任せた。`courseLang` を使う 4 箇所は自動マージで残った。
- `tests/hooks/use-discussion-tts.test.ts`: フォークの「講座言語」の describe と本家の追加テストを両方残した。
- `tests/server/generation-steps/narration.test.ts`: 本家が消した「別の provider 向けの声」のテスト (`requestedProviderId` を使う) は消し、フォークの講座言語のテストは残した。

利用者の環境への影響 (リリースノートの Breaking Changes):
- `server-providers.yml` の `enabled: false` 廃止 (#2520): 本体に `server-providers.yml` はなく、`.env.local` の `*_ENABLED` はすべてコメントアウト。影響なし。
- `IMAGE_MIN_PIXELS` 削除 (#2508): `.env.local` で未設定。影響なし。
- `middleware.ts` → `proxy.ts` (#2569): フォークは `middleware.ts` を変えていないので、本家どおり削除された。
- API の廃止フィールドで 400 (#2522): フォークの差分は廃止フィールドを送っていない (TTS は `ttsVoice` / `ttsLanguage` のみ)。

## 検証結果

マージコミットは `0a7ae2832` (第一親 `1c1839f7c`)。

- フォーク独自差分の保全: `git diff --numstat v1.6.1 1c1839f7c` とマージ後の `git diff --numstat v1.7.0 0a7ae2832` は全 79 ファイルのうち 77 ファイルで行数まで一致。違う 2 ファイルは意図どおり (`use-export-classroom.ts` の SDK 経路の `languageCode`、`use-discussion-tts.ts` の空行 1 つ)。`git diff --check` も問題なし。
- `pnpm install --frozen-lockfile`: 成功 (worktree と本体の両方)。
- 版番号チェック: `v1.7.0` 基準 (dsl 0.14.0 → 0.14.1、generation 0.3.38 → 0.3.39。push 前に本家 main (タグなし) が 0.3.39 を使っていると分かり、0.3.40 に上げ直した) と開始時点の main 基準の両方で合格。
- `tsc --noEmit` (Node 24 ではヒープ既定値で OOM。`NODE_OPTIONS=--max-old-space-size=12288` で通る)、`prettier --check`、`eslint` (エラー 0、警告 18)、`check-i18n-keys.mjs`、`check-node-engine-contract.mjs`: 合格。
- 単体テスト全体 (Node 24、`openmaic.yml` なし): 1,382 ファイル中 5 ファイル 47 件失敗、19,557 件成功。失敗 5 ファイル (`export-video-render-mixed-pool`、`pbl/v3/application-command`、`quiz/runtime`、`runtime/chat-storage`、`utils/course-thumbnail-cache`) は本家 `v1.7.0` の worktree でも同じ 47 件が落ちる。
- パッケージテスト: dsl 373、renderer 206、editor 643、importer 281、geometry 73 は全件合格。generation の 2 件 (`interactive-library-mapper`) と storage の 1 件 (`http-asset-store`) は本家でも落ちる既知の Node 24 起因。exporter のテストはルートの `tests/` 側。
- `next build`: 成功。
- 未実施: E2E、PG 契約テスト、実機での画面・読み上げ確認、DB 移行 v5 の実 DB への適用確認。

## 運用上の注意

- DB 移行 agent-session v5 (`agent_runner_workers` テーブルと部分索引を `IF NOT EXISTS` で追加) は次の起動時に当たる。既存テーブルには触れない。開発用 DB は退避していないので、必要なら起動前に `pg_dump -Fc` で退避する。
- 本家が `/public/vendor/maic-importer` の生成と `.gitignore` の行を消したため、本体に残る古い生成物 (2026-12-04) が未追跡として見える。使われていないので消してよい。

## 戻し方

- コードは `git revert -m 1 0a7ae2832`。
- DB 移行 v5 は追加のテーブルだけなので、v1.6.1 のコードに戻しても既存の動作は妨げない (旧コードは `agent_runner_workers` を参照しない)。
