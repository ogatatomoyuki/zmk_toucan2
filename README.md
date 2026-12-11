# zmk_toucan2 — beekeeb Toucan2 36 ZMK ファームウェア

艦隊共通 OSM キーマップ（Atreus 正本準拠）を beekeeb Toucan2 36 に載せたもの。
upstream は [beekeeb/zmk-keyboard-toucan2](https://github.com/beekeeb/zmk-keyboard-toucan2)（fork）。

所有台帳 [[keyboards.md]] #22 / 検討メモ [[keyboards_candidates.md]] §2.2。

---

## 機体

| 項目 | 値 |
|------|-----|
| 機種 | beekeeb **Toucan2 36**（36キー版。42キー版と PCB・shield は共通） |
| MCU | **Seeed XIAO nRF52840 Plus**（`seeeduino_xiao_ble`）。2026-12-11 実機のブートローダが `Model: Seeed XIAO nRF52840 Plus` と名乗って確定 |
| 接続 | BLE / USB |
| ポインタ | **Azoteq TPS43 マルチタッチトラックパッド**（右半身・I2C 0x74） |
| ディスプレイ | nice_view 互換（左半身・`nice_view_gem`） |
| スイッチ | Choc v1 Kailh Sunset（タクタイル）ホットスワップ |
| バッテリー | **402030（約200mAh・20.5×32×4.2mm）／Molex PicoBlade 51021-0200（1.25mmピッチ）／左右で2個**（2026-12-02 購入済） |

## キーマップ

`config/toucan.keymap` が唯一の正。層は **BASE / NAV / SYM / FUN / TOUCH / SCROLL**。

Charybdis Nano・Corne NightGlide・Corne 36 MX・Keyball39・ALU40・meteorite40 と
同じ操作体系（hold-tap 完全排除・Callum式 One-Shot・NAV+SYM=FUN のトライレイヤー）。

### upstream から意図して変えたところ

| 箇所 | upstream | ここ | 理由 |
|---|---|---|---|
| キーマップ全体 | QWERTY + 修飾キー常設 | 艦隊共通 OSM | 他の9台と指を揃える |
| 1本指スクロール | `scroller` を **NAV(1) と SYM(2)** に適用 | **SCROLL 層のときだけ** | NAV は「MB1 を押しながらポインタで範囲選択」をする層。NAV 中ずっとスクロールだとその操作が死ぬ（2026-11-12 Charybdis 実機で判明。meteorite40 も同じ理由で NAV=BALL_OFF） |
| 層4 | `is_touching_processor` が `&mo 4` を叩くが**層4が存在しない** | **TOUCH 層として実体化** | 宙に浮いた参照を潰す。SCROLL を4番に置くと**パッドに触れた瞬間スクロール層に入る**ので5番へ |
| 成果物名 | 既定 | `toucan2_36_left` / `_right` | ダウンロードしたとき取り違えない |

> ⚠️ **`config/toucan_left.conf` と `config/toucan_right.conf` は upstream が置いた
> シンボリックリンク**で、実体は `boards/shields/toucan/` 側を指している。
> 「upstream を汚さずユーザー上書きを置く場所」だと思って `cat >` で書くと、
> **リンクをたどって shield 本体の設定を丸ごと潰す**（`CONFIG_INPUT_TPS43` =
> トラックパッドのドライバまで消える）。2026-12-02 に一度やった。
> ここに何か足すなら**追記（`>>`）**にするか、shield 本体を直接直すこと。

**2本指スクロールとピンチズームはハード側のジェスチャ**（公式 overlay の `scroll;` / `zoom;`）で、
層に関係なく常時効く。だから meteorite40 のような ⌘+スクロールのズーム代替キーは置いていない。

---

## 列位置 — 2026-12-11 実機で確定

**最外列（左 col0 / 右 col11）が未実装。** 当初の推定どおりだった。
`main`（`TOUCAN36_OUTER_DROPPED 1`）が正しい変種で、焼くのは `toucan2_36_left.uf2`。

### 確かめた方法

出荷時ファームのまま左半身を USB で繋ぎ、**上段の左から5キーを左から順に打った**。
出荷時（upstream）の上段は `Tab Q W E R T` なので、

| 出た文字列 | 意味 |
|---|---|
| **`qwert`**（5文字） | 最外列が未実装 ← **これだった** |
| `qwer`（4文字＋先頭にTab） | 最外列が実装されている（`alt-outer-present` ブランチ） |

> 公式ドキュメントは 36/42 の列の違いに一切触れていない（docs.beekeeb.com の
> Toucan/Toucan2 全ページと FAQ を 2026-12-11 に確認。キー数も配列図も無い）。
> **一次情報は実機しか無い。**

`TOUCAN36_OUTER_DROPPED` を 0/1 で切り替えると英字が1列ぶんずれる。
**コンボの位置も一緒に動く**（`POS_Q` などのマクロ経由。数値直書きにすると
コンボだけ古い位置に取り残され、「焼けたのにブートローダーに入れない」という
形で後から出る）。ブランチは `main` = 既定 / `alt-outer-present` = 別解。

## ビルドとフラッシュ

`firmware/` に**両方の列変種**が入っている（Git管理外。CIから取り直せる）。

| ファイル | 中身 |
|---|---|
| `toucan2_36_left.uf2` | **既定**（最外列が未実装の前提） |
| `toucan2_36_altcol_left.uf2` | **別解**（最外列が実装されている前提） |
| `toucan2_36_right.uf2` | 右半身。**2変種で同一**（下記） |
| `toucan2_settings_reset.uf2` | 設定消去 |

> **右半身は変種に関係なく1つでよい。** ZMK のスプリットはキーマップを
> **セントラル（左）側だけが持つ**。周辺機（右）は行列をスキャンして
> キー位置を送るだけなので、キーマップを変えてもバイナリが変わらない。
> 実際 2変種の右のハッシュは一致する。
> ➡️ **列の前提を間違えても、焼き直すのは左だけで済む。**

1. コミット・プッシュで GitHub Actions が走る（`.github/workflows/build.yml`）。
   **fork は Actions が既定で無効**なので、最初に1回有効化が要る。
   自動で起動しないときは `gh workflow run build.yml -R <owner>/<repo> --ref <branch>`。
2. `gh run download <run_id> --dir firmware/` で取得。
3. XIAO の **RST ボタンをダブルタップ**して UF2 ブートローダへ入れる
   （ボリューム名は XIAO 系。マウントされたら `cp *.uf2 /Volumes/<名前>/`）。
4. 左右それぞれに焼く。**データ通信できる USB ケーブル**を使うこと（充電専用だと見えない）。

### 物理リセットボタンを使わずに入る

艦隊共通のコンボを入れてある。**同じ半身のキーだけ**で成立するので、片側だけ USB に
挿した状態でも効く。

| 操作 | 左半身 | 右半身 |
|---|---|---|
| `&bootloader`（焼き用） | **Q + B + 親指内側（SYM）** | **P + N + 親指内側（BSPC）** |
| `&sys_reset`（再起動） | **Q + B + 親指の内側から2番目（SPC）** | **P + N + 内側から2番目（ENT）** |

### ペアリングがおかしくなったら

`toucan2_settings_reset` を左右に焼く → 本体ファームを焼き直す。

---

## 初回の焼きでハマったところ（2026-12-11 実機）

**出荷時ファームには `&bootloader` も `&sys_reset` も無い。** upstream のキーマップが
持つバインディングは `&bt &kp &mkp &mo &studio_unlock &trans` の6種だけ。
つまり**初回だけは物理の RST ボタンしか入口が無い**。本リポジトリのコンボ
（Q+B+親指内側）は、焼いたあとに初めて効く。

**RST ボタンは裏面にある。** 天面を探しても無い。ケースを裏返し、USB-C コネクタの
すぐ脇のスリットから米粒大のタクトスイッチが覗いている。公式の持ち方は
「人差し指でアクリル板を支え、親指を裏から回して押す」。指の腹では届かないので
つまようじか SIM ピンを使う。2回の間隔は半秒以内。

**1200bps タッチは効かない。** ZMK は USB CDC（`/dev/cu.usbmodem*`）を出すが、
DTR を落としても DFU に落ちない。物理ボタンの代替にはならない。

**充電専用ケーブルだと USB デバイスとして一切列挙されない。** このとき
**ディスプレイは点灯する**（給電はされているため）ので「繋がっているのにキーが
効かない」と見える。`ioreg -p IOUSB -w 0` に機体が出るかで切り分ける。公式も
データケーブルを使えと名指しで警告している。

**書き込み時の `could not copy extended attributes ... Device not configured` は正常。**
転送完了と同時に基板が再起動してボリュームが外れるために出る。公式も
「Disk Not Ejected Properly の警告は無視してよい」と書いている。

## 既知の未確認事項

- **ディスプレイの有無**。注文明細に単体記載が無く、`nice_view_gem` を upstream のまま
  有効にしてある。実機に無ければ描画先が無いだけで害は無い。
