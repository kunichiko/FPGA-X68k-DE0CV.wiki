Welcome to the FPGA-X68k wiki!

コンパイル手順

# QAR(Quartus Archive)ファイルのダウンロード

プーさんのWebサイトからF68kの QARファイルをダウンロードしてくる。

# Quartus Primeで QARファイルを開く

Quartus Prime (今日時点で 18.1を使用) で QARファイルを開くと、どのフォルダに展開するか聞かれるので、適当なカークディレクトリを指定する。すると、Quartusが QARを解凍して展開してくれる。

# Quartus Primeで QPF(Quartus Project File)ファイルを開く

展開されたアーカイブの中にある QPFファイルを開くとプロジェクトが開く。

プーさんが使用されている Quartus Primeのバージョンが 18.1よりもふるいためか、IPコアのアップグレードをするように要求される。
最低限赤くなっているものだけアップグレードする（あまりやりすぎるとうまく動かなくなる）。

# CGROM.hexの用意
このアーカイブには、著作権に考慮してか、CGROM (Character Graphics ROM、漢字や平仮名などのフォントが格納されたROM) のデータが含まれていません。Windows用のソフトウェアエミュレータなどもCGROMはバンドルされておらず、ご自身で実機から吸い出すか、別の著作権的に問題のないフォントから生成するなどの手順が必要です。

例えば、[XM6](http://yohkai.no-ip.info/x680x0/XM6.htm) などであれば、`XM6Util.exe`を使うとWindowsのフォントを使って CGROMもどきを生成することが可能ですので、そちらのデータをF68kに流用できます。

FPGAから利用するためにはFPGAのコンフィギュレーションROMの中にCGROMのデータを書き込む必要があるのですが、そのためには、バイナリをインテルHEX形式に変換する必要があります。

## CGROM.BINを CGROM.HEXに変換する方法(例)

Windows環境での例です：

* CGROMのバイナリデータを `CGROM.BIN` として保存
* http://elm-chan.org/fsw.htmlから「汎用HEXファイル変換ツール」をダウンロード
* 上記ツールを適当なフォルダに展開
* 同じフォルダに `CGROM.BIN` を転送
* 以下のコマンドを実施

```
> bin2hex CGROM.BIN -fi > CGROM.hex
```

出来上がった `CGROM.hex` をQuartusのプロジェクトディレクトリ内にある `BIOS` フォルダの下に移動してください。(`IPLROM.hex`があるフォルダです)

# コンパイル

QuartusでStart Compilationをクリック

# POF(Programmer Object File)ファイルの生成

DE0-CVは Intel(Altera)の Cyclone VというFPGAを搭載しています。FPGAの回路構成はFPGAに外付けされているフラッシュメモリに書き込まれていて、電源起動時にそれが読み出される仕組みになっています。このフラッシュメモリに書き込むためのイメージファイルが POFファイルです。

今回、F68kを構成するためには、POFファイルに以下の３つが含まれている必要があります。

* FPGAの回路構成（コンパイル結果のSOF）
* IPLROMイメージ
* CGROMイメージ

この３つを合体させて１つのPOFファイルを作る必要があります。

## 手順1 .cof (Conversion Setup File) を確認 

この３つをどのように合成するかを設定するかを決める設定ファイルが　`.cof` ファイルです。プーさんの readmeによると、`X68k_DE0CV.cof` を使うように指示がありますが、中身を見ると、F68kには関係のない(と思われる) PC8801や PC9801関連のイメージについての設定も含まれています。

私の方では、最低限必要と思われる３つのファイルだけに絞った、以下のような `.cof` ファイルを用意しました。

```
<?xml version="1.0" encoding="US-ASCII" standalone="yes"?>
<cof>
	<eprom_name>EPCS64</eprom_name>
	<output_filename>X68k_DE0CVDEMU2.pof</output_filename>
	<n_pages>1</n_pages>
	<width>1</width>
	<mode>7</mode>
	<hex_block>
		<hex_filename>BIOS/IPLROM.hex</hex_filename>
		<hex_addressing>relative</hex_addressing>
		<hex_offset>8257536</hex_offset>
		<hex_little_endian>0</hex_little_endian>
	</hex_block>
	<hex_block>
		<hex_filename>BIOS/CGROM.hex</hex_filename>
		<hex_addressing>relative</hex_addressing>
		<hex_offset>7340032</hex_offset>
		<hex_little_endian>0</hex_little_endian>
	</hex_block>
	<sof_data>
		<start_address>00000000</start_address>
		<user_name>Page_0</user_name>
		<page_flags>1</page_flags>
		<bit0>
			<sof_filename>release-F68K_DE0CV_DEMU.sof</sof_filename> 
		</bit0>
	</sof_data>
	<version>10</version>
	<create_cvp_file>0</create_cvp_file>
	<create_hps_iocsr>0</create_hps_iocsr>
	<auto_create_rpd>0</auto_create_rpd>
	<rpd_little_endian>1</rpd_little_endian>
	<options>
		<map_file>1</map_file>
	</options>
	<advanced_options>
		<ignore_epcs_id_check>2</ignore_epcs_id_check>
		<ignore_condone_check>2</ignore_condone_check>
		<plc_adjustment>0</plc_adjustment>
		<post_chain_bitstream_pad_bytes>-1</post_chain_bitstream_pad_bytes>
		<post_device_bitstream_pad_bytes>-1</post_device_bitstream_pad_bytes>
		<bitslice_pre_padding>1</bitslice_pre_padding>
	</advanced_options>
</cof>
```

## 手順2 変換の実行

Quartus Primeの「File」-「Convert Programming File」を開きます。

開いたダイアログで「Open Conversion Setup Data...」をクリックし、手順1で用意した `.cof` ファイルを開きます。

![ダイアログの詳細](wiki/images/Convert_Programming_File_Dialog.png)

# イメージの書き込み

