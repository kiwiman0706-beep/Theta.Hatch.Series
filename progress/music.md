# Theta Music Hatch（music）の移行メモ

- 更新：2026-11-15
- スレッド：https://claude.ai/code/session_012DXkc2Wd5iBmicj8ba39vG
- 状態：実機確認待ち（1.9.0 を Releases に公開：v1.9.0、check_apk.py で確認済み）

## 今と目標

| | 今（1.0.0+1、ブランチ `claude/exciting-allen-w4q8gm`） | 目標 |
| --- | --- | --- |
| リポジトリ名 | `Theta.Music.Hatch`（既定ブランチが作業ブランチ。`main` が無い。Release・タグも無い） | 同じ（改名なし）。`main` を作り、既定ブランチを `main` に |
| アプリ ID | `com.thetahatch.theta_music`（Kotlin のパッケージも同じ） | `app.thetahatch.music`（Kotlin も `app.thetahatch.music`） |
| 署名 | `android/key.properties`（Git 管理外）があればその鍵、無ければデバッグ鍵。CI（`build-apk.yml`）はデバッグ鍵で Artifacts に置くだけ | 共通鍵（Secret の 4 つ、別名は `ANDROID_KEY_ALIAS`）。`release.yml` で `ThetaMusicHatch-<版>.apk` を Release に |
| 更新 | 仕組み無し（APK を手で入れ直し）。インストール権限も無い | ハブに頼む（`app.thetahatch.action.UPDATE`、無ければ Releases を開く）。設定に「今の版」「更新を確認」 |
| 共通設定 | 全部このアプリで入力（WebDAV／DSM の URL・ユーザー・パスワード・2 段階認証のデバイストークン、スキン） | ハブの `info`（`ui.skin`・`nas.url`・`nas.user`・`nas.shareRoot`）と `secret/nas.password`・`secret/nas.deviceToken`（承認つき）を読む。ハブが無ければ今までどおり |
| データの置き場所 | 曲は NAS の `music`（WebDAV か Audio Station で直接読む）。ノートは利用者が指定した NAS のフォルダに Obsidian 形式で書き出し（Dataview）。ライブラリの索引・お気に入り（アルバム・アーティスト・WebDAV の曲）は端末内。DS audio の曲のお気に入りは Audio Station の★評価 | 曲は今のまま（Vault に入れない）。ノートは NAS の Theta Vault（`Obsidian/Theta Vault/Music/`）に `theta: music/album@1`・`id` 付きで、`Music/アルバム.base` を置く。お気に入りもノートに持たせ、Vault から戻せるように |
| 対応 OS | Android | Android。Windows・Mac は Flutter のデスクトップ版で可能（下の方針） |
| スキン | iPod（クリックホイール）と Theta（HUD：dark・light・pop・alert・scifi・system） | Theta スキンを `ui.skin` の 11 種（term・braun・soft・window・lcd を追加、色は `skins.json`）に。iPod はこのアプリ独自の見た目として残す（決めてほしいこと） |

## 方針

### 移行の順番

1. 橋渡し版は作らない（catalog の決定どおり Music はデータ移行なし。端末だけのデータは下の表のとおり小さい）
2. 新しい版（`app.thetahatch.music`・共通鍵・ハブに頼む更新・共通設定・Theta Vault への書き出し）＝初めての Release
3. Windows・Mac 版は次の版から（Flutter のデスクトップビルド）

### 改名・ID 変更で直すところ

