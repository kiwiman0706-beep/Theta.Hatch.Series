# Theta AURUM for Windows 11（msstyles）の移行メモ

<!-- テーマ（Windows のビジュアル スタイル）。アプリではないので ID・署名・更新ハブは使わない -->

- 更新：2026-12-05
- スレッド：https://claude.ai/code/session_012DXkbxFGzYGoVaTHJ18Bxg
- 状態：実機確認待ち

## 今と目標

| | 今 | 目標 |
| --- | --- | --- |
| リポジトリ名 | theta-msstyles | theta-msstyles（テーマなので Theta.<名前>.Hatch にしない。改名するなら要相談） |
| アプリ ID | なし | なし（テーマ） |
| 署名 | なし | なし（msstyles の署名は SecureUxTheme が無効化） |
| 更新 | 手動（`install.ps1 -Rebuild`） | 手動（Windows Update で aero.msstyles が変わったら作り直す） |
| 共通設定 | なし | なし |
| データの置き場所 | なし | なし |
| 対応 OS | Windows 11 | Windows 11 |
| スキン | aurum（Theta OS の SECURED） | aurum |

## 方針

- 利用者の PC の `aero.msstyles` を元に、色の表と画像を aurum の役割色（bg・panel・raised・fg・line・accent・accent2・launch）へ変えて `Aurum.msstyles` を作る。Microsoft のファイルは同梱しない
- 押しボタンは agency の台（角を切った紺の台、金のグラデーションの縁、内側の細い金の線、ホバーで青い光）に描き直す
- 壁紙は Theta OS の velvet.jpg を SECURED の色に寄せたもの
- タスクバー・スタート・設定は XAML なので、アクセント（金）とスタート・タスクバーの色（紺）を `set-accent.ps1` で寄せる
- 色の写しは `aurum/palette.json`。正本は `design/skins/skins.json` の aurum と theta-os-by-nix の `themes/secured.json`

## 決めてほしいこと

- [ ] 作品一覧（README）に「関連」として載せるか
- [ ] main への反映（このスレッドでは作業ブランチ ccr-fb1e0d54-si8j32 まで）

## 進み具合

- [x] claudemd：CLAUDE.md に Theta.Hatch.Series への参照
- [ ] release：実機で確かめて main に

## 実機で確かめること

- [ ] 標準の Windows 11（24H2）の aero.msstyles から作り、SecureUxTheme で当たる
- [ ] 言語ファイル（ja-JP）が読まれ、テーマ名・書体が正しい
- [ ] メモ帳・コントロール パネル・ファイル ダイアログ・タスク マネージャーで文字が読める
- [ ] set-accent.ps1 でタスクバーとスタートが紺になる
- [ ] 150%・200% で押しボタンの角が崩れない
