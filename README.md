# ogm12-Lakshmi

RP2040 と USB ハブ（CH334F）をワンプレートで実装した、53キー + ロータリーエンコーダー 4個の一体型キーボード

[ogm10-Jupiter](https://github.com/OogamiZin/KeyBord.ogm10-Jupiter) をベースに、最上段の上にもう1段（エンコーダー + 10キー + エンコーダー）を追加し、キーピッチを 17 × 16.5 mm の狭ピッチにしたものです。

## Specs

| 項目 | 内容 |
|---|---|
| キー数 | 53キー + ロータリーエンコーダー 4個（左・右・左上・右上、プッシュスイッチ付き） |
| キーピッチ | 17 mm（横）× 16.5 mm（縦） |
| スイッチ | Kailh Choc V2（ホットスワップソケット） |
| MCU | RP2040（基板直付け） |
| フラッシュ | W25Q128JVSIQ（128Mbit / 16MB） |
| USB | Type-C 入力 ×1 + USB ハブ出力（Type-C）×3 |
| マトリクス | 5行 × 12列（COL2ROW、エンコーダーのプッシュもマトリクス内） |
| 基板 | 4層、約 204.0 mm × 82.7 mm |
| 取り付け穴 | φ2.2 mm × 6（M2。四隅 + 中央 2） |
| ファームウェア | QMK / Vial |

## 設定ツール

Webブラウザ（PC版Chrome か Edge）で、マクロの編集、キー割り当ての変更、今のレイヤーのキー表示ができます。ogm10-Jupiter 用の設定ツールを、5段・エンコーダー4個に対応させたものです。

**https://oogamizin.github.io/KeyBord.ogm12-Lakshmi/**

左ノブ（2段目左端）を押し込んだまま、右下のキー（→）を押すと Chrome で開きます。

使い方は [docs/README.md](docs/README.md) にあります。

## ファームウェア

ファームウェアは [`docs/firmware/ogm12_lakshmi_vial.uf2`](https://github.com/OogamiZin/KeyBord.ogm12-Lakshmi/raw/main/docs/firmware/ogm12_lakshmi_vial.uf2) をダウンロードして使います（main のファームウェアを GitHub Actions で自動ビルドした最新版）。

1. **ボトムプレートを付ける前に**書き込みます。BOOT 用のショートパッド（JP1）は基板の左端にあります。
2. JP1 をショートしたまま USB-C IN に接続し、`RPI-RP2` ドライブが出たら `.uf2` をドラッグ＆ドロップします。
3. 書き込みが終わると自動で再起動し、キーボードとして認識されます。

一度書き込んだ後は、JP1 を使わなくても、キー操作や設定ツールの「ファーム更新」で更新できます。キー配置・ピン割り当て・初期キーマップは [qmk_firmware/keyboards/ogm12_lakshmi/readme.md](qmk_firmware/keyboards/ogm12_lakshmi/readme.md) を見てください。

### ogm10-Jupiter からの変更点

- 最上段（行 4、GP10）を追加。左端・右端はエンコーダー（左上: GP14/GP15、右上: GP16/GP17）の押し込み、間に 10 キー。
- 行 0〜3 のキー位置・ピン・特殊操作（LyrStat によるレイヤー固定、その場マクロ、ブートローダー、設定ツールを開く操作など）は ogm10-Jupiter と同じです。
- USB の PID と Vial の UID は ogm10-Jupiter と別の値にしています（同じ PC に両方つないでも区別されます）。

## 基板・プレート

基板とプレートは EasyEDA Standard のプロジェクト「ogm12-Lakshmi」（PCB_ogm12-Lakshmi、TopPlate_ogm12-Lakshmi、BottomPlate_ogm12-Lakshmi）で設計しています。注文用のデータ（Gerber・BOM・CPL）は EasyEDA から出力してください。基板は 4 層（Inner1 は GND ベタ）です。

ノブは ogm10-Jupiter と同じ EC11 用のものが使えます（[ogm10-Jupiter の knob/](https://github.com/OogamiZin/KeyBord.ogm10-Jupiter/tree/main/knob)）。
