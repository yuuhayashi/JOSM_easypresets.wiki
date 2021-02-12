Welcome to the JOSM_easypresets wiki!

# JOSMプラグイン開発

OSMのエディタとして古くから利用されている[JOSM](https://wiki.openstreetmap.org/wiki/JA:JOSM)にはJOSMの機能を強化する[JOSMプラグイン](https://josm.openstreetmap.de/wiki/Ja%3APlugins)というものがあります。

ここでは、[JOSMプラグイン](https://josm.openstreetmap.de/wiki/Ja%3APlugins)の開発環境の準備手順を記録します。

JOSMプラグインの開発方法は「[https://josm.openstreetmap.de/wiki/DevelopersGuide/DevelopingPlugins](https://josm.openstreetmap.de/wiki/DevelopersGuide/DevelopingPlugins)」に記載されています。<br/>以上

だがしかし、「DevelopingPlugins」にはてこづらされた。

* 英語で書かれている
* のっけから `svn` でつまづく
* `ant`が懐かしすぎる
* 結局 *JOSMプラグイン*のプロジェクトはどこにつくるの？

と、*JOSMプラグイン*開発に着手するまでの手順が難しすぎる。(週末プログラマーの私は２ヶ月かかった)

ということで これから*JOSMプラグイン*開発を始めようとする人や、開発再開する人に向けて 2021年度版の開発手順の記録を示す。


## JOSMプラグイン開発への道

* 1. [ベースJOSMの準備](dev1_JOSMbase)

* 2. [既存「easypresets」の準備](dev2_既存easypresets)