- `android/app/build.gradle.kts`：applicationId・namespace。Kotlin のフォルダ `com/thetahatch/theta_music` → `app/thetahatch/music`（`MainActivity.kt` の package）
- Manifest：表示名 `Theta Music` → `Theta Music Hatch`、`<queries>` にハブ 2 つ（`app.thetahatch.home`・`app.thetahatch.kidshome`）。ContentProvider・FileProvider は今は無い
- `lib/main.dart`：通知チャンネル ID `com.thetahatch.theta_music.playback` → `app.thetahatch.music.playback`
- MethodChannel 名 `theta_music/voice`・`theta_music/click` と Dart のパッケージ名 `theta_music`（`pubspec.yaml`・テストの import）はアプリの中だけなので変えない（変えても可）
- ワークフロー：`build-apk.yml`（デバッグ鍵・Artifacts）→ `release.yml`（Secret 4 つ、`main` への push で `v<版>` のタグと Release、APK は 1 つ）。`tools/check_apk.py` で確認
- README：署名の説明（`key.properties`）、ビルド手順、Release・自動更新、共通設定の説明
- 既定ブランチ：`main` を作る（Release は `main` への push で動かす）
- Releases の URL：`https://github.com/kiwiman0706-beep/Theta.Music.Hatch/releases/latest`（改名なしなので変わらない）
- Google Cloud：新 ID の Android クライアントは登録済み（2026-11-06）。今は Google 連携を使っていない

### 端末の中にしか無いデータ

| もの | 移し方 |
| --- | --- |
| 接続設定（WebDAV／DSM の URL・ユーザー・パスワード・デバイストークン） | ハブから受け取る。ハブが無ければ入れ直し（パスワードは書き出さない） |
| ライブラリの索引（`library.json`）・ジャケットのキャッシュ | 移さない（NAS からもう一度スキャン・取得すれば同じものができる） |
| お気に入り（アルバム・アーティスト、WebDAV の曲） | 移行版で Vault のノート（`favorite: true`）から戻せるようにする。今の版から入れ替える分は、書き出し済みならノートから戻る。数が少なければ付け直し |
| お気に入り（DS audio の曲） | NAS の★評価なので移行不要 |
| 見た目・再生の設定（スキン・クリック音・シャッフルなど） | 入れ直し（数項目）。スキンはハブの `ui.skin` |

### Home の棚（`/shelf`、spec §4.2）— コード済み（2026-11-12、`1fc66d6`）

- `ShelfProvider`（authority `${applicationId}.theta`、読み書きとも権限 `app.thetahatch.permission.SHARE`）。`query /shelf` で 1 行 1 つ：
  - `favorites`「お気に入り」：お気に入りの曲（1 枚にまとめる）・アルバム・アーティスト
  - `recent`「最近再生」：最近再生したアルバム（新しい順、最大 20）
  - 合わせて 30 件まで。`text`・`color` は空。プレイリストはアプリに無いので出さない
- `image`：`content://<id>.theta/art/<md5>.img`（同じプロバイダの `openFile`、`r` だけ）
- `action`：`MainActivity` 宛ての `Intent`（action `app.thetahatch.music.PLAY`、extra `kind`＝album／artist／favsongs・`key`）を `toUri(URI_INTENT_SCHEME)`。押すと再生して Now Playing を出す
- 中身は Dart が `files/shelf/shelf.json` とジャケットに書くので、アプリが動いていなくても返せる。変わったら `notifyChange(content://<id>.theta/shelf)`
- 何を出すかは設定で選べる（お気に入り・最近再生、それぞれオン・オフ）
- 権限 `app.thetahatch.permission.SHARE` の**定義**は、本番の鍵で署名するときだけマニフェストに入れる（`src/series/`）。デバッグ鍵の APK に入れると、同じ権限を定義している Home（共通鍵）とぶつかって入らないため。今の ID のままだと authority は `com.thetahatch.theta_music.theta` なので、Home の棚に出るのは新 ID・共通鍵の版から

### Windows・Mac

- Flutter のデスクトップ版（Windows・macOS）でビルドできる見込み。WebDAV・Audio Station・スキャン・Vault への書き出しはそのまま動く
- 端末ごとに作り直す所：バックグラウンド再生（`just_audio_background` は Android のみ → デスクトップは不要か別の仕組み）、音声検索（Android の音声入力 → デスクトップは文字検索のみ）、クリック音（SoundPool → 音声ファイルで代用）
- シリーズの §4（共通 Web UI＋Electron）とは作りが違う。Web（PWA）版は、ブラウザから自宅 NAS（http・別オリジン）へは混在コンテンツと CORS で直接つなげないため難しい

## 決めてほしいこと

