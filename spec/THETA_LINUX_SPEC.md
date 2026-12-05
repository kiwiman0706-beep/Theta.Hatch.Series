# Theta Hatch：Linux 版の決まり

Linux のデスクトップ版を作るときに気をつけること。主な行き先は **Theta OS**（NixOS＋Hyprland。リポジトリ kiwiman0706-beep/theta-os-by-nix）で、ほかの Linux（Ubuntu など）でも動くように作る。
最初の例は Theta Music Hatch 1.10.0（Flutter）。Theta OS への組み込みで分かったことを元にしています。

## 1. 配り方

- 同じ GitHub Release に `<名前>-<版>-linux-x64.tar.gz` を置く。SHA-256 は `SHA256SUMS-<版>.txt` に（APK と同じファイルに並べる）
- tar.gz の中身（Flutter の `build/linux/x64/release/bundle` そのまま＋`share/`）：

  ```
  <名前>-<版>/
    <実行ファイル>      data/  lib/
    share/app.thetahatch.<名前>.desktop
    share/app.thetahatch.<名前>.png       （512×512）
  ```

- **ライブラリを tar.gz に入れない**（libmpv・GTK など）。代わりに README の「Linux 版」に、要るものを全部書く：
  - リンクしているもの（`readelf -d` の NEEDED）
  - **起動してから探すもの（dlopen）**：libmpv など。リンクに出てこないので、書かないと Nix で包むときに漏れる
- 版は全プラットフォームで同じ。ビルドで埋め込む（例 `--dart-define=APP_VERSION=<版>`）
- x64 だけでよい（Theta OS が入る機械は x86_64。UTM の aarch64 版は Android 版か Web 版で）

## 2. 名前（ID）をそろえる

Wayland では、窓の **app_id** でドック・タスクバーが「どのアプリの窓か」を見分ける。次の 4 つを同じ `app.thetahatch.<名前>` にする：

| どこ | 値 |
| --- | --- |
| GTK のアプリ ID（Flutter は `linux/CMakeLists.txt` の `APPLICATION_ID`） | `app.thetahatch.<名前>` |
| `.desktop` のファイル名 | `app.thetahatch.<名前>.desktop` |
| `.desktop` の `Icon=`・`StartupWMClass=` | `app.thetahatch.<名前>` |
| アイコンのファイル名 | `app.thetahatch.<名前>.png` |

- `Exec=` はコマンド名だけ（置き場所は入れる側が書き換える）
- 窓のアイコンを実行ファイルの隣の `share/` から読むなら、そのファイル名もこれに合わせる

## 3. 窓のタイトルバー

- Flutter の雛形は Wayland だと **GTK の見出し（GtkHeaderBar）を必ず描く**。Theta OS（Hyprland）は自分で窓の上に帯と × を描く（hyprbars。設定で出し消しできる）ので、**帯が 2 本になる**
- タイル型の Wayland（Hyprland・sway）では GTK の帯を描かない。`my_application.cc` の `use_header_bar` を決めるところに足す：

  ```cpp
  const gchar* desktop = g_getenv("XDG_CURRENT_DESKTOP");
  if (desktop != nullptr && (g_strrstr(desktop, "Hyprland") || g_strrstr(desktop, "sway"))) {
    use_header_bar = FALSE;
    gtk_window_set_decorated(window, FALSE);   // 枠は Hyprland に任せる
  }
  ```

- GNOME・KDE など、ほかのデスクトップでは雛形のまま（KDE は GTK3 の窓に枠を付けないので、そこで外すと × が無くなる）
- 閉じる操作は窓の外にもある（Theta OS：Super+Q、下のドックの右クリック → 閉じる）。アプリの中に「終了」は要らない

## 4. Android だけの機能

- Android 専用の MethodChannel（ハブとの連携、ContentProvider など）は、**呼ぶ前に `Platform.isAndroid` で分ける**。Linux で呼ぶと MissingPluginException が毎回ログに出る
- 出さない機能（音声入力・振動・ホーム画面ウィジェットなど）は、画面からも消す（押しても何も起きないボタンを残さない）

## 5. 設定・秘密・データの置き場所

