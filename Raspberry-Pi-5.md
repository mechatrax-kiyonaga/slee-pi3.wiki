このページでは、Raspberry Pi 5 上での slee-Pi 3 の動作状況や確認済みの内容についてまとめています。  
なお、Raspberry Pi 5 への対応は完了していますが、現在は社内での長期稼働の検証中のため、予期せぬ動作をする恐れがあります。  

## ハードウェア

ハードウェアに起因する問題は確認されていません。  

### 使用時の注意点
定格出力は 5V / 3A となります。  

## ソフトウェア

### 動作確認済み環境

**Raspberry Pi OS Lite**

```
Release date: March 15th 2024
System: 32-bit / 64-bit
Kernel version: 6.6
Debian version: 12 (bookworm)
```
※ Raspberry Pi 5 に搭載される RTC（リアルタイムクロック）との兼ね合いにより設定の変更が必要です。詳細は次項をご覧ください。  

### セットアップ後に必要な操作

以下のいずれかの操作を行ってください。  

A. **Raspberry Pi 5 の RTC を無効化**  
  /boot/firmware/config.txt に次のエントリを追加  
  `dtparam=rtc=off`  
B. **slee-Pi 3 で使用する RTC を変更(※)**  
  /etc/default/sleepi3 のパラメータを次のように変更  
  `RTC_DEVICE=rtc1`  

※ B.の操作を行った場合、rtc0 は Raspberry Pi 5 の RTC が使用するため、slee-Pi 3 の hwclock コマンドは `sudo hwclock -f /dev/rtc1 -r --verbose` とし、デバイス指定が必要になります。

セットアップの詳しい手順は[こちら](https://github.com/mechatrax/slee-pi3/wiki/%E3%82%BD%E3%83%95%E3%83%88%E3%82%A6%E3%82%A7%E3%82%A2#1-%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97)をご覧ください。

## 他製品の動作確認状況

4GPi は[こちら](https://github.com/mechatrax/4gpi/wiki/Raspberry-Pi-5)  

ADPi Pro は[こちら](https://github.com/mechatrax/adpipro/wiki/Raspberry-Pi-5)  
