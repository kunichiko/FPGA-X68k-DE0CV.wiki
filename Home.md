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

## コンパイル

QuartusでStart Compilationをクリック

## イメージの書き込み

