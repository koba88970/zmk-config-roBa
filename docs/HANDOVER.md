# roBa 引き継ぎ資料

このリポジトリの設定を**他のアシスタント／他の人が引き継ぐため**の文書です。
キーマップそのものは `config/roBa.keymap` を読めば分かります。ここに書くのは
**「なぜその値なのか」「何を踏むと壊れるか」「何が未解決か」**です。

最終更新時点の HEAD: `a76bc3e`（Raise trackball CPI from 800 to 1600）

---

## 1. 環境

| 項目 | 内容 |
|---|---|
| キーボード | roBa（kumamuk-git 設計）42キー分割 |
| 右手 | 親指トラックボール PMW3610 / **セントラル（central）** |
| 左手 | ロータリーエンコーダ EC11 / ペリフェラル |
| MCU | Seeeduino XIAO BLE |
| ホスト | Mac mini / macOS / **US配列** |
| ZMK | `zmkfirmware/zmk` の **`v0.3-branch`**（main ではない） |
| トラックボールドライバ | **`kumamuk-git/zmk-pmw3610-driver`**（本家 ZMK のものではない） |

`config/west.yml` にこの2つが固定されています。**本家 ZMK のドキュメントと挙動が違う箇所があるので、
PMW3610 まわりは必ず kumamuk-git 側の Kconfig を読むこと。**

---

## 2. キー位置番号

ZMK のコンボや `key-positions` で使う番号です。`boards/shields/roBa/roBa.dtsi` の
`default_transform` が定義しています。

```
行1（上段）    0  1  2  3  4              5  6  7  8  9
行2           10 11 12 13 14 15       16 17 18 19 20 21
行3           22 23 24 25 26 27       28 29 30 31 32 33
行4           34 35 36 37 38 39          40 41        42
```

デフォルトレイヤーでの対応:

| 番号 | キー | 番号 | キー |
|---|---|---|---|
| 0-4 | Q W E R T | 5-9 | Y U I O P |
| 10-14 | A S D F G | 17-21 | H J K L ' |
| 15 | エンコーダ押し込み | 16 | `;` |
| 22-26 | Z X C V B | 29-33 | N M , . / |
| 27 | 左 Shift | 28 | 右 Shift |
| 34-39 | Ctrl Opt Cmd 英数 Space かな | 40-41 | ⌫ ↵ |
| 42 | **Esc** | | |

### ⚠️ Esc（42番）の物理位置を間違えないこと

**42番は右手の一番外側の列の最下段**です。`P → ' → / → Esc` と縦に並んでいます。
**親指キーではありません。**

`roBa.dtsi` の物理座標で確認できます（x=1200 の列が最外列）:

```
P    : x=1200, y=37
'    : x=1200, y=137
/    : x=1200, y=237
Esc  : x=1200, y=337   ← 42番
```

親指クラスタは 40（⌫ / x=650）と 41（↵ / x=763）です。

---

## 3. ファイルの役割

| ファイル | 決めるもの | 書き込み先 |
|---|---|---|
| `config/roBa.keymap` | キーマップ、レイヤー、コンボ、マクロ、hold-tap の判定 | **右手のみ** |
| `boards/shields/roBa/roBa_R.conf` | トラックボール、BLE、電池報告 | **右手のみ** |
| `boards/shields/roBa/roBa_L.conf` | 左手の電池報告など | 左手のみ |
| `boards/shields/roBa/roBa.dtsi` | 物理配置、マトリクス、**エンコーダ分解能** | **左右両方** |
| `config/west.yml` | ZMK とドライバのバージョン | 左右両方 |
| `build.yaml` | CI でビルドする対象 | — |

---

## 4. 変更 → 書き込みの手順

### 4-1. 編集は GitHub 上で直接行う

```
GitHub → config/roBa.keymap → 鉛筆アイコン → 編集 → Commit
```

**KeymapEditor（GUI）は使わないこと。理由は 5-1。**

### 4-2. GitHub Actions のビルドを確認する

commit すると自動でビルドが走ります。**ただし走らないことが実際にありました。**
Actions タブの最上段が最新コミットのものか、日時が新しいかを必ず確認してください。
走っていなければ `Run workflow` から手動実行できます。

### 4-3. uf2 を書き込む

Actions の成功した run → `firmware` をダウンロード → 展開。

