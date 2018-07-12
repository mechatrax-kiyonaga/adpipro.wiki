ADPi Pro の詳細について wiki 形式でまとめています。

## [[ハードウェア]]
1. [外形図](wiki/ハードウェア#1-%E5%A4%96%E5%BD%A2%E5%9B%B3)  
2. [仕様](wiki/ハードウェア#2-%E4%BB%95%E6%A7%98)  
3. [インターフェース](wiki/ハードウェア#3-%E3%82%A4%E3%83%B3%E3%82%BF%E3%83%BC%E3%83%95%E3%82%A7%E3%83%BC%E3%82%B9)
4. [ADC](wiki/ハードウェア#4-adc)
5. [EEPROM](wiki/ハードウェア#5-eeeprom)
6. [GPIO エキスパンダ](wiki/ハードウェア#6-gpio-エキスパンダ)

## [[ソフトウェア]]
* [パッケージ](wiki/ソフトウェア#パッケージ)
  + [1. SPI を利用する場合](wiki/ソフトウェア#1-spi-を利用する場合)
    - [1.1 python3-adpi](wiki/ソフトウェア#11-python3-adpi)
    - [1.2 adpi-utils-backend-spidev](wiki/ソフトウェア#12-adpi-utils-backend-spidev)
  + [2. IIO を利用する場合](wiki/ソフトウェア#2-iio-を利用する場合)
    - [2.1 adpi-firmware](wiki/ソフトウェア#21-adpi-firmware)
    - [2.2 adpi-utils-backend-iio](wiki/ソフトウェア#22-adpi-utils-backend-iio)
  + [3. 共通パッケージ](wiki/ソフトウェア#3-共通パッケージ)
    - [3.1 adpi-utils](wiki/ソフトウェア#31-adpi-utils)
    - [3.2 adpi-utils-backend](wiki/ソフトウェア#31-adpi-utils-backend)

* [[セットアップ]]
  + [3GPi 付属の Raspbian Stretch を使用する場合](wiki/セットアップ#3gpi-%E4%BB%98%E5%B1%9E%E3%81%AE-raspbian-stretch-%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B%E5%A0%B4%E5%90%88)  
  + [上記以外のイメージを使用する場合](wiki/セットアップ#%E4%B8%8A%E8%A8%98%E4%BB%A5%E5%A4%96%E3%81%AE%E3%82%A4%E3%83%A1%E3%83%BC%E3%82%B8%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B%E5%A0%B4%E5%90%88)  
  + [リポジトリの追加](wiki/セットアップ#%E3%83%AA%E3%83%9D%E3%82%B8%E3%83%88%E3%83%AA%E3%81%AE%E8%BF%BD%E5%8A%A0)  
  + [パッケージのインストール](wiki/セットアップ#%E3%83%91%E3%83%83%E3%82%B1%E3%83%BC%E3%82%B8%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
    - [IIO サブシステムを利用する場合](wiki/セットアップ#iio-サブシステムを利用する場合)
    - [SPIDEV を利用する場合](wiki/セットアップ#spidev-を利用する場合)

* [[IIO サブシステム]]
  + [電圧値の測定例](wiki/IIO-サブシステム#電圧値の測定例)
  + [スケールの設定例](wiki/IIO-サブシステム#スケールの設定例)
  + [更新レートの設定例](wiki/IIO-サブシステム#更新レートの設定例)
  + [バッファリング動作設定例](wiki/IIO-サブシステム#バッファリング動作設定例)