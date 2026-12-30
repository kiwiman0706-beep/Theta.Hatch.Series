# Theta Mail Hatch（mail）の移行メモ

- 更新：2026-12-30（0.2.0）
- スレッド：https://claude.ai/code/session_012DXkbzchtzssjxQpvkoEjJ
- 状態：作業中（デスクトップ版 0.2.0。実機は未確認）

話題ごとにメール・LINE・電話メモ・資料をまとめ、返信待ちとタスクを見失わないためのアプリ。

## 今と目標

| | 今 | 目標 |
| --- | --- | --- |
| リポジトリ名 | `theta.mail.hatch`（非公開） | `Theta.Mail.Hatch`（公開） |
| アプリ ID | デスクトップ `app.thetahatch.mail` | 同じ。Android も同じ ID |
| 署名 | Android 版がまだ無い | 共通鍵（Secret の 4 つ、別名 thetahatch） |
| 更新 | Windows は electron-updater、Mac は通知（公開するまで働かない） | Android はハブに頼む |
| 共通設定 | Vault の `.theta/settings.json`（`ui.skin`・`gemini.model`） | Android はハブからも受け取る |
| データの置き場所 | アプリの中の暗号化ファイル。Vault へは書き出しだけ | 下の「決めてほしいこと」 |
| 対応 OS | Windows・Mac（Electron）、単体 HTML | Android・Web・Linux も |
| スキン | 15 種（`theta-skins.css`） | 同じ |

## 方針

- 試作（0.1.0、単体 HTML＋Python のブリッジ）を取り込み、ブリッジを Electron に置き換えた
- メールは送信しない。Gmail の下書きまで
- 使う Google API：Gmail（新しい）・People・Calendar・Tasks・Drive・Sheets。デスクトップ版でも OAuth を使うので、種類「デスクトップ アプリ」のクライアントが 1 つ要る

## 決めてほしいこと

- [ ] Vault を正本にするか。メールは機密が多く、Vault は平文なので、いまは書き出しだけにしている
- [ ] リポジトリを公開するか（自動更新と、ハブからの更新に要る）
- [ ] 一覧への追加（シリーズのスレッドへ）：`catalog/apps.json`・README の作品一覧・`tools/repos.txt`、`spec/THETA_GOOGLE_SETUP.md` の API の表に Gmail API

## 進み具合

- [x] claudemd：CLAUDE.md に Theta.Hatch.Series への参照
- [x] appid：アプリ ID を新しい ID に
- [ ] signing：共通鍵の Secret で署名
- [ ] update：更新をハブに頼む形に（ハブはハブ機能）
- [ ] settings：共通設定をハブから受け取る（ハブは配る側）
- [ ] rename：改名後の名前に合わせて URL・リンクを直した
- [x] release：新しい版を Releases に出した（v0.2.0、Windows・Mac・単体 HTML）

## 実機で確かめること

- [ ] Windows・Mac でのインストール、起動、再起動後の読み込み
- [ ] 本物の Google アカウントでの許可、差分取り込み、下書き
- [ ] 書き出した Vault を Obsidian で開く
