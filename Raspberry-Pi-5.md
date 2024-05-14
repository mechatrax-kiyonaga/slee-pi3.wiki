このページでは、Raspberry Pi 5 上での slee-Pi 3 の動作状況や確認済みの内容についてまとめています。  

## 概要
本製品については、社内で継続的に動作検証を行っており、これまでの状況から長期稼働においても大きな問題が発生する可能性は低いと考えています。  
なお、Raspberry Pi 5 との組み合わせでは特定のソフトウェア環境での動作に制限があります。詳細は以下をご覧ください。  

## ハードウェア

ハードウェアに起因する問題は確認されていません。  

### 使用時の注意点
定格出力は 5V / 3A となります。  

## ソフトウェア

### 動作確認済み環境

**Raspberry Pi OS Lite**

```
Release date: May 13th 2025
System: 32-bit / 64-bit
Kernel version: 6.12
Debian version: 12 (bookworm)
```
※  32-bit 環境で rpi-6.12 カーネルを使用する場合、slee-Pi 3 は利用できません。詳細は次項をご覧ください。  

### 32-bit 環境での注意点
rpi-6.12 カーネルを使用した場合、slee-Pi 3 に搭載されている [RTC（リアルタイムクロック）](https://github.com/mechatrax/slee-pi3/wiki/%E3%83%8F%E3%83%BC%E3%83%89%E3%82%A6%E3%82%A7%E3%82%A2#4-%E3%83%AA%E3%82%A2%E3%83%AB%E3%82%BF%E3%82%A4%E3%83%A0%E3%82%AF%E3%83%AD%E3%83%83%E3%82%AF%E3%83%A2%E3%82%B8%E3%83%A5%E3%83%BC%E3%83%AB)が Raspberry Pi 5 上で認識されないことを確認しています。  
これは、rpi-6.12 カーネルに含まれる RTC モジュールとの互換性が無いために発生する問題です。  
32-bit 環境において互換性のあるカーネルモジュールを .deb パッケージとして提供することが現実的ではないため非対応としています。  

そのため、32-bit 環境をご利用中の方には大変申し訳ございませんが、以下のいずれかをご検討ください。  
- 64-bit 環境への移行  
- カーネルが自動でアップグレードされないように apt-pinning を使用する  

### 64-bit 環境での注意点
APT アップグレード時にパッケージの依存関係の不整合が発生すると、以下の不具合が起こることがあります。  
- RTC が認識されない  
- sleepi3alarm コマンドが失敗する  

このような場合は、次のコマンドをお試しください。  
```
sudo apt full-upgrade
```

## 他製品の動作確認状況

4GPi は[こちら](https://github.com/mechatrax/4gpi/wiki/Raspberry-Pi-5)  

ADPi Pro は[こちら](https://github.com/mechatrax/adpipro/wiki/Raspberry-Pi-5)  
