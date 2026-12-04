# DeskHatch（desk）の移行メモ — Linux 版（Theta OS）

<!-- Linux 版は theta-os-by-nix の中で作る。Windows・Mac 版（deskhatch リポジトリ）のスレッドは、自分の節を足してよい -->

- 更新：2026-12-04
- スレッド：https://claude.ai/code/session_012DXkbxtWbxBxgLvTqWaxbo
- 状態：作業中（Linux 版の段階 1）

## 今と目標

| | 今 | 目標 |
| --- | --- | --- |
| リポジトリ名 | deskhatch（Windows・Mac）。Linux 版は theta-os-by-nix の `shell/` | 同じ（Linux 版は Theta OS のシェルの一部として配る） |
| アプリ ID | — | app.thetahatch.desk |
| 署名 | — | Android ではないので対象外 |
| 更新 | Windows・Mac はアプリ内の自動更新 | Linux 版は NixOS の毎日の自動更新（theta-os-by-nix の flake） |
| 共通設定 | — | Vault の `.theta/settings.json`（`ui.skin` を Theta OS のテーマと対応させる。段階 4） |
| データの置き場所 | 端末内（localStorage） | 端末内。ボタンとドロワーの設定は DeskHatch の書き出しファイルと同じ形 |
| 対応 OS | Windows・Mac | ＋ Linux（Theta OS：Hyprland＋Quickshell） |
| スキン | DeskHatch のテーマ | Theta OS のテーマ（SECURED・DARK・LIGHT・GAZEE）。スキンとの対応は段階 4 |

## 方針

- Electron は Wayland で「最前面・枠なし・画面上端の予約」がきれいにできないので、Linux 版は Quickshell（QML）で作り直す。上のバーにボタンを並べ、真下にドロワーを出す
- 設定は DeskHatch の書き出しファイル（`{ app: "smartsuite.next", version: 1, data: { "ss.tabs": … } }`）と同じ形で `~/.config/theta/deskhatch.json` に置く。Windows・Mac で書き出したファイルをそのまま置けば、同じボタンが並ぶ（Linux で使えない種類は飛ばす）
- 種類ごとの作り方（**Web ページの埋め込みはしない**。本家は webview で埋め込むが、Linux 版は自前の UI で描く）
  - メール・カレンダー・ToDo：Google のデータを GNOME オンラインアカウント経由で取り（テストユーザー登録なし）、QML で描く。テーマの色・書体にそのまま揃う
  - `folder`・`files`：QML のファイル一覧（画像はサムネイル、開くのは既定のアプリ）
  - `tool`：`clock`（タイマー・ストップウォッチ）・`clipboard`（cliphist の履歴）から
  - 自前の UI にできない Web サービス（Gemini・マップ・翻訳など）：ボタンから Chrome のアプリ窓で開く（埋め込まない）
- 段階：1 ボタンとドロワー・メール・カレンダー・フォルダ・道具 → 2 クリップ・ランチャー・ToDo → 3 Vault の共通設定・スキン

## 決めてほしいこと

- [ ] catalog/apps.json の desk の `platforms` に `linux` を足すか（Linux 版は Theta OS の一部としてだけ配る）

## 進み具合

- [x] claudemd：Theta.Hatch.Series を読んで作業（theta-os-by-nix はシリーズのアプリではないので CLAUDE.md は足さない）
- [ ] appid：対象外（Linux 版はパッケージ ID を持たない）
- [ ] signing：対象外
- [ ] update：NixOS の自動更新
- [ ] settings：段階 4
- [ ] rename：対象外
- [ ] release：theta-os-by-nix の main に入れた時点で配布

## 実機で確かめること

- [ ] GNOME オンラインアカウントで Google を登録し、メール・カレンダーが読める
- [ ] ドロワーの外を押すと閉じる
- [ ] GPD Pocket 2 の狭い画面でボタンがあふれない