- [x] 移行の計画 → この計画で進める（2026-11-12）
- [x] iPod の見た目 → このアプリ独自の見た目として残す。`ui.skin` は Theta スキン側に当てる（2026-11-12）
- [x] Theta スキン → シリーズの 11 種に増やす（2026-11-12）
- [x] ハブから NAS を受け取ったときの方式 → DS audio を既定、WebDAV も選べる（2026-11-12）
- [x] ノートの書き出し先 → NAS の Theta Vault だけ（`Obsidian/Theta Vault/Music/`）（2026-11-12）
- [ ] ノートの書き出し先の既定を `music/_Theta Vault/Music/` に変える（ライブラリと同じ共有フォルダ。2026-11-20 決定、`THETA_VAULT_SPEC.md` §4）
- [x] ノートの形 → Dataview をやめて `.base`、`theta: music/album@1`・`id` を付ける（2026-11-12）
- [x] 最初の Release の版 → 1.0.0（2026-11-12）
- [x] Windows・Mac → 次の版で Flutter のデスクトップ版（2026-11-12）
- [ ] 既定ブランチを `main` に切り替える（GitHub の Settings → General → Default branch。利用者）

## 進み具合

<!-- 移行ボードの手順と同じ名前。済んだら [x]。確認スクリプトがこの行を読む -->
- [x] claudemd：CLAUDE.md に Theta.Hatch.Series への参照
- [x] appid：アプリ ID を新しい ID に（`app.thetahatch.music`、Kotlin も `app/thetahatch/music`）
- [x] signing：共通鍵の Secret で署名（`release.yml`。別名は `ANDROID_KEY_ALIAS` から。APK の SHA-256 を確かめる）
- [x] update：更新をハブに頼む形に（`app.thetahatch.action.UPDATE`、無ければ Releases。インストール権限なし）
- [x] settings：共通設定をハブから受け取る（`ui.skin` に合わせる・変えたら書き戻す。NAS の接続先・パスワード・デバイストークンは「Home の NAS の設定を使う」で）
- [x] rename：改名後の名前に合わせて URL・リンクを直した（リポジトリ名は変わらず。表示名・通知チャンネル・README）
- [x] shelf：Home の棚（`/shelf`）に対応（コード済み。効くのは新 ID・共通鍵の版から）
- [x] release：新しい版を Releases に出した（v1.0.0、2026-11-12。`ThetaMusicHatch-1.0.0.apk`・SHA256SUMS）

## やったこと（2026-11-12）

- スキン：Series の `skins.json` から `lib/ui/hud/skins.g.dart` を生成（`tool/gen_skins.py`）。11 種（system を含む）。作り（角丸・影・書体・背景の模様）も主なところを真似
- Theta Vault：既定の書き出し先を `Obsidian/Theta Vault/Music`。ノートに `theta: music/album@1`・`artist@1`・`id`（名前から決まる UUID 形）、`nas_path` は `nas://music/…`、リンクは Vault のルートから、`アルバム.base`・`アーティスト.base`（無いときだけ）、`.theta/vault.json` に `music`
- お気に入りを Vault のノートから戻す（`favorite: true` と曲の表の ★）。WebDAV・File Station の両方で往復を確認
- パスワード・デバイストークンを端末内で暗号化（flutter_secure_storage。前の版の平文から移す）
- `main` を作成。`release.yml`（`main` への push でタグ・Release、APK は `ThetaMusicHatch-<版>.apk` 1 つ、パッケージ名・版・鍵を確認）。作業ブランチは `build-apk.yml`（デバッグ鍵）
- `TESTING.md` に実機で未確認のことを書いた

### 1.0.1（2026-11-13）

- Theta スキンは縦横どちらでも（タブレットの横向き）。iPod スキンは縦に固定のまま
- 幅が広いと Now Playing を 2 列、低い画面（横向きのスマホ）はタブを印に・見出しを小さく

### 1.1.0・1.2.0（2026-11-13）

