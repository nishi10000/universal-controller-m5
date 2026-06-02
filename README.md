# universal-controller-m5

M5AtomS3/M5Stack系デバイスを汎用コントローラーとして使うためのPlatformIOプロジェクトです。

## 概要

GPIO入力やジョイスティック入力を読み取り、シリアル出力などで外部システムから扱いやすくするための実験プロジェクトです。

現在のコードでは以下を試しています。

- M5AtomS3の初期化
- GPIO 1 / GPIO 2 のデジタル入力読み取り
- シリアルモニタへの入力状態出力
- ジョイスティックI2C読み取りの試作コード

## 主なファイル

- `universal-controller-m5/platformio.ini` - PlatformIO設定
- `universal-controller-m5/src/main.cpp` - GPIO入力読み取り版
- `universal-controller-m5/src/main_joystick.cpp` - ジョイスティック読み取り試作

## 必要環境

- PlatformIO
- M5AtomS3
- Arduino framework

利用ライブラリ:

- M5Unified
- FastLED
- M5AtomS3

## ビルド/書き込み

```bash
cd universal-controller-m5
pio run
pio run --target upload
```

## シリアル確認

```bash
pio device monitor
```

`Blue=0, Red=1` のような形式で入力状態が出力されます。
