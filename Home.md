Welcome to the piezo_flasher wiki!

## パーツ一覧



## 組み立て方

## 遊び方

* 電源をON
* あおぐ
* 電源をOFF

## ハック余地

### 自分の好きな曲を鳴らす

このキットは回路図的には [こちら](https://www.arduino.cc/en/Tutorial/ArduinoToBreadboard) にある Minimal Circuit (Eliminating the External Clock) と同等で、ATmega328 を内蔵8 MHzクロックで駆動する構成です。
https://www.arduino.cc/en/Tutorial/ArduinoToBreadboard

#### Install board configuration

Arduino IDEからスケッチを書き込むためには、
[こちら](https://www.arduino.cc/en/uploads/Tutorial/breadboard-1-6-x.zip) のboard configurationを設定してください。

> Download this hardware configuration archive: breadboard-1-6-x.zip, Breadboard1-5-x.zip or Breadboard1-0-x.zip depending on which IDE you use.
> Create a "hardware" sub-folder in your Arduino sketchbook folder (whose location you can find in the Arduino preferences dialog). If you've previously installed support for additional hardware configuration, you may already have a "hardware" folder in your sketchbook.
> Move the breadboard folder from the zip archive to the "hardware" folder of your Arduino sketchbook.
> Restart the Arduino software.
> You should see "ATmega328 on a breadboard (8 MHz internal clock)" in the Tools > Board menu.

#### シリアル変換器のドライバをインストール

同胞のシリアル変換器はCH340を使用しています。
こちらからお使いのパソコンに合わせたドライバをインストールしてくだい。
https://sparks.gogo.co.nz/ch340.html

#### パソコンとの接続

このキットのシリアルピンはArduino Pro Miniなどで採用されている標準的な並びになっています。
https://learn.sparkfun.com/tutorials/sparkfun-usb-to-serial-uart-boards-hookup-guide

* GND
* GND
* VCC
* RX (TXDと接続)
* TX (RXDと接続)
* DTR#

### LEDを増やす

### 参考

#### 回路図

https://github.com/shunyas/piezo_flasher/blob/master/pcb/piezo_flasher_v2.0_schematics.pdf

#### レイアウト

https://github.com/shunyas/piezo_flasher/blob/master/pcb/piezo_flasher_v2.0_layout.pdf

#### スケッチの例

https://github.com/shunyas/piezo_flasher/blob/master/piezo_flasher.ino
