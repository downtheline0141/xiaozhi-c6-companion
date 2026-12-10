# ブラウザ書き込みページ

このページでは、XIAO ESP32-C6に完成済みファームウェアを書き込めます。購入者側でESP-IDFなどの開発環境を用意する必要はありません。

## 購入者向けの使い方

1. PC版ChromeまたはEdgeで [書き込みページ](https://downtheline0141.github.io/xiaozhi-c6-companion/installer/) を開きます。
2. XIAO ESP32-C6をデータ通信対応USBケーブルでPCに接続します。
3. Installを押し、シリアルポートを選択します。
4. 表示された確認画面に従って書き込みを開始します。
5. 完了後にボードを再起動し、OLED・音声入出力の起動を確認します。
6. 本体の案内に従ってWi-Fiとサービスの初期設定を行います。

## 配布ファイル

- `manifest.json`：書き込み対象のチップ、バージョン、バイナリ位置を定義します。
- `firmware/merged-binary.bin`：XIAO ESP32-C6向けの完成済みmerged binaryです。

manifestのバイナリパスは相対パス、書き込みoffsetは `0` です。

## ファームウェアを更新するとき

1. Forkの最新ソースからファームウェアをビルドします。
2. 実機で起動、表示、音声入出力、Wi-Fi設定を確認します。
3. 配布するmerged binaryを `firmware/merged-binary.bin` に配置します。
4. `manifest.json` の `version` を更新します。
5. GitHub Pagesへ反映された後、公開URLからインストールできることを確認します。
6. 配布したバイナリのSHA-256と、ビルド元commitを記録します。

購入者向けURLは固定です。更新時はバイナリとmanifestを差し替えます。

## GitHub Pagesの設定

1. GitHubリポジトリの **Settings → Pages** を開きます。
2. Sourceを **Deploy from a branch** にします。
3. Branchを `main`、フォルダを `/docs` に設定します。
4. 公開URLは `https://downtheline0141.github.io/xiaozhi-c6-companion/installer/` です。

## 公開前の確認

- [ ] 配布するバイナリがXIAO ESP32-C6 / 4 MB Flash向けである。
- [ ] 実機で書き込みと起動を確認した。
- [ ] `manifest.json` のバージョンとバイナリが一致している。
- [ ] WindowsのChromeとEdgeでポート選択・書き込みを確認した。
- [ ] GitHub Pagesからmanifestとバイナリを取得できる。
- [ ] SHA-256とビルド元commitを記録した。

## 注意

- PC版ChromeまたはEdgeとHTTPS接続が必要です。
- USBケーブルはデータ通信に対応している必要があります。
- 新規インストール時はフラッシュ消去を伴う場合があります。
- 4 MB Flash構成にはOTA用アプリスロットがないため、更新もUSB経由で行います。
- 書き込み中はUSBケーブルを抜かないでください。

ESP Web Tools: https://esphome.github.io/esp-web-tools/