- 1.1.0：Theta スキンを iPod と同じ操作（リスト・クリックホイール・MENU で戻る）の配置に作り直し（横：左にタブ付きのリスト、右に再生中とホイール／縦：上にリスト、下に再生中とホイール）。再生中の曲名のずれ・キューに前の曲が出ない不具合を修正
- 1.2.0：just_audio_background をやめて audio_service で再生中を知らせる（通知・ロック画面・Bluetooth）。Android Auto の一覧（お気に入り・最近再生・アーティスト・アルバム）と音声の「〇〇を再生」。ジャケットは `content://app.thetahatch.music.art/…`（キャッシュの画像だけ、読み取りのみ）。ビジュアライザー（Android の Visualizer、録音の許可が要る）

### 1.3.0（2026-11-13）

- Theta のホイールにフォーカス（再生中：回す＝音量・中央＝シーク・MENU＝リストへ／リスト：選ぶ・決定・戻る）。曲を選ぶと再生中へ
- 再生中のパネルはジャケットを背景いっぱいに、ビジュアライザーは曲名と進み具合の間。リストにサムネイル
- アーティストの「すべての曲」を曲のアーティストで絞る、続けて選んだときに古い曲順が入らないように
- ローカルの Claude に音楽の整理・`cover.jpg`・Vault のノートを頼む文：決まりは Theta.Music.Hatch の `docs/naming-convention.md`、頼む文は `docs/PROMPT_LOCAL_ORGANIZE.md`（Movie と同じ形。アプリの書き出しと同じ形・id、棚、ミュージックビデオ、整理の記録）

### 1.4.0（2026-11-15）

- ホイールに、その時の操作の案内（MENU の下「上の階層へ／再生中へ／リストへ」「長押し 音声検索」、中央「SELECT／SEEK／VOLUME」「長押し ★」、リングの下側に「← VOLUME →」など）。設定 → Wheel Guide で消せる

### 1.5.0・1.6.0（2026-11-15）

- 1.5.0：Theta のいちばん上の階層をモードの一覧に（iPod の Music メニュー。☆ Favorites が先頭、左のタブも同じ並び）。モードのいちばん上で MENU → モードの一覧 → 再生中
- 1.6.0：アーティスト・アルバム・曲の一覧の先頭に ☆ お気に入り（設定 → Favorites First）

### 1.7.0（2026-11-18）

- Theta：Fold の広げた画面など、幅 600 以上で縦横がほぼ同じ画面も横並びに（設定 → Layout：Auto・Wide・Tall）
- 左のタブに文字も出せる（設定 → Tab Labels）。モードの一覧で MENU → タブが文字付きに広がる → もう一度で再生中へ
- 1.7.1：いちばん上の階層でタブが文字付きのときは、右のモードの一覧を出さず、タブだけが左側いっぱいに（同じ一覧を 2 つ出さない）。Movie Hatch 向けの伝言は Theta.Music.Hatch の `docs/PROMPT_MOVIE_LAYOUT.md`

### 1.7.2（2026-11-19）

- 棚（`▶`）：Music の直下に `▶` で始まるフォルダがあれば、その中だけを曲として読む（Movie と同じ。棚が無ければ全部）。`_` で始まるフォルダと `▶ミュージックビデオ` は読まない
- ミュージックビデオの置き場所・名前を決めて `spec/THETA_LIBRARY_SPEC.md` §4・§4.1 に書いた（`▶ミュージックビデオ/<アーティスト>/<アーティスト> - <曲名> (<年>).mp4`＋`.nfo`＋`-thumb.jpg`）。動画の再生は後の版

### 1.8.0（2026-11-20）

- 整理の記録（`/music/_整理の記録/<日時>.csv`、Movie と同じ形）を読んで、曲のお気に入りを新しい場所に付け替える（スキャンのたび、未適用の記録だけ）
- 音楽の整理ルール `docs/naming-convention.md` と頼む文 `docs/PROMPT_LOCAL_ORGANIZE.md` を作った（Movie の 8Tube と同じ形）

### 1.9.0（2026-11-20）

