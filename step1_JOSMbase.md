# ベースJOSMを準備する

これから*JOSMプラグイン*開発を始めようとする人や、開発再開する人に向けて 2021年度版の開発手順の記録を示す。

まずはじめに、JOSMプラグインが動作する「ベースJOSM」をビルドする。

![コンポーネント図](screen/dev1_001.png)<br/>[pu](screen/dev1.pu)


## 事前準備

* 開発マシンのOSは 「Linux mint 19 (Ubuntu 18.04 bionic)」
  > JOSMに限らず、OSMの世界はLinuxが標準だ、同じUNIX系の *MacOS* でも問題はないが、*Windows*での開発はおすすめしない

* プロジェクトはホームディレクトリの下に「`workspace`」が作成されているものとして説明する。「`workspace`」が作成されていない場合には作っておいてくれ。
  * `$ mkdir ~/workspace`

* `Java`のインストール (`JOSM`は`java`で書かれている)
  * インストール `OpenJDK 1.8` : JOSMは `java 1.8`以降で動作するように作らないといけないから、
  * インストール `OpenJDK 11` JOSMプラグインの部分は `java 11` でないとコンパイルできないものが混じっているので...
  > `OpenJDK 1.8`と`OpenJDK 11`の両方ともインストールしてくれ

* IDEには *Eclipse* を使うぞ
  * `eclipse IDE`
    * 「Eclipse」は各自でインストールしておいてくれ
  > わたしはJOSMのために10年以上愛用してきた *netbeans* から *eclipse* に転んだ...

* その他、下記もインストールしておいてくれ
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

- 「`~/workspace/jsom/core/build.xml`」 を antプロジェクトとしてインポートする。<br/>
  ![step1 006](screen/step1_006.png)
  - Eclipse メニュー -> [`File(F)`] -> [`新規(N)`] -> [`その他(O)...`]
  
  - 'ウィザードを選択'<br/>
    ![step1 007](screen/step1_007.png)
    - [`Java Project from Existing Ant Buildfile` / `既存 Ant ビルドファイルからの Java プロジェクト`]
    - [`次へ >`]
    
  - 'Ant ビルドファイルからの Java プロジェクト作成'<br/>
    ![step1 008](screen/step1_008.png)
    - '`Antビルドファイル(A)`': [`~/workspace/josm/core/build.xml`]
    - '`プロジェクトの定義に使用するJavac宣言を選択(S)`': [`< >ターゲット"compile"に"javac"タスクが見つかりました`]
    - [`完了`]

  - 'プロジェクト作成でエラーが発生しました'<br/>
    ![step1 009](screen/step1_009err.png)
    - エラー[`Reference runtime.path not found.`]が発生するが、後ほど対処するので無視して先に進める
    - [`OK`]

- プロジェクト[`JOSM`]が作成されます<br/>
  ![step1 010](screen/step1_010.png)

### (2) [JOSM]プロジェクトの設定変更

作成されたプロジェクト[`josm`]の設定を手作業で修正していきます

- プロジェクト[`josm`]を`右クリック` -> [`properties` / `プロパティ(R)`]
  - '`Resource`':
    - '`ロケーション`':	[`~/workspace/josm`]
  - '`ビルダー`': [`新規 antビルダー`]
    - [`構成の編集`]
      - タブ[`メイン`]<br/>
        ![step1 012main](screen/step1_012main.png)
        - '`Ant buildfile` / `ビルドファイル(L)`':　[`${workspace_loc:/josm/core/build.xml}`]
      - タブ[`JRE`]<br/>
        ![step1 012jre](screen/step1_012jre.png)
        - '`Runtime JRE` / `ランタイムJRE`':   別のJRE(P): [`java-8-openjdk-amd64`]
  - '`Java Build Path` / `Javaのビルドパス`'
    - '`Libraries` / `ライブラリー(L)`'<br/>
      ![step1_013lib](screen/step1_013lib.png)
      - '`JARの追加(J)...`': 　[`josm/core/dist/josm-custom.jar`]
      - '`ライブラリの追加(l)...`':  [`JRE System Library [java-11-openjdk-amd64]`]
      - '`ライブラリの追加(l)...`':  [`JUnit5`]
      - '???': [`Persisted container[org.apache.ivyde.eclipse.cpcontainer.IVYDE_CONTAINER/?project=JOSM&ivyXmlPath=ivy.xml&confs=*&ivySettingsPath=ivysettings.xml&loadSettingsOnDemand=false&ivyUserDir=&propertyFiles=]`] ... (此の設定の意味は理解していません。設定しなくても動きます)
  - Java コンパイラー<br/>
    ![step1_013cmp](screen/step1_013cmp.png)
    - '`プロジェクト固有の設定を可能にする`': [`ON`]
    - '`コンパイラー準拠レベル`':  [`1.8`]
    - '`デフォルトの準拠設定の使用`':　[`OFF`]
      - '`生成された .class ファイルの互換性`':  [`1.8`]
      - '`ソースの互換性`':　[`1.8`]

### (3) [JOSM]プロジェクトのビルド

* プロジェクト「`josm`」の「`build.xml`」を`右クリック` → [`実行(R)`]<br/>
  ![Antビルド](screen/dev1_002.png)

![screen 1](screen/JOSM_wiki_001.png)


## 3. Eclipseから「JOSM」を起動する

「`josm`」のビルドに成功したら、Eclipseから「`josm`」を起動してみます

- (1) プロジェクト「`JOSM`」を`右クリック` → 「`実行(R)`」 → 「`Javaアプリケーション`」<br/>![run](screen/dev1_004.png)

- (2) 「`MainApplication - org.openstreetmap.josm.gui`」を選択<br/>![MainApplication](screen/dev1_005.png)

- (3) JOSMが起動するまでケッコウ時間がかかります。（１分ぐらい）

  ![MainApplication](screen/dev1_002.png)


## Next

[次回、いよいよプラグインの開発環境](dev2_既存easypresets)にとりかかる