| 変更した内容 | 書き込む対象 |
|---|---|
| キーマップ（`roBa.keymap`） | **右手だけ**（`roBa_R-seeeduino_xiao_ble-zmk.uf2`） |
| `roBa_R.conf` | 右手だけ |
| `roBa.dtsi` / `west.yml` | **左右両方** |
| ペアリングが壊れたとき | 左右両方に `settings_reset` → そのあと本体ファーム |

**キーマップを解釈するのはセントラル（= 右手）なので、キーマップ変更で左手に書き込む必要はありません。**
（`boards/shields/roBa/Kconfig.defconfig` で `SHIELD_ROBA_R` に
`ZMK_SPLIT_ROLE_CENTRAL=y` が設定されています）

書き込み方法: リセットボタンをダブルクリック → USB ドライブとしてマウント → uf2 をコピー。

---

## 5. 地雷（これを知らないと必ず壊す）

### 5-1. KeymapEditor で保存すると設定が消える

**3回以上、実際に消えています。** 保存のたびに以下が削除されます:

- コンボの `layers = <0>`
- コンボの `require-prior-idle-ms`
- `behaviors` 内のカスタム behavior 定義

`layers = <0>` が消えると、**コンボがマウスレイヤーのクリックや矢印を横取りし、
「たまにクリックが効かない」という再現性の低い不具合**になります。原因究明に非常に時間がかかります。

実際、`roBa.keymap` の `behaviors` ブロックには `&msc`（マウスホイール）behavior の
**コメントだけが残り、定義本体が消えた跡**があります。

**→ 編集は必ず GitHub 上で直接行うこと。**

### 5-2. USB 接続中は出力が USB 優先になる

ZMK の `app/src/endpoints.c`:

```c
static enum zmk_transport preferred_transport = ZMK_TRANSPORT_USB;
/* Used if multiple endpoints are ready */
```

**USB を挿していると、BLE プロファイルを切り替えても出力は USB に出ます。**
`&bt BT_SEL` が効いていないように見えますが、BLE 側では正しく切り替わっています。
（`BT_SEL` / `BT_CLR` は BLE に直接作用するので、USB 接続中でも操作自体は有効です）

BLE 側の動作を確認したいときは **USB を抜いてから**試すこと。

### 5-3. `scroll-layers = <4>` はハードコード

```c
&trackball {
    scroll-layers = <4>;
};
```

**レイヤーを並べ替えたり削除したら、この数字を必ず確認してください。** 追従しません。

### 5-4. レイヤー名 `layer_6` は 6番目（インデックス 5）

定義順に 0,1,2,3,4,5 なので、**`layer_6` を指すのは `&mo 5`** です。名前に釣られないこと。

### 5-5. macOS に Ctrl が取り残される

**`&kp LC(UP_ARROW)`（Mission Control）は使わないこと。**

macOS が画面を奪う瞬間に Ctrl の離上イベントが届かず、Ctrl が押しっぱなしになります。
その結果:

- `j` `o` `d` などが抜ける（Ctrl+文字がショートカットとして食われる）
- 左クリックが右クリックになる（macOS の Ctrl+クリック）
- キーの長押しリピートが効かない

**→ `&kp C_AC_DESKTOP_SHOW_ALL_WINDOWS` を使う**（修飾キー不要で Mission Control 相当）。
現在はこれに置き換え済みです。

同じ理由で、**レイヤー上に `LC()` / `LG()` を含む「画面を奪う系」のショートカットを増やすときは注意**してください。

---

## 6. 現在の設定とその根拠

### 6-1. レイヤー構成

| No | 名前 | 入り方 | 中身 |
|---|---|---|---|
| 0 | `default_layer` | 通常 | QWERTY |
| 1 | `FUNCTION` | **Esc（42）をホールド** | F1〜F12、⌘C/⌘V |
| 2 | `NUM` | **英数（37）をホールド** | 左手に記号、右手に数字 |
| 3 | `MOUSE` | **`'`（21）または Space（38）をホールド** | クリック、矢印、Mission Control |
| 4 | `SCROLL` | **かな（39）、または MOUSE 中に H（17）** | ボールがホイールになる、タブ操作 |
| 5 | `layer_6` | **Esc + B（26）を両方ホールド** | Bluetooth、ブートローダー |

### 6-2. BASE レイヤーに mod-tap を置かない（設計の芯）

当初は `Z` に Shift、`Enter` に Shift を重ねていましたが、**両方とも外しました。**

