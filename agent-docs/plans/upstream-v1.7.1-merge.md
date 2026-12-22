# Upstream v1.7.1 の取り込み

## 目的と範囲

- 本家 `THU-MAIC/OpenMAIC` のタグ `v1.7.1` (`5452b1bd5`) をフォークにマージする。開始時点の main は `d20a75c0c`。
- v1.7.0 以降は 2 コミット (`ff6526364`, `5452b1bd5`)、18 ファイル。共有プロバイダートランスポートで展開後レスポンスボディの上限を強制するパッチリリース (モデル一覧 8 MiB、非ストリーム LLM 応答 32 MiB、画像・動画 API 応答 64 MiB、メディアダウンロード・TTS 音声 200 MiB、ストリーム LLM 応答およびその他 256 MiB。モデル一覧超過時はリトライせず HTTP 502 を返す)。
- DB 移行、設定・環境変数、API 仕様、依存関係 (`pnpm-lock.yaml`)、および `@openmaic/*` パッケージの変更はいずれもなし (ルート `package.json` のみ `1.7.0` → `1.7.1`)。

## 衝突と解決

衝突は 0 件。両側が変更したファイルは `lib/audio/tts-providers.ts` の 1 ファイルのみで、変更箇所が独立していたため自動マージで双方の変更を保持した。

- `lib/audio/tts-providers.ts`: 本家追加の `MAX_PROVIDER_MEDIA_BYTES` import と `ttsFetch` の `maxResponseBytes` 指定 (119〜150 行目付近) と、フォークの Qwen / MiniMax / ElevenLabs 講座言語対応 (978〜1450 行目付近) が競合なく同居。
- `@openmaic/*` パッケージ: `v1.7.1` で変更がないため、`dsl` (`0.14.1`)・`generation` (`0.3.40`) を含め版番号は据え置き。

## 検証結果

マージコミットは `c65b23715` (第一親 `d20a75c0c`、第二親 `5452b1bd5`)。

- フォーク独自差分の保全: 取り込み前の `git diff --numstat v1.7.0 d20a75c0c` とマージ後の `git diff --numstat v1.7.1 c65b23715` が全 80 ファイルで行数まで完全一致。`git diff --numstat v1.7.0 v1.7.1` と `git diff --numstat d20a75c0c c65b23715` も全 18 ファイルで完全一致。`git diff --check v1.7.1` も問題なし。
- 版番号チェック (`scripts/check-package-version-bumps.mjs`): `v1.7.1` 基準 (`dsl` 0.14.0 → 0.14.1、`generation` 0.3.38 → 0.3.40) と開始時点の main (`d20a75c0c`) 基準の両方で合格。
- 契約チェック: `check-internal-dependency-ranges.mjs`、`check-i18n-keys.mjs` (12 ロケール)、`check-node-engine-contract.mjs` (38 依存) はすべて合格。
- 静的解析: `tsc --noEmit` (エラー 0)、`eslint` (エラー 0、警告 18 は v1.7.0 と同じ)、`prettier . --check` (追跡対象ファイルはすべて適合; 警告 52 件はすべて未追跡の旧 `public/vendor/maic-importer/` 配下)。
- 関連単体テスト: `v1.7.1` の追加・変更テスト (`provider-response-limit` 18 件、`model-fetch`、`model-fetch-timeout`、`provider-result-fetch`、`inline-images`)、プロバイダー通信・ダウンロード系テスト 14 ファイル (274 件)、およびフォーク関連テスト (`tests/audio/`・フック・再生・エクスポート・生成・エージェントランタイム) の計 96 ファイル 1,356 件がすべて合格。
- `pnpm build`: 成功 (コンパイル 31.9s、型チェック 18.6s、77 ページ生成、追跡ファイルの変更なし)。
- 未実施: 単体テスト全体一括実行、E2E、PG 契約テスト、実機での画面・読み上げ確認。

## 運用上の注意

- DB 移行、設定・環境変数、API の変更はなく、既存環境のまま起動できる。
- プロバイダーからの展開後レスポンスに上限が掛かるようになったため、異常に大きなモデル一覧応答 (8 MiB 超) は HTTP 502 を返し、TTS 音声応答は 200 MiB、非ストリーム LLM 応答は 32 MiB、ストリーム LLM 応答は 256 MiB が上限となる。通常の利用範囲に影響はない。
- 前回 (`v1.7.0`) から残っている未追跡の `public/vendor/maic-importer/` はそのまま残置している (不要であれば削除可)。

## 戻し方

- コードは `git revert -m 1 c65b23715` (push 前であれば `git reset --hard d20a75c0c`)。
- DB 移行の変更はないため、DB を戻す必要はない。
