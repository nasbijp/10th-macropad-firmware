# nasbi 10th macropad firmware

nasbi のマクロパッド「nasbi 10th macropad」のファームウェアである。[vial-qmk](https://github.com/vial-kb/vial-qmk) の `vial` ブランチをフォークし、キーボード定義を `keyboards/nasbi/` に追加している。

## ハードウェア

ハードウェアの構成は次のとおり。

- MCU: RP2040（ブートローダーも RP2040 標準）
- キー: 6 個（ダイレクト配線、GP26 / GP27 / GP28 / GP25 / GP24 / GP23）
- ロータリーエンコーダー: 1 個（GP20 / GP19）
- トラックパッド: Cirque Pinnacle（直径 35 mm、I2C0 の GP0 / GP1 に接続）
- USB: VID `0x6E62`、PID `0x0001`、デバイスバージョン 3.0.0（v3 基板）

## 機能

### デフォルトのキーマップ

6 個のキーには、左上から順に `N` `A` `S` `B` `I` と、文字列「10th」を入力するカスタムキーを割り当てている。エンコーダーは音量の上げ下げに割り当てている。どちらも Vial から変更できる。

### トラックパッドのジェスチャー

トラックパッドは通常、マウスカーソルとして動き、スクロールやタップでのクリックにも対応する。Vial では、マトリクスの 2 行目を仮想キーとしてジェスチャーに割り当てている。

| 仮想キー | ジェスチャー |
| --- | --- |
| 1,0 | 上スワイプ |
| 1,1 | 下スワイプ |
| 1,2 | 左スワイプ |
| 1,3 | 右スワイプ |
| 1,4 | タップ |

どれかの仮想キーにキーコードを割り当てると、ジェスチャーが有効になる。有効な間は、カーソル移動とタップによるクリックの代わりに、割り当てたキーが入力される。1 回のストロークで発火するスワイプは 1 回だけである。すべて `KC_NO` か `KC_TRNS` にすると、通常のマウス操作に戻る。

### カスタムキーコード

Vial の「User」タブから、次のカスタムキーコードを使える。

| 名前 | Vial 上の表示 | キーコード | 動作 |
| --- | --- | --- | --- |
| TP回転 | `TP_ROT` | `QK_KB_0` | トラックパッドの向きを 90 度ずつ回転する |
| TP逆回転 | `TP_ROTR` | `QK_KB_1` | トラックパッドの向きを逆方向に 90 度ずつ回転する |
| 10th | `10th` | `QK_KB_2` | 文字列「10th」を入力する |

トラックパッドの向きは EEPROM に保存され、電源を入れ直しても保持される。

## ファイル構成

nasbi で追加したファイルは次のとおり。上流から変更したのは `.gitignore` だけである。

| パス | 内容 |
| --- | --- |
| `keyboards/nasbi/keyboard.json` | キーボード定義（ピン配置、USB 情報、レイアウト、エンコーダー） |
| `keyboards/nasbi/halconf.h`、`mcuconf.h` | I2C0 を有効にする設定 |
| `keyboards/nasbi/keymaps/vial/keymap.c` | デフォルトのキーマップ |
| `keyboards/nasbi/keymaps/vial/trackpad.c` | トラックパッドの回転、ジェスチャー、カスタムキーコードの処理 |
| `keyboards/nasbi/keymaps/vial/vial.json` | Vial 用のレイアウトとカスタムキーコードの定義 |
| `keyboards/nasbi/keymaps/vial/config.h`、`rules.mk` | Vial とトラックパッドの設定 |
| `Pipfile`、`Pipfile.lock`、`.env` | ビルド環境（pipenv）の定義 |

## ビルド

pipenv で Python の依存パッケージを入れ、`make` でビルドする。macOS（ARM64）と Ubuntu 24.04（x86_64）でビルドできることを確認している。

### 1. clone

```sh
git clone --recurse-submodules https://github.com/nasbijp/10th-macropad-firmware.git
cd 10th-macropad-firmware
```

### 2. ツールチェーンを入れる

ツールチェーン（`arm-none-eabi-gcc` など）は、`PATH` から使えれば入れ方を問わない。たとえば次の方法で入れられる。

- Debian 系（Debian、Ubuntu など）: ディストリビューションのパッケージを使う。Debian では stable（trixie）と oldstable（bookworm）に 3 つとも揃っている。次のコマンドで入る。

  ```sh
  sudo apt install gcc-arm-none-eabi libnewlib-arm-none-eabi binutils-arm-none-eabi
  ```

- macOS（ARM64）: [qmk_toolchains](https://github.com/qmk/qmk_toolchains) の macOS ARM64 版を、リポジトリ直下の `qmk_toolchains_macosARM64/` に展開する。自分で `PATH` に入れなくても、`.env` がこのディレクトリの `bin` を `PATH` に追加する。このディレクトリは `.gitignore` で除外している。

`.env` は、どの場合もそのままでよい。`qmk_toolchains_macosARM64/` が無いと `PATH` の先頭に存在しないディレクトリが入るが、そこにコマンドが無いので元の `PATH` から見つかる。`.env` を読み込ませたくない場合は、`PIPENV_DONT_LOAD_ENV=1` を付けて `pipenv run` を実行する。

### 3. Python の依存パッケージを入れる

次のコマンドで依存パッケージを入れる。

```sh
pipenv install
```

### 4. ビルドする

リポジトリ直下で次のコマンドを実行する。

```sh
pipenv run make nasbi:vial
```

ビルドが成功すると、リポジトリ直下に `nasbi_vial.uf2` ができる。RP2040 をブートローダーモードで接続して書き込む。

## ライセンス

QMK と vial-qmk に従い GPL-2.0-or-later とする。詳細は [LICENSE](LICENSE) を参照する。