- **`Z` の mod-tap は日本語入力の `zj` `zl`（←↓↑→）と衝突する**
- **`Enter` の mod-tap は「Shift のつもりで送信してしまう」事故が怖い**

現在 BASE にあるのはレイヤーキー（`&lt`）だけです。誤爆しても文字が変わるだけで済みます。

**→ BASE に mod-tap を戻す提案は、この2つの衝突を解決してからにしてください。**

### 6-3. hold-tap の判定パラメータ

```c
&mt {
    flavor = "balanced";
    tapping-term-ms = <200>;
    quick-tap-ms = <175>;
    require-prior-idle-ms = <150>;
};

&lt {
    flavor = "balanced";
    tapping-term-ms = <200>;
    quick-tap-ms = <175>;
    require-prior-idle-ms = <50>;   // ← &mt より短い
};
```

| パラメータ | 役割 | 調整方向 |
|---|---|---|
| `require-prior-idle-ms` | 直前の打鍵からこの時間内なら、判定を待たず必ずタップにする | **キーが抜ける → 上げる** / **レイヤーに入りにくい → 下げる** |
| `flavor = "balanced"` | ZMK 既定の `hold-preferred` だと「他キーを押した瞬間にホールド確定」になり、英数・かなの連打で誤爆する | 変えないこと |
| `quick-tap-ms` | 連打時に必ずタップ扱いにする窓 | — |

**`require-prior-idle-ms` がこの構成の肝です。** これが無いと `Space` のような高頻度キーで
毎回 200ms の判定待ちが入り、タイピングが追いつかなくなります。**これを入れて入力の重さが解消しました。**

`&lt` が 50 と短いのは、レイヤーの即応性を優先しているためです。
**ユーザーの優先順位は「キーが抜けないこと」と「レイヤーの即応性」の両立です。**

カスタム behavior `lt_to_layer_0`（英数・かな用）は `require-prior-idle-ms = <80>`。

### 6-4. コンボ（3個）

| キー | 位置 | 出力 |
|---|---|---|
| C + V | `24 25` | `-` |
| M + , | `30 31` | `?` |
| , + . | `31 32` | `!` |

全てに以下が付いています:

```c
layers = <0>;
require-prior-idle-ms = <100>;
timeout-ms = <40>;
```

- **`layers = <0>` は絶対に消さないこと。** `30 31 32` は MOUSE レイヤーで ◀ ▼ ▶ に
  使われており、これが無いとコンボが矢印を横取りします。
- `require-prior-idle-ms` が無いと、構成キー（C V M , .）が押すたびに
  「相方が来るか」を待って保留され、高速入力でキーが抜けます。
- **コンボは減らさないでください**（ユーザーの明示的な要望）。

**コンボを追加するときは、その位置が MOUSE レイヤーで何に使われているかを必ず確認すること。**
特に `17〜21`（スクロール・クリック）と `30〜32`（矢印）は埋まっています。

### 6-5. トラックボール（`roBa_R.conf`）

| 設定 | 値 | 根拠 |
|---|---|---|
| `CPI` | **1600** | 低速域の追従性改善のため 800 から引き上げ。範囲 200-3200、200刻み |
| `CPI_DIVIDOR` | 1 | |
| `POLLING_RATE_125_SW` | 有効 | ドライバ標準は 250Hz。125Hz で電池を節約 |
| `SCROLL_TICK` | 16 | 小さいほど敏感。縦横共通 |
| `INVERT_SCROLL_X` | 有効 | |
| `ORIENTATION_180` | 有効 | 実装の向き。触らない |
| `MOVEMENT_THRESHOLD` | 0 | **オートマウスレイヤー起動の閾値であり、カーソル移動のフィルタではない** |
| `RUN_DOWNSHIFT_TIME_MS` | 3264 | 省電力モードに落ちるまでの時間（最大値）。長いほど追従が良く、電池を食う |
| `REST1_SAMPLE_TIME_MS` | 20 | |
| オートマウス | **無効** | `//automouse-layer = <4>;` とコメントアウト済み。1行戻せば復活 |

#### ⚠️ CPI は macOS 側の設定とセットで調整する

CPI を上げただけだと**カーソル全体が速くなるだけ**です。必ず
`システム設定 → マウス → 軌跡の速さ` を下げて、速い動きの感覚を元に戻してください。

