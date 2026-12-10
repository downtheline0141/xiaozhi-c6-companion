# 配布用ファームウェア

このディレクトリに、XIAO ESP32-C6（4 MB Flash）向けの書き込み用ファイル `merged-binary.bin` を配置します。

ファームウェアを更新するときは、プロジェクトのルートでビルドして生成された `build/merged-binary.bin` を、このディレクトリにコピーしてください。

配置後、`../manifest.json` のバージョンを更新し、GitHub Pagesから書き込みページを開いて利用します。

書き込みページ： https://downtheline0141.github.io/xiaozhi-c6-companion/installer/
