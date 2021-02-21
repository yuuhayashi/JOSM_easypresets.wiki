Welcome to the JOSM_easypresets wiki!

# JOSMプラグイン開発

OSMのエディタとして古くから利用されている[JOSM](https://wiki.openstreetmap.org/wiki/JA:JOSM)にはJOSMの機能を強化する[JOSMプラグイン](https://josm.openstreetmap.de/wiki/Ja%3APlugins)というものがあります。

ここでは、[JOSMプラグイン](https://josm.openstreetmap.de/wiki/Ja%3APlugins)の開発環境の準備手順を記録します。

JOSMプラグインの開発方法は「[https://josm.openstreetmap.de/wiki/DevelopersGuide/DevelopingPlugins](https://josm.openstreetmap.de/wiki/DevelopersGuide/DevelopingPlugins)」に記載されています。<br/>以上

JOSMの「[JOSMプラグイン開発ガイド](https://josm.openstreetmap.de/wiki/DevelopersGuide/DevelopingPlugins)」では「[テンプレート](https://trac.openstreetmap.org/browser/applications/editors/josm/plugins/00_plugin_dir_template)を示すからこれで開発できるだろ」的な書き方になっています。はっきり言って**敷居が高すぎてやる気がうせる**

2017年12月に *救世主現る*

maripoさまの「[JOSMのプラグイン作ろうぜ](https://blog.maripo.org/2017/12/josm-plugin-dev/)」が発表された。
これでやっと「*ひょっとしたら日本人の俺でもできるんじゃね？*」って気分になってきた。

だがしかし、気分だけではどうにもならず、肝心のプログラミングを開始する前の開発環境の準備段階で「DevelopingPlugins」こづらされた。

* 英語で書かれてる
* のっけから `svn` でつまづく
* `ant`が懐かしすぎる
* 結局 *JOSMプラグイン*のプロジェクトはどこにつくるの？

と、*JOSMプラグイン*開発に着手するまでの手順が難しすぎる。(週末プログラマーの私は２ヶ月かかった)

ということで これから*JOSMプラグイン*開発を始めようとする人や、開発再開する人に向けて 2021年度版の開発手順の記録を示す。


## JOSMプラグイン開発への道

* 1. [ベースJOSMの準備](step1_JOSMbase)

* 2. [既存プラグインを動かしてみる](step2_既存JOSMプラグイン)
