ここでは、slee-Pi 3 用の SD カードの OS イメージに関する技術資料等を公開しています。  

## 概要
OS には Raspberry Pi OS (Raspbian) を採用し、slee-Pi 3 の動作に必要なツールをセットアップしています。  

* I2C を有効にしています  
slee-Pi 3 は標準で I2C アドレスの 0x6E と 0x6F を使用します。  

* I2C の周波数を固定しています  
slee-Pi 3 の誤動作を防ぐために core_freq=250 に設定しています。  

## ダウンロード
OS のイメージファイルは次のリンク先からダウンロードできます。  
https://mechatrax.com/data/slee-pi3/

## リリースノート
詳細についてはリリースノートのリンク先を参照してください。  
[リリースノート](https://github.com/mechatrax/slee-pi3/blob/main/os/Readme.md)  

## その他
* 初期ログインユーザーが設定されていません  
Raspberry Pi OS と同様の手順でユーザーの追加を行ってください。  

* 20241113 以前のリリースでは WiFi の地域設定を日本（JP）にしています  
屋外では 5GHz 帯の WiFi 使用には注意し、必要に応じて WiFi を無効化するなどの対策を行ってください。  

* ansible を使用して同等の環境を構築することもできます。  
詳細はリンク先を参照してください。  
https://github.com/mechatrax/ansible-mechatrax-playbook