# Theta Mail Hatch（mail）の移行メモ

- 更新：2026-12-30（0.3.0）
- スレッド：https://claude.ai/code/session_012DXkbzchtzssjxQpvkoEjJ
- 状態：作業中（0.3.0 で Android 版と PC・スマホの同期を追加。実機は未確認）

話題ごとにメール・LINE・電話メモ・資料をまとめ、返信待ちとタスクを見失わないためのアプリ。

## 今と目標

| | 今 | 目標 |
| --- | --- | --- |
| リポジトリ名 | `theta.mail.hatch`（非公開） | `Theta.Mail.Hatch`（公開） |
| アプリ ID | デスクトップ `app.thetahatch.mail` | 同じ。Android も同じ ID |
| 署名 | CI は共通鍵の Secret で署名し、指紋を照合する。Secret が未登録のため APK は未配布 | 共通鍵（Secret の 4 つ、別名 thetahatch） |
| 更新 | Windows は electron-updater、Mac は通知、Android はハブに頼む（どれも公開するまで働かない） | Android はハブに頼む |
| 共通設定 | Vault の `.theta/settings.json`（`ui.skin`・`gemini.model`）。Android はハブから | 同じ |
| データの置き場所 | アプリの中の暗号化ファイル。Vault へは PC から書き出しだけ | 同じ（2026-12-30 に決定） |
| 対応 OS | Windows・Mac（Electron）、Android（WebView）、単体 HTML | Web・Linux も |
| スキン | 15 種（`theta-skins.css`） | 同じ |

## 方針

- 試作（0.1.0、単体 HTML＋Python のブリッジ）を取り込み、ブリッジを Electron に置き換えた
- メールは送信しない。Gmail の下書きまで
- PC とスマホの同期：Drive の `appDataFolder` に、端末の鍵で暗号化した変更を置く（scope `drive.appdata`）。項目ごとに後から直した方を採る。サーバーは持たない。決まりはアプリ側の `docs/SYNC.md`
- Vault は書き出しだけで、正本はアプリの中（利用者の決定。メールは機密が多く、Vault は平文のため）
- 使う Google API：Gmail（新しい）・People・Calendar・Tasks・Drive・Sheets。デスクトップ版でも OAuth を使うので、種類「デスクトップ アプリ」のクライアントが 1 つ要る。Android 用は `app.thetahatch.mail` ＋共通鍵の SHA-1

## 決めてほしいこと

- [ ] 共通鍵の Secret 4 つを `theta.mail.hatch` に登録する。登録後に Actions の「Release」を手で実行すると、同じ版に APK が付く
- [ ] リポジトリを公開するか（自動更新と、ハブからの更新に要る）
- [ ] 一覧への追加（シリーズのスレッドへ）：`catalog/apps.json`・README の作品一覧・`tools/repos.txt`、`spec/THETA_GOOGLE_SETUP.md` の API の表に Gmail API と `drive.appdata`

## 進み具合

- [x] claudemd：CLAUDE.md に Theta.Hatch.Series への参照
- [x] appid：アプリ ID を新しい ID に
- [ ] signing：共通鍵の Secret で署名
- [x] update：更新をハブに頼む形に（ハブはハブ機能）
- [x] settings：共通設定をハブから受け取る（ハブは配る側）
- [ ] rename：改名後の名前に合わせて URL・リンクを直した
- [x] release：新しい版を Releases に出した（v0.3.0、Windows・Mac・単体 HTML。APK は Secret の登録待ち。Android 14 のエミュレータでは動作を確認）

## 実機で確かめること

- [ ] Windows・Mac でのインストール、起動、再起動後の読み込み
- [ ] 本物の Google アカウントでの許可、差分取り込み、下書き
- [ ] PC とスマホの同期（デスクトップと Android のクライアントで `appDataFolder` が共有されること）
- [ ] Android の実機：許可、QR、LINE からの共有、ウィジェット、Fold、ハブからの更新と共通設定
- [ ] 書き出した Vault を Obsidian で開く
