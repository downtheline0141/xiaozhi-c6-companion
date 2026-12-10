# Xiaozhi AIコンパニオンキット（XIAO ESP32-C6）

Seeed Studio XIAO ESP32-C6を使った、XiaozhiベースのDIY音声AIコンパニオンキットです。マイクで音声を入力し、Wi-Fi経由で音声AIサービスと接続して、スピーカーから応答します。128×64 OLEDにはキャラクターを表示します。

このリポジトリでは、XIAO ESP32-C6向けのハードウェア構成、配線、ファームウェア、書き込み方法を公開しています。

> 本プロジェクトは非公式の個人開発プロジェクトです。XiaozhiおよびSeeed Studioの公式製品・認定品・提携品ではありません。

## このプロジェクトについて

個人で試作・改造した内容を公開しています。気軽に参考にしたり、自分の環境に合わせて改造したり、別の作品づくりに活用してください。

利用・再配布の際は、リポジトリ内のLICENSEおよび各コンポーネントに付属するライセンス・著作権表示に従ってください。細かな構成や変更点はソースコードを確認してください。

## 主な機能

- I2Sマイクによる音声入力とスピーカーからの音声応答
- Wi-Fi経由での音声AIサービスとの接続
- 128×64 OLEDへのキャラクター表示と目のアニメーション
- 日本語UI
- XIAO ESP32-C6向けの専用ボード設定
- Wake Wordモデル `wn9s_hilexin` を使用

Wake Wordの画面表示は「ハイ・レイシン」としています。これは表示上の日本語表記であり、認識モデル自体は変更していません。実際の呼びかけ語はモデルの仕様に従います。

## 必要な部品

- Seeed Studio XIAO ESP32-C6
- MS3625 I2S MEMSマイクモジュール
- MAX98357A I2Sアンプモジュール
- 小型パッシブスピーカー
- 128×64 SSD1306 I2C OLEDディスプレイ
- ミニブレッドボード
- ジャンパーワイヤー
- USBデータ通信対応ケーブル（書き込み・電源用）

※USBケーブル・電源は別途用意してください。モジュールの外観や端子配置は購入先・製品によって異なる場合があります。

## 配線

| XIAO端子 | ESP32-C6 GPIO | 接続先 |
| --- | ---: | --- |
| D0 | GPIO0 | MS3625 BCLK、MAX98357A BCLK |
| D1 | GPIO1 | MS3625 WS、MAX98357A LRC |
| D2 | GPIO2 | MS3625 SD |
| D3 | GPIO21 | MAX98357A DIN |
| D4 | GPIO22 | OLED SDA |
| D5 | GPIO23 | OLED SCL |
| D7 | GPIO17 | アクションボタン |

- マイクとアンプはBCLKおよびWSを共有します。
- 音声入出力はI2S、サンプリング周波数24 kHzです。
- OLEDはI2Cアドレス `0x3C` を使用します。異なるアドレスのモジュールでは設定変更が必要です。
- スピーカーはMAX98357Aの `SPK+` と `SPK-` の間に接続してください。`SPK-` をGNDに接続しないでください。
- 通電前に各モジュールの電源・GND・信号線を確認してください。

## かんたん書き込み（ブラウザ）

開発環境を用意せずに書き込めるよう、ブラウザ用インストールページを用意しています。

**[ファームウェア書き込みページ](https://downtheline0141.github.io/xiaozhi-c6-companion/installer/)**

1. PC版ChromeまたはEdgeでページを開きます。
2. XIAO ESP32-C6をデータ通信対応USBケーブルでPCに接続します。
3. Installを押し、表示されたシリアルポートを選択します。
4. 画面の案内に従って書き込みます。
5. 起動後、本体の案内に従ってWi-Fiなどを初期設定します。

※完成済みファームウェアをインストーラに配置した後に利用できます。バイナリ公開前は書き込みボタンが有効になりません。スマートフォンやiOSのブラウザではなく、PC版Chrome / Edgeを使用してください。

## 自分でビルドする場合

### 開発環境

- ESP-IDF v6.0.1以降
- ESP-IDFが要求するバージョンのPython
- Git
- USB接続可能なXIAO ESP32-C6

Arduino framework / PlatformIOではなくESP-IDFを使用します。依存コンポーネントはESP-IDF Component Managerで管理されます。

### ビルド手順

1. ESP-IDF v6.0.1以降をインストールし、ターミナルでESP-IDF環境を有効にします。
2. リポジトリを取得します。

```sh
git clone --recurse-submodules https://github.com/downtheline0141/xiaozhi-c6-companion.git
cd xiaozhi-c6-companion
```

3. リポジトリのルートでビルドします。

```sh
python scripts/build.py seeed/xiao-esp32-c6 --name xiao-esp32-c6
```

既定のファームウェア言語は日本語（`ja-JP`）です。別の言語を使う場合は `--language LOCALE` で指定できます。

### USB書き込み

XIAO ESP32-C6をUSBでPCに接続し、シリアルポートを指定します。

```sh
idf.py -p PORT flash monitor
```

`PORT` は実際のポート名（例：Windowsでは `COM12`）に置き換えてください。別ボード・別パーティション構成向けのファームウェアを書き込まないでください。

この4 MBパーティション構成にはOTA用の2つ目のアプリ領域がありません。ファームウェアの更新はUSB経由で行います。

## トラブルシューティング

- **書き込み時にポートが見つからない：** USBケーブルがデータ通信に対応しているか、ドライバー、ポート番号、接続状態を確認してください。
- **OLEDに何も表示されない：** VCC/GND、SDA（GPIO22）、SCL（GPIO23）、I2Cアドレス `0x3C` を確認してください。
- **音声を認識しない：** MS3625のSD、BCLK、WSの配線と電源を確認してください。
- **音声が出ない：** MAX98357AのDIN、BCLK、LRC、電源、スピーカー接続を確認してください。スピーカーはSPK+/SPK-間に接続します。
- **Wi-Fiやサービスに接続できない：** 初回起動時の案内に従ってWi-Fiを設定し、ネットワークとサービス側の設定を確認してください。

## 関連リンク

- [ソースコード・開発履歴](https://github.com/downtheline0141/xiaozhi-c6-companion)
- [ブラウザ書き込みページ](https://downtheline0141.github.io/xiaozhi-c6-companion/installer/)
- [上流プロジェクト：78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32)
- [第三者コンポーネントの通知](THIRD_PARTY_NOTICES.md)
- [English README](README_en.md)
