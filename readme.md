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

Python の依存パッケージは pipenv で管理する。ツールチェーンには [qmk_toolchains](https://github.com/qmk/qmk_toolchains) の macOS ARM64 版を使い、リポジトリ直下の `qmk_toolchains_macosARM64/` に展開する。このディレクトリは `.gitignore` で除外している。

`.env` はツールチェーンの場所を `QMK_DISTRIB_DIR` に設定し、その `bin` を `PATH` に追加する。`pipenv run` は `.env` を自動で読み込む。

`.env` はツールチェーンの場所を `${PWD}` を基準に書いている。そのため、次のコマンドはリポジトリ直下で実行する。

```sh
pipenv install
pipenv run make nasbi:vial
```

ビルドが成功すると、リポジトリ直下に `nasbi_vial.uf2` ができる。RP2040 をブートローダーモードで接続して書き込む。

### ツールチェーンを別の場所に入れている場合

`arm-none-eabi-gcc` などがすでに `PATH` から使えるなら、ツールチェーンをリポジトリ直下に置かなくてもビルドできる。`.env` はそのままでよい。

`.env` を読み込ませたくない場合は、`PIPENV_DONT_LOAD_ENV=1` を付けて `pipenv run` を実行する。

## 上流との同期

上流は `upstream` リモート（`https://github.com/vial-kb/vial-qmk`）の `vial` ブランチである。nasbi での変更は次のコマンドで確認できる。

```sh
git log upstream/vial..HEAD
```

## ライセンス

QMK と vial-qmk に従い GPL-2.0-or-later とする。詳細は [LICENSE](LICENSE) を参照する。
