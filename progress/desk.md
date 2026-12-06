# DeskHatch（desk）の移行メモ — Linux 版（Theta OS）

<!-- Linux 版は theta-os-by-nix の中で作る。Windows・Mac 版（deskhatch リポジトリ）のスレッドは、自分の節を足してよい -->

- 更新：2026-12-05
- スレッド：https://claude.ai/code/session_012DXkbxtWbxBxgLvTqWaxbo
- 状態：作業中（Linux 版の段階 1・2 は済み。実機での確認待ち。次は段階 3）

## 今と目標

| | 今 | 目標 |
| --- | --- | --- |
| リポジトリ名 | deskhatch（Windows・Mac）。Linux 版は theta-os-by-nix の `shell/` | 同じ（Linux 版は Theta OS のシェルの一部として配る） |
| アプリ ID | — | app.thetahatch.desk |
| 署名 | — | Android ではないので対象外 |
| 更新 | Windows・Mac はアプリ内の自動更新 | Linux 版は NixOS の毎日の自動更新（theta-os-by-nix の flake） |
| 共通設定 | Theta OS が `~/.config/theta/hatch.json` に `ui.skin` を書く（2026-12-05） | ＋ Vault の `.theta/settings.json`（段階 4） |
| データの置き場所 | 端末内（localStorage） | 端末内。ボタンとドロワーの設定は DeskHatch の書き出しファイルと同じ形 |
| 対応 OS | Windows・Mac | ＋ Linux（Theta OS：Hyprland＋Quickshell） |
| スキン | DeskHatch のテーマ | Theta OS のテーマ（SECURED・DARK・LIGHT・GAZEE）。スキンとの対応は段階 4 |

## 方針

- Electron は Wayland で「最前面・枠なし・画面の端の予約」がきれいにできないので、Linux 版は Quickshell（QML）で作り直し、Theta OS のシェルに統合する
- 画面の構成（上下のバーで挟み、左右の端にタブ）
  - 上：左＝メニュー（θ）、中央＝検索（打つそばから下へ伸びる）、右＝状態とシステムトレイ
  - 下：ドックとランチャー（START＝すべてのアプリ）、通知の領域
  - 左右の端：HomeHatch のようなタブ。押すとその側からドロワーが出る
- タブの中身は HomeHatch の「ふつうのタブ」の形（1 つのタブに中身をいくつでも、全幅か半分）。**Web ページは埋め込まない**
  - 予定・メール：GNOME オンラインアカウントで Google にログイン（テストユーザー登録なし）し、自前の UI で描く。メールは一覧まで、読む・書くは Chrome の Gmail
  - フォルダ：一覧・グリッド、サムネイル、Space で QuickLook（Sushi）
  - 時計・タイマー・ストップウォッチ、クリップボードの履歴
  - Web サービス（Gemini・マップなど）：Chrome のアプリ窓で開くボタン
  - MUSIC：Music Hatch と同じく Tailscale 経由で NAS の音楽（WebDAV・Audio Station）、再生は mpv。棚はライブラリ規則（`music` 直下の `▶` の棚）
- 設定は `~/.config/theta/tabs.json`。DeskHatch の書き出しファイル（`{ app: "smartsuite.next", … }`）を読み込むと同じボタンに変換（Web ページは Chrome で開くボタン）
- 段階：1 タブとドロワー・予定・メール・フォルダ・道具・トレイを上へ → 2 HomeHatch から（カテゴリーのタブとジャンル分け・START・アイコン・声で起動（Vosk＋Gemini の呼び方））・人・通知 → 3 MUSIC（BGM）・Clip・Vault の共通設定とスキン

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

## 段階 1 の進み（2026-12-04）

- [x] 左右の端のタブとドロワー（`shell/AgencyRail.qml`、並びは `~/.config/theta/tabs.json`）
- [x] フォルダ（格子・一覧、画像は縮小表示）・時計とタイマーとストップウォッチ・クリップボード履歴・Web ボタン（アプリの窓で開く）
- [x] システムトレイを上のバーの右へ
- [x] GNOME オンラインアカウント・evolution-data-server・gnome-keyring（`modules/system/accounts.nix`）と `theta-accounts`（予定・未読メールを JSON に）
- [x] 予定（今日から数日・月の表）とメール（未読。押すと Gmail で開く）のドロワー
- [x] 下のバー：START（全アプリ・絞り込み・右クリックでドックへ）と通知（SECURED ではシェルが受け取り、右下に出して、ベルから一覧）
- [x] DeskHatch の書き出しファイルから tabs.json を作る（`theta-theme tabs-import`。Web のページはメール・カレンダーは自前の表示へ、ほかは WEB タブのボタンへ。電卓・ランチャーなどは持ってこない）
- [x] タブの編集（帯の右クリック：並べ替え・左右の移動・名前・幅・削除・追加・取り込み・初期化）
- [x] フォルダで Space ＝中身をのぞく（Sushi）。ふだんのファイラーを Nautilus（縮小表示）に、Yazi はキーボード用に

