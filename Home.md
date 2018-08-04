Welcome to the piezo_flasher wiki!

![piezo_flasher](img/piezo_flasher.jpg)

## パーツ一覧

![Contents of the kit](img/IMG_6989.JPG)

* 白色台紙 2枚
* うちわ骨組み
* PiezoFlasher本体（プログラム済）とPiezo素子
* 固定用被覆針金 3本
* 電池 CR2032
* シリアル変換機（自分でプログラムを書き込むときに使用）
* ケーブル（自分でプログラムを書き込むときに使用）

## 組み立て方

![Finished image](img/IMG_6987.JPG)

1. 台紙に好きな絵を書く
1. 台紙をうちわ骨組みに貼る
1. PiezoFlasher本体を被覆針金で３箇所固定する（針金の被覆が平べったくて穴に入りにくいですが、すぼめて入れてください）
1. Piezo素子の裏側の両面テープの紙を剥がし、うちわに貼り付ける（あおいだときに曲がる位置に取り付けます）
1. "+"と表記がある平の面を上にして、電池を横からスライドさせ入れる

## 遊び方

* 電源のスライドスイッチをON側へ
* あおぐ
* 電源のスライドスイッチをOFF側へ

## ハック余地

### 自分の好きな曲を鳴らす

このキットはArduino互換機になっているので、Arduino IDEを用いて好きにプログラムを書き換えることができます。
回路図的には [こちら](https://www.arduino.cc/en/Tutorial/ArduinoToBreadboard) にある Minimal Circuit (Eliminating the External Clock) と同等で、ATmega328 を内蔵8 MHzクロックで駆動する構成です。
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
