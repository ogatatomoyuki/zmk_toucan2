# zmk_toucan2 — beekeeb Toucan2 36 ZMK ファームウェア

艦隊共通 OSM キーマップ（Atreus 正本準拠）を beekeeb Toucan2 36 に載せたもの。
upstream は [beekeeb/zmk-keyboard-toucan2](https://github.com/beekeeb/zmk-keyboard-toucan2)（fork）。

所有台帳 [[keyboards.md]] #22 / 検討メモ [[keyboards_candidates.md]] §2.2。

---

## 機体

| 項目 | 値 |
|------|-----|
| 機種 | beekeeb **Toucan2 36**（36キー版。42キー版と PCB・shield は共通） |
| MCU | Seeed XIAO nRF52840（`seeeduino_xiao_ble`） |
| 接続 | BLE / USB |
| ポインタ | **Azoteq TPS43 マルチタッチトラックパッド**（右半身・I2C 0x74） |
| ディスプレイ | nice_view 互換（左半身・`nice_view_gem`） |
| スイッチ | Choc v1 Kailh Sunset（タクタイル）ホットスワップ |
| バッテリー | **401730（約150mAh）または 402030（約200mAh）／Molex PicoBlade 51021-0200（1.25mmピッチ）／左右で2個** |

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
| BLE名 | `Toucan` | `Toucan2 36` | 艦隊に同系機が多く、選択画面で紛れる |
| 成果物名 | 既定 | `toucan2_36_left` / `_right` | ダウンロードしたとき取り違えない |

**2本指スクロールとピンチズームはハード側のジェスチャ**（公式 overlay の `scroll;` / `zoom;`）で、
層に関係なく常時効く。だから meteorite40 のような ⌘+スクロールのズーム代替キーは置いていない。

---

## ⚠️ 最初に1つだけ確かめること — 列位置

**この点だけ一次情報で裏が取れていない。** 焼く前か、焼いた直後に確かめること。

公式 shield は 36キー版と42キー版で**共通**で、PCB は片側6列ぶんスキャンする。
36キー版はそのうち1列が未実装になる。**どの列が落ちているか**が公式ドキュメントにも
リポジトリにも書かれていない。ここでは **小指側の最外列（左 col0 / 右 col11）が未実装**
という前提で書いている（公式が shield を1つしか出していないこと、Piantor(42)→Cantor(36)
の系譜からの推定）。

### 確かめ方

出荷時のファームのまま、**左半身を USB で繋いで一番左上のキーを押す**。

| 出た文字 | 意味 | やること |
|---|---|---|
| **Q** | 最外列が未実装＝**前提どおり** | そのまま焼く |
| **Tab** | 最外列が実装されている | `config/toucan.keymap` の `#define TOUCAN36_OUTER_DROPPED 1` を **0** にして焼き直す |
| 何も出ない | 想定外 | 報告すること。ZMK Studio（zmk.studio に USB 接続）で物理レイアウトを見れば確定する |

`TOUCAN36_OUTER_DROPPED` を 0/1 で切り替えると英字が1列ぶんずれる。
**それ以外は何も変わらない**ので、間違えても1行直して焼き直すだけで済む。

---

## ビルドとフラッシュ

1. コミット・プッシュで GitHub Actions が走る（`.github/workflows/build.yml`）。
   **自動で起動しない場合は `gh workflow run build.yml`**（meteorite40 で踏んだ挙動）。
2. `gh run download <run_id> --dir firmware/` で取得。
   `toucan2_36_left-seeeduino_xiao_ble-zmk.uf2` / `toucan2_36_right-...uf2`。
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

## 既知の未確認事項

- **列位置**（上記）。これだけは実機で1回押せば決まる。
- **ディスプレイの有無**。注文明細に単体記載が無く、`nice_view_gem` を upstream のまま
  有効にしてある。実機に無ければ描画先が無いだけで害は無い。
- **MCU が XIAO nRF52840 "Plus" かどうか**。公式商品説明は Plus と書くが注文メールに
  記載が無い。`seeeduino_xiao_ble` でどちらも焼ける。
