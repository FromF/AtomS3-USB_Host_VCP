# AtomS3-USB_Host_VCP

M5AtomS3を使用してUSBホスト機能によりVCP(Virtual COM Port)を実現するサンプルコードです。USBシリアルデバイスをM5AtomS3に接続し、Serial2（MAX3232経由）とUSBデバイス間でデータを双方向に転送します。

## 概要

このプロジェクトは、M5AtomS3のUSBホスト機能を使用して、CDC-ACM（Communications Device Class - Abstract Control Model）対応のUSBシリアルデバイスと通信します。受信したデータはディスプレイに16進数で表示され、Serial2経由でも送信されます。

## 特徴

- USBホスト機能によるVCPデバイスの自動検出と接続
- USB ⇔ Serial2間の双方向データ転送
- 受信データの16進数表示
- デバイスの接続/切断の自動ハンドリング
- FreeRTOSタスクによる非同期処理

## 必要なハードウェア

- **M5AtomS3** - ESP32-S3搭載の小型開発ボード
- **MAX3232** - RS-232レベル変換IC（Serial2用）
- **USBケーブル/アダプタ** - M5AtomS3にUSBデバイスを接続するため

## ピン配置

```
Serial2:
- RX: GPIO5
- TX: GPIO6
- ボーレート: 115200 bps
- 設定: 8N1
```

## 必要なライブラリ

以下のライブラリをArduino IDEまたはPlatformIOにインストールしてください：

1. **M5AtomS3** - M5AtomS3用の公式ライブラリ
   ```
   https://github.com/m5stack/M5AtomS3
   ```

2. **esp32-usb-serial** - ESP32用USBシリアルホストライブラリ
   ```
   https://github.com/luc-github/esp32-usb-serial
   ```

## セットアップ方法

### 1. Arduino IDEの設定

1. Arduino IDEを開く
2. ボードマネージャで「M5AtomS3」を検索してインストール
3. ツール → ボード → M5Stack → M5AtomS3 を選択
4. ライブラリマネージャから必要なライブラリをインストール

#### ボード設定

Arduino IDEのツールメニューから以下の設定を行ってください：

![Arduino IDE ボード設定](ArduinoIDE.png)

推奨設定：
- **ボード**: "M5AtomS3"
- **Upload Speed**: "921600"
- **USB CDC On Boot**: "Enabled"
- **USB DFU On Boot**: "Disabled"
- **USB Firmware MSC On Boot**: "Disabled"
- **PSRAM**: "OPI PSRAM"
- **Partition Scheme**: "Default 4MB with spiffs (1.2MB APP/1.5MB SPIFFS)"
- **Flash Mode**: "QIO 80MHz"
- **Flash Size**: "8MB (64Mb)"
- **Core Debug Level**: "None"
- **Erase All Flash Before Sketch Upload**: "Disabled"

### 2. ハードウェアの接続

1. MAX3232をGPIO5（RX）とGPIO6（TX）に接続
2. USBデバイスをM5AtomS3のUSBポートに接続
3. M5AtomS3をPCに接続して電源供給

### 3. コンパイルと書き込み

1. `AtomS3UsbHostVCP.ino`を開く
2. 検証（コンパイル）を実行
3. M5AtomS3にアップロード

## コードの主要機能

### USB設定

```cpp
#define ESP_USB_SERIAL_BAUDRATE 57600        // USBシリアルのボーレート
#define ESP_USB_SERIAL_DATA_BITS (8)         // データビット
#define ESP_USB_SERIAL_PARITY (0)            // パリティ: None
#define ESP_USB_SERIAL_STOP_BITS (0)         // ストップビット: 1
#define ESP_USB_SERIAL_RX_BUFFER_SIZE 512    // 受信バッファサイズ
#define ESP_USB_SERIAL_TX_BUFFER_SIZE 128    // 送信バッファサイズ
```

### 主要な関数

#### `rx_callback()`
USBデバイスからデータを受信したときに呼ばれるコールバック関数です。
- 受信データをSerial2に転送
- ディスプレイに16進数で表示

#### `handle_event()`
USBデバイスのイベント（エラー、切断、接続状態変化など）を処理します。

#### `connectDevice()`
USBデバイスの接続を試みます。VID/PIDを自動検出し、適切なドライバを選択します。

#### `handle()`
Serial2から受信したデータをUSBデバイスに送信します。

#### `dumpHex()`
バイト配列を16進数形式でディスプレイに表示します。

### タスク構造

- **メインループ**: Serial2からUSBへのデータ転送、ボタン入力処理
- **接続タスク**: USBデバイスの接続/再接続を監視（FreeRTOSタスク）
- **USBイベント処理**: デバイスからの非同期イベントを処理

## 使い方

1. プログラムを書き込んで起動
2. Serial2（115200 bps）をシリアルモニタで監視
3. USBデバイスを接続すると自動的に検出され、VID/PIDが表示されます
4. USBデバイスから送信されたデータがディスプレイに16進数で表示されます
5. Serial2から送信したデータはUSBデバイスに転送されます
6. ボタンAを押すとディスプレイがクリアされます

### シリアルモニタの出力例

```
Opening any VCP device...
USB detected
USB Connected
USB device with VID: 0x1234 (VendorName), PID: 0x5678 (ProductName) found
```

## トラブルシューティング

### USBデバイスが認識されない

- デバイスがCDC-ACM対応か確認してください
- USB接続を確認してください
- Serial2で「Failed to open VCP device, retrying...」が表示される場合は、デバイスを再接続してください

### データが送受信できない

- ボーレート設定が正しいか確認（デフォルト: 57600 bps）
- Serial2の配線を確認（GPIO5: RX、GPIO6: TX）
- USBデバイスの仕様を確認し、必要に応じて`ESP_USB_SERIAL_BAUDRATE`を変更

## カスタマイズ

### ボーレートの変更

```cpp
#define ESP_USB_SERIAL_BAUDRATE 115200  // 例: 115200 bpsに変更
```

### バッファサイズの調整

大量のデータを扱う場合は、バッファサイズを増やしてください：

```cpp
#define ESP_USB_SERIAL_RX_BUFFER_SIZE 1024
#define ESP_USB_SERIAL_TX_BUFFER_SIZE 512
```

## ライセンス

このプロジェクトのライセンスについては、[LICENSE](LICENSE)ファイルを参照してください。

## 参考リンク

- [M5AtomS3 公式ページ](https://docs.m5stack.com/en/core/AtomS3)
- [esp32-usb-serial](https://github.com/luc-github/esp32-usb-serial)
- [M5AtomS3 GitHub](https://github.com/m5stack/M5AtomS3)

## 貢献

バグ報告や機能追加の提案は、GitHubのIssuesまでお願いします。

---

**注意**: このコードはサンプルコードです。実際の製品開発では、適切なエラーハンドリングやセキュリティ対策を追加してください。