- **低速域だけ改善したい** → CPI を上げる ＋ 軌跡の速さを下げる
- それでも足りない → `defaults write -g com.apple.mouse.scaling -1` で
  macOS のポインタ加速を無効化（戻すのは `defaults delete -g com.apple.mouse.scaling`）

### 6-6. エンコーダ（左手・`roBa.dtsi`）

```c
steps = <12>;                 // ハードウェア仕様。触らない
triggers-per-rotation = <3>;  // 感度。既定は 10
```

1回のつもりで3ノッチ回ってしまう指の動きに合わせて `10 → 3` に下げてあります。
**このファイルは左右共通なので、変更したら左右両方に書き込みが必要です。**

現在の割り当ては `&inc_dec_kp LG(LEFT_ARROW) LG(RIGHT_ARROW)`（行頭・行末）。

本物のホイールを送るには `&msc` を呼ぶカスタム behavior が必要ですが、
**KeymapEditor に2回消されました**（5-1 参照）。ボール側でスクロールできるので現状維持しています。

### 6-7. Bluetooth 操作

**layer_6 への入り方: `Esc`（42）をホールド → そのまま `B`（26）もホールド**

Vim の `Esc` → `i/o/u/p/y` と衝突させないため、あえて3キーの操作にしてあります。

| 操作 | キー | 位置 |
|---|---|---|
| プロファイル 0〜4 を選択 | `Esc + B + Y / U / I / O / P` | 5-9 |
| 選択中のプロファイルを消去 | `Esc + B + /` | 33 |
| ブートローダー起動 | `Esc + B + 右Shift` | 28 |
| 到達確認用（1/2/3 が出る） | `Esc + B + X / C / V` | 23-25 |

**プロファイルは 0〜4 の5個**です（`CONFIG_BT_MAX_PAIRED=6` − セントラル用1個）。

#### ペアリングを消すときは、ホストの側でも消すこと

ZMK 公式が明記しています。**キーボード側で `BT_CLR` しても、ホスト側に古い鍵が残っていると
再ペアリング時に "Security failed" で失敗します。**

正しい順序:
1. ホスト（Mac / iPad）の Bluetooth 設定から roBa を削除
2. キーボードでそのプロファイルを選択（`Esc + B + <数字キー>`）
3. `Esc + B + /` で `BT_CLR`

#### 到達不能なキー

`layer_6` の 42番（Esc の位置）に `&bt BT_CLR_ALL` がありますが、
**Esc をホールドして入るレイヤーなので、このキーは物理的に押せません。** 削除推奨。

---

## 7. 未解決の問題

### 7-1. `d` キーが抜ける／2回入る（優先度：高）

**症状**: `で` を打とうとすると `d` が入らない。逆に `しないっで` のように2回入ることもある。
同じキーで両方の症状が出る。

**分かっていること**:
- デバウンス設定は**一切していない**（ZMK 既定の `debounce-press-ms = 5` / `debounce-release-ms = 5`）
- チャタリングで2回入力されるには **5ms 以上の接点断絶**が必要
- 通常のスイッチのバウンスは 1〜2ms 程度なので、**既定値で防げないのは異常**

**→ ソフト設定ではなく、物理的な接触不良（スイッチ or ソケット）の可能性が高い。**

**未実施のテスト（これを最初にやるべき）**:

> **D のスイッチを抜いて、隣の S か F のスイッチと入れ替える。**
> - 症状が S/F に移動した → **スイッチの不良**（交換で解決）
> - 症状が D に留まった → **ソケットか基板の不良**

ソフトで対処する場合は `roBa_R.conf` に以下を追加（Kconfig が DT より優先されます）:

```
CONFIG_ZMK_KSCAN_DEBOUNCE_PRESS_MS=8
CONFIG_ZMK_KSCAN_DEBOUNCE_RELEASE_MS=8
```

ただし**これは対症療法で、入力遅延が増えます。** 物理の切り分けを先にしてください。

### 7-2. マウスボタンが押しっぱなしになる（優先度：中）

**症状**: カーソルは動くのに、左クリック・右クリックが全く反応しなくなる。
キーボードの電源を切っても直らない。しばらくすると勝手に復帰する。

**分かっていること**: 「ボタンを離した」レポートが macOS に届いておらず、
macOS 側がボタンを押しっぱなしだと認識している。発生源（ZMK 側か BLE 側か macOS 側か）は**未特定**。