- XDG の場所を使う（Flutter は path_provider）：設定 `~/.config/app.thetahatch.<名前>/`、データ `~/.local/share/app.thetahatch.<名前>/`、キャッシュ `~/.cache/app.thetahatch.<名前>/`
- パスワード・トークンは**鍵束（Secret Service：gnome-keyring・KWallet）**に。Flutter は flutter_secure_storage（libsecret）。鍵束が無いときだけ、データの場所に本人だけ読める形（600）で置く。Theta OS は gnome-keyring がログインで開く
- **設定のハブ（Home・KidsHome）は Linux に無い**。代わりに Theta OS が次を用意する：
  - **スキン**：`~/.config/theta/hatch.json` の `ui.skin`（例 `{"ui.skin": "aurum", "theme": "secured", "at": "…"}`）。OS のテーマを切り替えると書き換わるので、起動時に読み、ファイルの変化を見て合わせ直す。無ければ自分の設定のまま。対応：SECURED → `aurum`、DARK → `dark`、LIGHT → `light`、GAZEE → `gazee`
  - Gemini の API キーは `~/.config/theta/gemini.key`（600）にある。使うのは利用者が「シリーズのキーを使う」を選んだときだけ（勝手に読まない）
  - シリーズ共通の設定（`ui.skin` 以外）は、今までどおり Vault の `.theta/settings.json`（[設定の引き継ぎ](THETA_SHARED_SETTINGS.md)）

## 6. 更新

- Linux 版は**アプリの中で自分を書き換えない**（spec §6.1 の自動更新は、Linux では入れる側が行う）
- Theta OS では、Release の Linux 版を Nix のパッケージ（`pkgs/theta-<名前>-hatch`）にして入れる。版を上げるのは `scripts/update-hatch.sh`（Releases の最新の正式版の版と SHA-256 を書き換える）→ main に積むと各 PC の毎日の自動更新で入る
  - そのため **Release の Linux 版のファイル名と中身の形を変えない**（変えるときは theta-os-by-nix の `pkgs/theta-<名前>-hatch/default.nix` も直す）。prerelease（`-` の付いた版）は入らない
- アプリの「更新」ボタン：実行ファイルが `/nix/store/` の下にあるときは「Theta OS の更新で入ります」と出す（Releases を開いても入れられないので）。ほかの Linux では Releases のページを開く

## 7. Linux らしく動かす

- 音楽・動画は **MPRIS** で操作できるように（Theta OS のバーとメディアキーが使う）
- 通知は freedesktop の通知（org.freedesktop.Notifications）。Theta OS では SECURED の通知の一覧に入る
- キーボードだけで使える（↑↓・Enter・Esc・Space、`/` で検索）。窓の大きさは 1100×760 くらいを初めに。Theta OS の画面は小さいもので論理 1280×800（GPD Pocket 2）・1440×900（MacBook Air）なので、窓を半分に並べた幅（640px 前後）でもはみ出さない
- 書体はアプリに同梱（Oswald・Share Tech Mono）。日本語は Noto Sans CJK JP があればそれ（Theta OS にはある）
- X11 だけの仕組み（窓の位置を決める、全体のホットキー）は使わない。Wayland と X11 の両方で動く

## 8. 確かめ方

- CI：ubuntu-latest で `apt install ninja-build libgtk-3-dev libsecret-1-dev`（＋使うもの、例 `libmpv-dev`）→ `flutter build linux --release`
- Theta OS（NixOS）で動くか：theta-os-by-nix の `pkgs/theta-music-hatch/default.nix` を写して名前・URL・hash・dlopen のライブラリを替え、`nix build .#theta-<名前>-hatch` → 起動
  - Nix で包むときの要点：`autoPatchelfHook`（GTK・libsecret など）、dlopen のライブラリは `LD_LIBRARY_PATH` で渡す、Android 用の JNI（`libdartjni.so` が求める `libjvm.so`）は `autoPatchelfIgnoreMissingDeps` で無視
- 画面の無い環境での確かめ：sway のヘッドレスで起動して撮る（OpenGL は Mesa を渡す）
- 実機（Hyprland）で確かめていないこと（MPRIS・鍵束・音の出力など）は `TESTING.md` に「未確認」と書く