## 段階 2 の進み（2026-12-04）

- [x] ジャンル（HomeHatch のプリセット＋開発・AI・Office・文書）。START の左にジャンル、「仕分ける」で 1 つずつ（おすすめを光らせる）。`~/.config/theta/genres.json`
- [x] 端のタブに「ジャンルのアプリ」
- [x] 声で起動（`theta-voice`：Vosk 日本語の小さいモデルをはじめて使うときに落とす、pykakasi でかな、アプリの読みは Gemini で一度だけ）。HomeHatch の VoiceMatch と同じ点数の付け方。`Super + M` と START の長押し
- [x] 人（Google 連絡先を evolution-data-server から）：お気に入りの顔・メールを書く（Gmail）・Meet・コピー・Google 連絡先で開く・貼り付けて登録（Gemini で読み取り → 確かめて保存）
- [x] 通知のタブ（HomeHatch の NoticeRules と同じ条件：アプリ・含む言葉・除く言葉）。通知の控えはファイルに残す
- LINE は外す（Linux で動く公式のものが無い。Chrome 版も 2027-01-26 で終わる）

## 段階 3 の方針

- BGM：シェルに MPRIS の操作を置き、NAS の音楽は mpv の BGM 道具で（Music Hatch の Linux 版は先に作らない）
- Clip：Memo Hatch と統合。Vault の `Memo/` に Memo の形で書く
- Vault の共通設定とスキンの対応

## Hatch の Linux 版を Theta OS に入れる（2026-12-05）

- [x] Theta Music Hatch 1.10.0 を `pkgs/theta-music-hatch`（Releases の tar.gz を autoPatchelf、libmpv は LD_LIBRARY_PATH）。x86_64 の全ホストに入る。ヘッドレスの sway で起動を確認（接続先の画面まで）
- [x] `scripts/update-hatch.sh`：`pkgs/theta-*-hatch` を Releases の最新の正式版に上げる
- [x] `theta-theme` が `~/.config/theta/hatch.json`（`ui.skin`）を書く。SECURED → aurum、DARK → dark、LIGHT → light、GAZEE → gazee
- [x] Linux 版の決まりを `spec/THETA_LINUX_SPEC.md` に（README の要点 18、FOR_APP_REPOS の読むもの）
- Music への返し（Music のスレッドで直してもらうこと。`progress/music.md` は触らない）：
  - Hyprland で GTK の見出しの帯と Theta OS の帯（hyprbars）が 2 本になる → spec §3
  - `.desktop`・アイコンの名前を `app.thetahatch.music` に（Theta OS 側ではパッケージで付け替えて済ませている）→ spec §2
  - `theta_music/series` の MethodChannel を Linux でも呼んでいて MissingPluginException がログに出る → spec §4
  - `hatch.json` の `ui.skin` を読んでスキンを合わせる → spec §5
  - 「更新」は `/nix/store/` から動いているとき「Theta OS の更新で入ります」に → spec §6
- [x] spec §9「シェル統合」（2026-12-06）：棚の JSON（`~/.local/state/theta/shelf/`）、`--open <id>` と 1 つだけ動かす、ファイルを開く `%U`・`MimeType`、MPRIS の名前と中身。Movie・Photo・Book の Linux 版はこれに従って各スレッドで作る
- [ ] Theta OS 側：端のタブに棚を出す（Movie・Photo・Book の Linux 版が出てから）

## 実機で確かめること

- [ ] GNOME オンラインアカウントで Google を登録し、メール・カレンダーが読める
- [ ] ドロワーの外を押すと閉じる
- [ ] GPD Pocket 2 の狭い画面でボタンがあふれない
- [ ] 声：マイクで聞き取れる・モデルを落とせる
- [ ] 貼り付けて登録で Google 連絡先に保存され、同期される
- [ ] Music Hatch：NAS につながる・音が出る・MPRIS（バーとメディアキー）・パスワードが鍵束に入る
