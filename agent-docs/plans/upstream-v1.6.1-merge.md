# Upstream v1.6.1 の取り込み

## 目的と範囲

- 本家 `THU-MAIC/OpenMAIC` のタグ `v1.6.1` (`0ec55e460`) をフォークにマージする。開始時点の main は `79366b1d8`。
- v1.6.0 以降は 20 コミット、205 ファイル。主な変更はワークベンチの添付ファイル領域・サムネイルと任意ファイル貼り付け/ドロップ (#2454)、コンテキスト上限到達時の新規チャット導線 (#2363)、Seedance・Kling のモデル別動画オプション検証とアウトライン/エージェントへの許容アスペクト比反映 (#2459, #2468, #2480)、SIGTERM 時の実行中エージェントセッションのグレースフル完了 (#2372)、PBL v2 インストラクタープロンプト再利用 (#2472) と PBL v3 サンドボックス保守のレプリカ間協調 (#2473)、GLM-5.4 / MiniMax Flash の思考 effort 制御 (#2465)、廃止済み画像モデルのカタログ削除 (#2461)、不正テーブルでのスライドプレビュークラッシュ防止 (#2470)。
- パッケージ: dsl 0.13.1 (本家) → 0.13.2 (フォーク)、generation 0.3.36 (本家) → 0.3.37 (フォーク)、renderer 0.2.5 → 0.2.6 (本家)。editor 0.0.14、storage 0.39.5、importer 0.3.1 は変更なし。
- DB 移行の追加・変更はなし (`packages/@openmaic/storage` および移行ファイルに差分なし)。

## 衝突と解決

両側が変更したファイルは 9 ファイル。うち衝突は 1 ファイル、版番号の手動引き上げが 2 ファイル、残る 6 ファイルは自動マージ。

- `lib/ai/model-metadata.ts` (衝突): 本家追加の `minimaxFlashEffort` とフォークの `ollamaEffort` の両方を保持。
- `packages/@openmaic/dsl/package.json` (版番号引き上げ): 本家が `0.13.0` → `0.13.1` に上げたため、フォークの `Stage.language` / `normalizeLanguageCode` 変更を区別できるよう `0.13.2` に引き上げ。
- `packages/@openmaic/generation/package.json` (版番号引き上げ): 本家が `0.3.35` → `0.3.36` に上げたため、フォークのアウトライン `languageCode` 変更を区別できるよう `0.3.37` に引き上げ。
- `.gitignore`、`lib/server/generation/run/services.ts`、`lib/server/generation/steps/outline.ts`、`packages/@openmaic/generation/src/outline-generator.ts`、`packages/@openmaic/generation/test/__snapshots__/outline-prompt.test.ts.snap`、`tests/server/generation-steps/outline.test.ts`: 変更箇所が独立しており自動マージで双方の変更を保持。

## 検証結果

- フォーク独自差分の保全: 取り込み前の `git diff --numstat v1.6.0 79366b1d8` とマージ後の `git diff --numstat v1.6.1 e3e29b5e5` が全 78 ファイルで行数まで完全一致した。`git diff --check v1.6.1` も問題なし。
- `pnpm install --frozen-lockfile`: 検証用ワークツリーで成功 (全ワークスペースパッケージの再ビルドを含め追跡ファイルの変更なし)。
- 版番号チェック (`scripts/check-package-version-bumps.mjs`): `v1.6.1` 基準 (`dsl` 0.13.1 → 0.13.2、`generation` 0.3.36 → 0.3.37) と開始時点の main (`79366b1d8`) 基準 (`dsl` 0.13.1 → 0.13.2、`generation` 0.3.36 → 0.3.37、`renderer` 0.2.5 → 0.2.6) の両方で合格。
- `tsc --noEmit`、`prettier . --check`、`eslint` (エラー 0 件、警告 19 件は v1.6.0 と同じ)、`check-i18n-keys.mjs` (12 ロケール)、`check-node-engine-contract.mjs`: すべて合格。
- パッケージ単体テスト: `@openmaic/dsl` (10 ファイル 324 件、フォークの `language-code.test.ts` 22 件を含む) および `@openmaic/renderer` (28 ファイル 202 件) は全件合格。`@openmaic/generation` は 37 ファイル中 36 ファイル 348 件合格 (フォークの `outline-generator.test.ts`・`outline-prompt.test.ts` は全件合格; `interactive-library-mapper.test.ts` の 2 件のみ Node 24+ の URL `^` エンコード仕様による既存の失敗)。
- 単体テスト全体 (Node 24、`openmaic.yml` なし、検証用ワークツリー): 1,342 ファイル中、17,578 件成功、924 件スキップ、16 ファイル 75 件失敗。
  - 5 ファイル 46 件は既知の環境要因 (`tests/quiz/runtime.test.ts` 4 件、`tests/runtime/chat-storage.test.ts` 37 件、`tests/utils/course-thumbnail-cache.test.ts` 3 件は IndexedDB、`tests/pbl/v3/application-command.test.ts` 1 件は JDK なし、`tests/api/export-video-render-mixed-pool.test.ts` 1 件は render-service の依存なし)。
  - 10 ファイル 27 件は並列実行時のタイムアウト (`material-extraction`、`owner-material-binding`、`mineru-cloud`、`asset-byte-store`、`material-library-schema-upgrade`、`owner-material-extraction`、`e2b-compatible`、`sse`、`owner-cookie-forwarding`、`material-seed-cold`) で、個別再実行ですべて合格を確認。
  - 残る `tests/slide-renderer/slide-thumbnail-math.test.ts` (単独再実行で `ordinary` 1 件失敗、`heavy` 合格) は、ワーカー初回で `lib/legacy-browser-import` が `requestIdleCallback` を 1 件登録することによる既存のワーカー初回依存 (v1.6.1 での変更なし)。
- `pnpm build` (Node 24): 成功 (Turbopack の警告 44 件、エラーなし)。
- 未実施: E2E、PG 契約テスト、実機での画面・読み上げ確認。

## 運用上の注意

- DB 移行は追加されていないため、v1.6.0 と同じ DB スキーマのまま利用できる。
- 廃止済み画像モデル (Seedream 5.0 / 4.5 / 旧 4.0、GPT Image 1.x、Lemonade `sd-cpp`) が組み込みカタログから削除された (#2461)。本体の `openmaic.yml` に該当モデル ID は含まれていないことを確認済みだが、ワークスペース設定に保存済みの場合は Course Model Config から有効なモデルへ差し替える必要がある。
- Seedance / Kling の動画生成は解像度未指定時の既定が 720p (`std` モード) に変わり、モデル未対応オプションはローカルで 400 エラーになる (#2459, #2480)。
- 本番サーバー (`pnpm start` / Docker) は SIGTERM 時に実行中エージェントのターン完了を待つようになった (`OPENMAIC_AGENT_RUNTIME_STOP_TIMEOUT_MS` 既定 10000ms、同梱 Compose は `stop_grace_period: 30s` / `25000ms`)。

## 戻し方

- マージコミットは `e3e29b5e5`、第一親は `79366b1d8`。コードを戻す場合は `git revert -m 1 e3e29b5e5` (push 前であれば `git reset --hard 79366b1d8`)。
- DB 移行は増えていないため、DB を戻す必要はない。
