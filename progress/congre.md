# Theta Congre Hatch（congre）のメモ

- 更新：2027-01-02（0.5.0。MP4 で保存、再生ボタンを自動で押す）
- スレッド：https://claude.ai/code/session_012DXkbxwHJ5nvZHJcipnHz3
- 状態：実機確認待ち

録画が許可された学会のオンデマンド講演を、一覧から選んで録画・整理する Chrome 拡張。シリーズで初めての拡張機能。

## 今と目標

| | 今 | 目標 |
| --- | --- | --- |
| リポジトリ名 | `theta.congre.hatch`（公開） | 同じ（表記は `Theta.Congre.Hatch`） |
| アプリ ID | `app.thetahatch.congre`（拡張機能 ID は `cifebacoeppmpdecihgnpffakjghkfeo`） | 同じ |
| 署名 | 拡張機能専用の鍵（Google ドライブ「拡張機能の署名鍵」の ThetaCongreHatch.pem） | 同じ。Android の共通鍵は使わない |
| 更新 | CBCM（`dist/update.xml`）。録画デスクを開いている間は更新しない | 同じ |
| 共通設定 | なし。スキンはこのアプリだけ | 拡張機能から Vault を読む方法を検討 |
| データの置き場所 | 利用者が選んだフォルダー（録画・CSV・JSON） | NAS にも。Vault への記録は検討 |
| 対応 OS | Windows・Mac・Linux の Chrome 116 以降 | 同じ（Android の Chrome は拡張機能が使えない） |
| スキン | 15 種（`theta-skins.css`） | 同じ |

## 方針

- Chrome 拡張だけで作る。タブごとに映像と音が分かれ、裏でも録れ、CBCM で配れるため。比較はアプリ側の `docs/DESIGN.md`
- DRM の解除、視聴確認や設問の自動回答は作らない

## 決めてほしいこと

- [ ] 一覧への追加（シリーズのスレッドへ）：`catalog/apps.json` と README の作品一覧。`tools/repos.txt` は APK が無いので不要
- [ ] 拡張機能の決まり（署名鍵・CBCM・ID）を共通仕様に足すか

## 進み具合

- [x] claudemd：CLAUDE.md に Theta.Hatch.Series への参照
- [x] appid：アプリ ID を新しい ID に
- [ ] signing：共通鍵の Secret で署名（対象外。拡張機能の鍵で署名済み）
- [ ] update：更新をハブに頼む形に（対象外。CBCM で更新）
- [ ] settings：共通設定をハブから受け取る（対象外）
- [x] rename：改名後の名前に合わせて URL・リンクを直した
- [ ] release：新しい版を Releases に出した（配布は `dist/`）

## 実機で確かめること

- [ ] Windows の Chrome（MP4 の音が AAC か）と、実際の学会サイトでの録画
- [ ] CBCM からの配布と自動更新
- [ ] 長時間・一晩の連続録画、NAS への書き出し