- 接続方式に File Station を足した（Movie・Book と同じ。WebDAV Server・Audio Station 不要。ログインは DS audio と同じでセッションは `FileStation`）。WebDAV・DS audio も残す。シークに要る Range への応答は、本物の DSM で未確認（Movie と同じ確認待ち）
- 残り：Vault の置き場所が `/music/_Theta Vault/Music/` に変わった（THETA_VAULT_SPEC §4、2026-11-20）ので、アプリの書き出しの既定を次の版で合わせる
- 依頼（2026-11-21、NAS 整理のスレから）：**アルバムアーティストが空の曲のまとめ方**。今は `groupArtist` が曲のアーティストに戻るので、タグの無いオムニバスや、連名の曲があるアルバムが歌手ごとに別のアルバムに分かれ、アーティスト一覧に参加アーティストが並んでややこしい。アルバムアーティストが空のときは、①同じアルバムのフォルダの曲を 1 枚にまとめ、②アルバムアーティストは親のフォルダ（`▶棚/<アーティスト>/<アルバム>/` の `<アーティスト>`。`Various Artists` ならそれ）を使う、にしてほしい。NAS の `/music` は naming-convention v1.2 §3 のとおりタグでそろえる作業中（オムニバスは `Various Artists`、連名の曲も主なアーティスト）

### 1.10.0（2026-12-05）

- Linux 版（x64、`ThetaMusicHatch-<版>-linux-x64.tar.gz` を同じ Release に。APK は 1 つのまま）。再生は libmpv（just_audio_media_kit）、MPRIS、キーボード操作。Android だけの機能（音声入力・クリック音・ビジュアライザー・振動・ハブ・棚）は出さない。更新は Releases ページを開く。鍵束が無ければパスワードは設定ファイル（600）。NixOS ではそのままでは動かないことがある（steam-run・nix-ld か Nix のパッケージに）
- スキン AURUM（velvet の地・agency の台）と DUSK・NOTE の地。skins.json の 15 種すべて選べる

### 1.10.1（2026-12-05）

- Linux 版を `spec/THETA_LINUX_SPEC.md` に合わせた（progress/desk.md の Music への返し 5 つ）：Hyprland・sway で GTK の帯を描かない（§3）、`.desktop`・アイコンを `app.thetahatch.music`・512×512（§2）、Android 用チャンネルを Linux で呼ばない（§4）、`~/.config/theta/hatch.json` の `ui.skin` に追従（設定 → Follow Theta OS。起動時とファイルの変化。手で Theme を選ぶと Off）（§5）、`/nix/store/` から動いているときは「Theta OS の更新で入ります」（§6）、README に NEEDED と dlopen（§1）
- **Desk（theta-os-by-nix）へ**：tar.gz の `share/` は新しい名前 `app.thetahatch.music.desktop`・`.png` になった。`pkgs/theta-music-hatch/default.nix` の installPhase が読む古い名前 `theta-music-hatch.*` も、移行のあいだ写しとして入れている（壊れない）。新しい名前に移したらこのファイルに一言ください。写しを消す

### 1.10.2（2026-12-05）

- AURUM のクリックホイールを金の円盤に（磨いた金・溝・照り、縁の刻みが回る、中央は紺のレーベル）

## 実機で確かめること

- [ ] 共通鍵の APK が入る（古いアプリはアンインストールしてから）
- [ ] ハブ（Home）から NAS の設定・パスワード・デバイストークンを受け取れる（デバイストークンの使い回しは Synology 次第で未確認）
- [ ] 「更新する」でハブの更新画面が開く／ハブが無ければ Releases が開く
- [ ] Theta Vault への書き出しと、ノートからのお気に入りの復元
- [ ] 再生・バックグラウンド再生・音声検索・クリック音（いずれも実機未確認）
- [ ] Home の棚にお気に入り・最近再生のジャケットが並び、押すと再生する（実機未確認）
- [ ] タブレットの横向き・回転（Theta スキン）
- [ ] Android の再生中の通知・ロック画面、Android Auto（提供元不明のアプリを許可）
- [ ] ビジュアライザー（マイクの許可、音に合わせて動く）
- [ ] Linux 版：実際のデスクトップ（Hyprland など）で MPRIS・鍵束・音の出力、NixOS での動かし方
