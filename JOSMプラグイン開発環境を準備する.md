# JOSMプラグイン開発環境を準備する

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

## 0. 前提条件

週末プログラマー程度の知識で十分。

* `Java`プログラミングができること。(`JOSM`は`java`で書かれている)
  * インストール `OpenJDK 1.8` : JOSMは `java 1.8`以降で動作するように作らないといけないから、
  * インストール `OpenJDK 11` JOSMプラグインの部分は `java 11` でないとコンパイルできないものが混じっているので...
  > `OpenJDK 1.8`と`OpenJDK 11`の両方ともインストールしてくれ

その他、下記の知識があることを前提にして記載する。

* 開発マシンのOSは 「Linux mint 19 (Ubuntu 18.04 bionic)」
  > JOSMに限らず、OSMの世界はLinuxが標準だ、同じUNIX系の *MacOS* でも問題はないが、*Windows*での開発はおすすめしない

* プロジェクトはホームディレクトリの下に「`workspace`」が作成されているものとして説明する。「`workspace`」が作成されていない場合には作っておいてくれ。
  * `$ mkdir ~/workspace`

* IDEには *Eclipse* を使うぞ
  * `eclipse IDE`
    * 「Eclipse」は各自でインストールしておいてくれ
  > わたしはJOSMのために10年以上愛用してきた *netbeans* から *eclipse* に転んだ...

* その他、下記をインストールしておいてくれ
  * 「`svn`」
    * `# apt install svn` <ー 確かこんな感じ、svnクライアントだけでOK
  * 「`git`」
    * `# apt install git`

## 1. JOSM 環境

まずは、JOSMプラグインが動作する基礎部分をつくる。

JOSMのバイナリじゃだめなんだ。ソースからビルドするよ

### (1) JOSM環境取得

JOSMのソースを取得する。JOSMのソースは`svn(Subversion)`で配信されている。

`svn`の知識は必要ありません。下記のコマンドをそのまま実行するだけ。

```
$ cd ~/workspace

$ svn co https://josm.openstreetmap.de/osmsvn/applications/editors/josm
```

* フォルダ`~/workspace/josm` が作成される。


### (2) JOSM更新

すでにJOSMのコードを取得済みの場合は最新のコードにアップデートする

```
$ cd ~/workspace/josm

$ svn update
```

### (3) JOSMのビルド

ここで取得した`JOSM`をIDEを使わずにコマンドラインから手動でビルドします。

#### (3-1) Javaのバージョンを `JDK1.8` に切り替える

JOSMは`Java 1.8`以降に対応させなければならないので java1.8でコンパイルします。

* `sudo update-alternatives --config java`
* `sudo update-alternatives --config javac`

  ```
  * 3    /usr/lib/jvm/java-8-openjdk-amd64/jre/bin/java    1081  手動モード
  ```

#### (3-2) Josm/coreをビルドする

```
$ cd ~/workspace/josm/core

$ ant
　：
BUILD SUCCESSFUL
Total time: 14 seconds
```

`BUILD SUCCESSFUL`が表示されれば成功だ

## 2. Eclipseによる JOSMビルド

ベースとなる`JOSM`をビルドしたら Eclipseでもビルドできるようにする

JOSMの公式Wikiには「Eclipse」での開発方法が記載されているので、ここでも素直に「Eclipse」を使う。なお、スクリーンショットの記述が英語版だったり日本語版だったりするが気にしないでくれ。とにかく様々な方法を試した結果に行き着いた記録なのでだ。

Eclipseを起動する前に Javaのバージョンを戻す

* `sudo update-alternatives --config java`
* `sudo update-alternatives --config javac`

  ```
  * 2        /usr/lib/jvm/java-11-openjdk-amd64/bin/java    1111  手動モード
  ```

* Eclipse IDE 2020-12
  * `Eclipse`を起動する

### (1) [JOSM]プロジェクトの作成

- `~/workspace/jsom/core/build.xml` を antプロジェクトとしてインポートする。

  - Eclipse -> [File] -> [Project...] -> [Java Project from Existing Ant Buildfile]

- Ant buildfile: [`~/workspace/josm/core/build.xml`]

- project"josm" -> `properties`

* Resource: 
  * ロケーション:	`~/workspace/josm`
* ビルダー: 新規 antビルダー
  * メイン
    * ビルドファイル　　`${workspace_loc:/JOSM/build.xml}`
  * JRE
    * Runtime JRE:   `java-8-openjdk-amd64`
* Java Build Path:
  * Libraries
    * JARs and class folders on the build path:   "JRE System Library [java-11-openjdk-amd64]"
    * JUnit5
    * Add External JARs...
* `josm/core/dist/josm-custom.jar`
  * Add External JARs...
* Persisted container[org.apache.ivyde.eclipse.cpcontainer.IVYDE_CONTAINER/?project=JOSM&ivyXmlPath=ivy.xml&confs=*&ivySettingsPath=ivysettings.xml&loadSettingsOnDemand=false&ivyUserDir=&propertyFiles=]
* Java コンパイラー
  * プロジェクト固有の設定を可能にする: [`ON`]
  * コンパイラー準拠レベル:  [`1.8`]
  * デフォルトの準拠設定の使用　[`OFF`]
  * 生成された .class ファイルの互換性　[`1.8`]
  * ソースの互換性　[`1.8`]

### (2) [JOSM]プロジェクトのビルド

* プロジェクト「josm」の「build.xml」を右クリック
  * → [実行(R)]
    * [Antビルド]
    ![screen 1](screen/JOSM_wiki_001.png)


## 3. Eclipseによる JOSMプラグイン開発環境環境

いよいよプラグインの開発環境にとりかかる
