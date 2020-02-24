Welcome to the FPGA-X68k wiki!

# コンパイル手順

## QAR(Quartus Archive)ファイルのダウンロード

プーさんのWebサイトからF68kの QARファイルをダウンロードしてくる。

## Quartus Primeで QARファイルを開く

Quartus Prime (今日時点で 18.1を使用) で QARファイルを開くと、どのフォルダに展開するか聞かれるので、適当なカークディレクトリを指定する。すると、Quartusが QARを解凍して展開してくれる。

## Quartus Primeで QPF(Quartus Project File)ファイルを開く

展開されたアーカイブの中にある QPFファイルを開くとプロジェクトが開く。

プーさんが使用されている Quartus Primeのバージョンが 18.1よりもふるいためか、IPコアのアップグレードをするように要求される。
最低限赤くなっているものだけアップグレードする（あまりやりすぎるとうまく動かなくなる）。

## CGROM.hexの用意
このアーカイブには、著作権に考慮してか、CGROM (Character Graphics ROM、漢字や平仮名などのフォントが格納されたROM) のデータが含まれていません。Windows用のソフトウェアエミュレータなどもCGROMはバンドルされておらず、ご自身で実機から吸い出すか、別の著作権的に問題のないフォントから生成するなどの手順が必要です。

例えば、[XM6](http://yohkai.no-ip.info/x680x0/XM6.htm) などであれば、`XM6Util.exe`を使うとWindowsのフォントを使って CGROMもどきを生成することが可能ですので、そちらのデータをF68kに流用できます。

FPGAから利用するためにはFPGAのコンフィギュレーションROMの中にCGROMのデータを書き込む必要があるのですが、そのためには、バイナリをインテルHEX形式に変換する必要があります。

### CGROM.BINを CGROM.HEXに変換する方法(例)

Windows環境での例です：

* CGROMのバイナリデータを `CGROM.BIN` として保存
* http://elm-chan.org/fsw.htmlから「汎用HEXファイル変換ツール」をダウンロード
* 上記ツールを適当なフォルダに展開
* 同じフォルダに `CGROM.BIN` を転送
* 以下のコマンドを実施

```
> bin2hex CGROM.BIN -fi > CGROM.HEX
```

## コンパイル

QuartusでStart Compilationをクリック

## イメージの書き込み

