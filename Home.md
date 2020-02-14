# 極小ドットマトリクスLED(7x5)搭載 ArudinoUno互換機 NEODUINO Wiki
***
![200214-225911](https://user-images.githubusercontent.com/19830611/74546646-3a487980-4f8e-11ea-9b3c-351dcc4d61b0.jpg)

動作の動画はYouTube [極小ドットマトリクスLED(7x5)搭載ArudinoUno互換機　NEODUINO](https://youtu.be/A1AW_37IyJ4)で。

## 1. 外形情報
　11.5mm x 24.0mm

## 2. ArduinoIDEでの開発方法
　Windows10の場合はUSB-UARTドライバのインストール不要。  
　それ以外の場合は、[BARONDUINO](https://github.com/ymmtynk/BARONDUINO/wiki/1.-BARONDUINO(R2)%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)のドライバインストールを参考にドライバをインストールする。  
　ツール＞ボード　：　ArudinoUNO  
　ツール＞シリアルポート　：　COMxx　（xxは１でインストールしたドライバが認識して設定されたCH340のCOMポート番号）  
　に設定。  
　あとは、通常のArduinoUnoと同じように使用可能。   

## 3.　表示画像のカスタマイズ
　[Code](https://github.com/ymmtynk/NEODUINO)からサンプルをダウンロードしてREADMEを参考にしてください。

## 4.　電源
　USB電源供給と、裏面接点を用いた外部電源供給が可能。
　外部電源供給の場合、1/8V～5.5Vを供給すると内部で５Vに昇圧/降圧して回路に供給します。
　電源切替はスイッチで行います。  
![swandpow](https://user-images.githubusercontent.com/19830611/74547389-657f9880-4f8f-11ea-89fc-c0c65ac4dafe.jpg)
