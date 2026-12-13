# デザインガイドライン

Theta Hatch シリーズの見た目は **Theta.Home.Hatch のスキン**に揃えます。
利用者が Home で選んだスキンを、ほかのアプリも同じように使えるようにするのが目標です。

![スキン見本](skins/preview.png)

## 1. スキン

| `ui.skin` | 名前 | 見た目 |
| --- | --- | --- |
| `system` | 端末に合わせる（既定） | 端末がダークなら `dark`、ライトなら `light` |
| `dark` | ダーク | 計器盤（HUD）風：黒地にオレンジ 1 色、細い線、四角い角 |
| `light` | ライト | 紙のような地に墨色の文字、濃いめのオレンジ |
| `pop` | POP（カラフル） | クリームの地に墨色の太い線、コーラル・イエロー・ミント。角丸と右下の影、ゴシック体 |
| `alert` | ALERT（警報画面） | 黒地に橙の文字、警告の赤・正常の緑。太い警告の帯、走査線 |
| `scifi` | SCI-FI（操作卓） | 黒に近い青緑の地に方眼、黄・水色・緑 |
| `term` | TERMINAL（緑の端末） | 黒地に蛍光の緑、見出しは反転した帯、全部等幅、流れる文字の列 |
| `braun` | BRAUN（白い家電） | 生成りの地にオレンジ 1 色、めくり時計、浮き出た角丸の台、丸いアイコン |
| `soft` | SOFT（浮き出し） | 線を使わず影で台が浮き出る、大きな角丸、淡いオレンジ・青・緑・赤 |
| `window` | WINDOW（昔のパソコン） | 水色の地に白い方眼、クリームの窓にオレンジのタイトルバー、太い線と右下の影 |
| `lcd` | LCD（液晶ゲーム機） | くすんだ黄緑の地に濃い緑、全部等幅、液晶の数字の時計、画素の横線 |
| `dusk` | DUSK（夕暮れのガラス） | 明るい珊瑚色から青緑へのグラデーションに薄い方眼。区画の台は地が透ける暗い青緑のガラス（`card`）、縁が accent 色でぼんやり光る。コーラル・ミント・紫・黄、角丸、ゴシック（Home 1.20.0 から、1.21.0 でガラスに） |
| `note` | NOTE（手帳） | 薄いラベンダーの地に点の方眼、紺の太い線の白いカード。見出しはフォルダの耳のような色の札（青・緑・桃）、端のタブはパステルの丸い札（Home 1.21.0 から） |
| `gazee` | GAZEE（90 年代のデスクトップ） | 青い机の地に、灰色の立体的な窓（左上が明るく右下が暗い縁）、見出しは左上の黄色い札。Home ではアイコンを「テーマの絵」にすると立体の 90 年代アイコンを Gemini で描く（Home 1.23.0 から） |
| `aurum` | AURUM（紺と金の操作卓） | Theta OS の SECURED に合わせる。紺のベルベットの地、角を切った台に金のグラデーションの縁と内側の細い金の線、外へ青い光の影（`agency`）、金の細長い英字の見出し。テーマの絵のアイコンは紺のベルベットに金の浮き彫り（Home 1.28.0 から、1.28.1 で SECURED に）|
| `studio` | STUDIO（灰色の製図台） | 上の青みがかった濃い灰色から下のほぼ白への縦のグラデーション。区画は薄い白の台を細い線で囲み、見出しは上に小さな灰色の文字。選んでいるものは黒い帯に白い文字。テーマの絵は細い線の製図風（Home 1.30.0 から） |

5 つ目以降（2026-11-07、Home 0.36 から）は、色のほかに作り（`style`・`radius`・`font`・`shadow`・`iconShape`）も持ちます。`dusk` の影 `glow` は、accent 色の細い縁（55%）と外側のぼかし（35%、14dp）です。色の `card`（省略可）は区画の台の色で、無ければ `panel` を使います（DUSK だけ半透明）。`note` の作りは、区画の見出しを左上の色の札（フォルダの耳）にし、紺の 2dp の線で囲みます。WebView 版などで作りまで真似できないときは、色だけ使えば十分です。

色の値はすべて [`skins/skins.json`](skins/skins.json) にあります（**これが正本**）。

| ファイル | 使うアプリ |
| --- | --- |
| [`skins/skins.json`](skins/skins.json) | 正本。どの言語からでも読める。AI への指示にも |
| [`skins/theta-skins.css`](skins/theta-skins.css) | WebView・Web 版（Meishi・Mensetsu・Oekaki など HTML の UI）。`<html data-theta-skin="pop">` で切り替え |
| [`skins/ThetaSkins.kt`](skins/ThetaSkins.kt) | Jetpack Compose（Home・KidsHome など）。`paletteFor(skin, isSystemInDarkTheme())` |
| [`skins/preview.html`](skins/preview.html) | 5 つを並べた見本 |
| [`hud-kit/`](hud-kit/README.md) | Home 0.15 時点の部品一式（Compose の部品・View の res・CSS・書体と OFL ライセンス）。ダーク／ライトの HUD の作り方はここが詳しい |

CSS と Kotlin は生成ファイルです。色を変えるときは `skins.json` を直して `python tools/gen_skins.py`。

## 2. 共通の決まり

1. **色の役割を守る**：地（bg・panel・raised）、文字の 3 段（fg・muted・faint）、線（line）、主な色（accent）。accent は「選んでいる」「主な操作」「問題がある」ところだけ
2. **3 つの群の色**：フォルダ＝accent、ウィジェット・予定など＝widget、起動＝launch（POP・ALERT・SCI-FI で色分けされる）
3. **形**：POP 以外は角を丸めない（ボタン・入力欄だけ左上を 8dp 落とす）、線は 1dp。POP は角 10dp、線 1.5dp、ボタンに右下の影
4. **書体**：見出し・時計は Oswald、ラベル・数字・ボタンは Share Tech Mono、日本語は端末の書体。POP はすべて端末のゴシック
5. **英字の小さなラベル**（`SYS.TIME`、`[ LIST ]`）を見出しに添える。大文字・字間広め・faint
6. **一覧は縞模様**（zebra を奇数行に）。行の間に隙間を作らない
7. **飾り**：ALERT は走査線と太い警告の帯、SCI-FI は方眼（`backdrop`・`hazard`）
8. 書体を同梱するときは `hud-kit/licenses/` の OFL も一緒に入れる

## 3. 各アプリの対応のしかた

1. 設定に「スキン」（system・dark・light・pop・alert・scifi）を置く。既定は `system`
2. 値はシリーズの設定 `ui.skin`（`spec/THETA_SHARED_SETTINGS.md`）として Vault の `.theta/settings.json` に書く。「シリーズに合わせる」なら、Home などほかのアプリで変えたスキンがそのまま届く
3. 画面の色は直接書かず、必ず役割（`--accent`、`p.accent` など）から取る
4. 5 つのスキンすべてで、文字が読めること・横にはみ出さないことを確かめる（`preview.html` と見比べる）

> Android の同じ端末の中で、Home がいま選んでいるスキンを Vault を待たずに知りたい場合は、`spec/THETA_SHARED_SETTINGS.md` §4 の `ContentProvider`（同じ署名鍵のアプリ同士）で `info` に `ui.skin` を足す形を想定しています（未実装）。
