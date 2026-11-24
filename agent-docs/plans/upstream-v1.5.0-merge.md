# Upstream v1.5.0 の取り込み

## 目的と範囲

- 本家 `THU-MAIC/OpenMAIC` のタグ `v1.5.0` (`98a57ebe`) をフォークにマージする。開始時点の main は `53ce0d59`。
- rc.3 以降は 36 コミット、374 ファイル。DB の移行ファイルの追加・変更はない (`git diff --name-only` で確認)。
- パッケージ: editor 0.0.13、generation 0.3.33、renderer 0.2.4 (本家)。

## 衝突と解決

衝突は 5 ファイル。本家 #2325 がブラウザ読み上げを文ごとの `BrowserSpeechPlayer` に作り直したことと、フォークの「講座の言語で読む」変更が重なった。

- `lib/audio/browser-tts-preview.ts`、`lib/hooks/use-browser-tts.ts`、`lib/playback/engine.ts`: 本家の版を採り、フォークの変更を新しい構造へ載せ直した。
- `lib/hooks/use-discussion-tts.ts`: 本家の版に、`courseSpeechLanguage` の算出と `getSettings` への `courseLang` を足した (`ttsLanguage` などフォークの他の変更は保持)。
- `tests/audio/detect-speech-lang.test.ts`: フォーク版の import を `browser-speech-text` に変更。
- `lib/audio/browser-speech-text.ts`: 独自の `detectSpeechLang` をやめて `speech-language` に一本化し、`resolveBrowserVoice` に `courseLang` を追加 (ベトナム語の音声の束縛は維持)。
- `SpeechLineSettings` に `courseLang` を追加。エンジンは `getSpeechLanguage` から渡す。
- エンジン: 音声のない行は、サーバー側プロバイダーでもブラウザ読み上げで読む (フォーク既存の動作を維持)。ブラウザの音色は、ブラウザ読み上げを選んだときだけ使う。
- `tests/hooks/speech-locale.test.ts`: 新プレーヤーは音声一覧の読み込みを待つため、偽の音声を 1 つ返すようにした。
- `@openmaic/generation` を 0.3.34 に上げた (本家 0.3.33 とフォークの 0.3.33 が同じ版番号で内容が違っていたため)。

## 検証結果

- `pnpm install --frozen-lockfile`、`pnpm check`、`tsc --noEmit`、`pnpm lint` (エラー 0 件) は成功。版番号チェックは本家タグ・開始時点の main のどちらを基準にしても成功。
- 単体テスト全体 (Node 24、`openmaic.yml` なし): 16,542 件成功、786 件スキップ、45 件失敗 (5 ファイル)。失敗は既知のもの (IndexedDB 系、JDK なし、render-service の依存なし) で、rc.3 の取り込み時と同じ件数。
- `pnpm build`: 成功。
- 未実施: E2E、PG テスト、実機での読み上げの聞き取り。

## 戻し方

- マージコミットの第一親は `53ce0d59`。`git revert -m 1 <マージコミット>`。DB の移行は増えていないので DB を戻す必要はない。
