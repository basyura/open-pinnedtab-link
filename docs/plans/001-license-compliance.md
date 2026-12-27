# ライセンス対応計画

[フォーク元](https://github.com/YasuhiroABE/open-pinnedtab-link/tree/f7ace4e6f9593af517e04582d44931d538857a10) から変更した拡張機能を再配布するため、以下の項目を一つずつ確認し、完了した項目にチェックを付ける。

## 再配布に必要な対応

- [x] 1. ルートに `LICENSE` を追加する。[Apache License 2.0 の公式テキスト](https://www.apache.org/licenses/LICENSE-2.0.txt) と全文が一致することを確認する。
- [x] 2. 原作者の著作権表示と帰属表示を維持する。フォーク元との差分を確認し、`scripts/background.js` では削除されたメールアドレスを含む元の表記に戻す。
- [x] 3. 変更した各ファイルに改変した旨を明記する。下記の一覧を作業時に再確認する。
- [x] 4. `css/screen.css` に含まれる [Blueprint CSS 1.0.1 のライセンス](https://github.com/joshuaclayton/blueprint-css/blob/v1.0.1/LICENSE) を著作権表示ごと `THIRD_PARTY_LICENSES` に収録する。
- [x] 5. `Makefile` の配布対象に `LICENSE` と `THIRD_PARTY_LICENSES` を追加する。`make` で ZIP を作成し、同梱した両ファイルが原本と一致することを確認する。

### 項目 3 の対象ファイル

コメントを使えるファイルには、先頭付近に`Modified by basyura.` を記載した。

- [x] `Makefile`
- [x] `options.html`
- [x] `scripts/background.js`
- [x] `scripts/options.js`

`manifest.json` の説明文に改変表示を追加し、日英のメッセージに `modification_notice` を追加した。Chrome 159 で読み込み、日英の説明文、改変表示、設定画面のタイトルを確認した。

- [x] `manifest.json`
- [x] `_locales/en/messages.json`
- [x] `_locales/ja/messages.json`

## 推奨項目

- [x] `icons/` は調査の結果、再配布条件を確認できなかった。画像は現状維持とする。
- [x] `README.md` にフォーク元の URL、改変者、Manifest V3 対応を含む変更概要を記載する。
- [x] 自身の著作権表示は追加しない。
- [x] 設定画面で原作者の著作権表示の下に `Modified by basyura.` を併記した。Chrome で日英の表示を確認した。
- [x] 拡張機能名は `Open PinnedTab Link` のまま維持する。

## 判断の根拠

[Apache License 2.0 第 4 条](https://www.apache.org/licenses/LICENSE-2.0#redistribution) に基づく。フォーク元の該当コミットに `NOTICE` はないため、新規作成は不要。メールアドレスの復元は元の帰属表示をそのまま維持するための方針とする。