**復帰手段（実装済み）**: `release_mouse` マクロを MOUSE レイヤーの `;`（16番）に割り当て済み。

> **`'` をホールドしたまま `;` を押す**

```c
release_mouse: release_mouse {
    compatible = "zmk,behavior-macro";
    bindings = <&macro_release &mkp MB1 &mkp MB2 &mkp MB3 &mkp MB4 &mkp MB5>;
};
```

`&macro_release` は**「離す」イベントだけ**を送るため、このキーを押してもクリックは発生しません。

**⚠️ ビルドは通っていますが、実際に症状が出たときに直るかは未検証です。**

**切り分けの案**: USB 接続で数日使って再発するかを見る。再発しなければ BLE 由来と確定できる。

### 7-3. BLE の応答性（優先度：低）

現在は ZMK 既定値のままです:

| 設定 | 既定値 | 意味 |
|---|---|---|
| `CONFIG_BT_PERIPHERAL_PREF_LATENCY` | 30 | 省電力寄り。応答が遅れる |
| `CONFIG_BT_PERIPHERAL_PREF_MIN_INT` | 6 (7.5ms) | |
| `CONFIG_BT_PERIPHERAL_PREF_MAX_INT` | 12 (15ms) | |

`CONFIG_BT_PERIPHERAL_PREF_LATENCY=0` にすると応答性が上がりますが、**電池の消費が増えます。**
ZMK Studio が同じ理由で `..._BLE_PREF_LATENCY` を既定 10 に下げている（"a lower latency can be
requested in order to make the interactions faster"）ことが、既定 30 が省電力寄りである裏付けです。

**未適用。** もっさり感が残るなら試す価値があります。

### 7-4. 過去に解決済み（再発したら参照）

| 症状 | 原因 | 対処 |
|---|---|---|
| BLE がもっさりする | **iPad をプロファイル1にペアリングしていた。** iPad が定期的に再接続を試み、2.4GHz 帯で至近距離から干渉していた | iPad 側のペアリングを削除 |
| `j` `o` `d` が抜ける、クリックが右クリックになる | `&kp LC(UP_ARROW)` で Ctrl が取り残される | `C_AC_DESKTOP_SHOW_ALL_WINDOWS` に置換（5-5） |
| たまにクリックが効かない | コンボの `layers = <0>` が KeymapEditor に消されていた | GitHub で直接編集する（5-1） |
| 入力が重い、キーが抜ける | `require-prior-idle-ms` が無い | 追加（6-3） |

**iPadOS の注意**: コントロールセンターの Bluetooth トグルでは無線は切れません
（翌朝5時に自動復帰します）。**設定アプリから完全にオフ**にする必要があります。

**macOS の注意**: `sudo pkill bluetoothd` が、旧 macOS の「Bluetooth モジュールをリセット」の代替です。

---

## 8. コード内の既知の不整合（害はないが紛らわしい）

1. **`roBa.keymap` のコンボのコメント**が「既定 50 を 30 に短縮してある」と書いているが、
   **実際の値は `timeout-ms = <40>`**。
2. **`&mt` / `&lt` の上のコメント**が「150ms」を前提に書かれているが、
   **`&lt` の実際の値は `require-prior-idle-ms = <50>`**（`&mt` が 150）。
3. **`behaviors` ブロックに `&msc` のコメントだけが残り、定義本体が無い**（5-1 で消された跡）。
4. **`layer_6` の 42番に `&bt BT_CLR_ALL`** があるが、物理的に押せない（6-7）。
5. **`layer_6` という名前だが、指すのは `&mo 5`**（5-4）。

---

## 9. 引き継ぎ相手への最初の一言

> このリポジトリ `koba88970/zmk-config-roBa` の `docs/HANDOVER.md` を読んでください。
> 編集は GitHub 上で直接行い、KeymapEditor は使わないでください（設定が消えます）。
> キーマップを変えたら、ビルド成果物の**右手（roBa_R）だけ**書き込めば反映されます。

---

## 10. 参考リンク

- リポジトリ: https://github.com/koba88970/zmk-config-roBa
- ZMK: https://github.com/zmkfirmware/zmk （`v0.3-branch`）
- トラックボールドライバ: https://github.com/kumamuk-git/zmk-pmw3610-driver
- roBa 本体: https://github.com/kumamuk-git/roBa
