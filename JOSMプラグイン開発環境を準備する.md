# JOSMプラグイン開発環境を準備する

OSMのエディタとして古くから利用されている[JOSM](https://wiki.openstreetmap.org/wiki/JA:JOSM)にはJOSMの機能を強化する[JOSMプラグイン](https://josm.openstreetmap.de/wiki/Ja%3APlugins)というものがあります。

ここでは、[JOSMプラグイン](https://josm.openstreetmap.de/wiki/Ja%3APlugins)の開発環境の準備手順を記録します。

## 1. JOSM 環境

### (1) JOSM環境取得

JOSMのソースを取得する。

```
$ cd ~/workspace
$ svn co https://josm.openstreetmap.de/osmsvn/applications/editors/josm
```

`~/workspace/josm`が作成される

### (2) JOSM更新

すでにJOSMのコードを取得済みの場合は最新のコードにアップデートする

```
$ cd ~/workspace/josm
$ svn update
```　

### (3) JOSMのビルド

#### (3-1) Javaのバージョンを `JDK1.8` に切り替える

JOSMは`Java 1.8`以降に対応させなければならないので java1.8でコンパイルします。

`sudo update-alternatives --config java`
`sudo update-alternatives --config javac`

```
* 3            /usr/lib/jvm/java-8-openjdk-amd64/jre/bin/java        1081      手動モード
```

#### (3-2) Josm/coreをビルドする

```
$ cd ~/workspace/josm/core
$ ant
```


## 2. EasyPresets 環境

###  (0)Javaのバージョンを `OpenJDK 11` に切り替える

`sudo update-alternatives --config java`
`sudo update-alternatives --config javac`

```
* 2            /usr/lib/jvm/java-11-openjdk-amd64/bin/java        1111      手動モード
```



## 4. Eclipseでの開発

* Eclipse IDE 2020-06


### (1) [JOSM]プロジェクトの作成

- `~/workspace/jsom/core/build.xml` を antプロジェクトとしてインポートする。

  - Eclipse -> [File] -> [Project...] -> [Java Project from Existing Ant Buildfile]

- Ant buildfile: [~/workspace/josm/core/build.xml]

- project"josm" -> properties

• Resource: ロケーション:	~/workspace/josm
• ビルダー: 新規 antビルダー
∘ メイン
‣ ビルドファイル　　${workspace_loc:/JOSM/build.xml}
∘ JRE
‣ Runtime JRE:   "java-8-openjdk-amd64"
• Java Build Path:
∘ Libraries
‣ JARs and class folders on the build path:   "JRE System Library [java-11-openjdk-amd64]"
‣ JUnit5
‣ Add External JARs...
• `josm/core/dist/josm-custom.jar`
‣ Add External JARs...
• Persisted container[org.apache.ivyde.eclipse.cpcontainer.IVYDE_CONTAINER/?project=JOSM&ivyXmlPath=ivy.xml&confs=*&ivySettingsPath=ivysettings.xml&loadSettingsOnDemand=false&ivyUserDir=&propertyFiles=]
• Java コンパイラー
∘ プロジェクト固有の設定を可能にする: [ON]
∘ コンパイラー準拠レベル:  [1.8]
∘ デフォルトの準拠設定の使用　[OFF]
∘ 生成された .class ファイルの互換性　[1.8]
∘ ソースの互換性　[1.8]

### (2) [JOSM]プロジェクトのビルド

• プロジェクト「josm」の「build.xml」を右クリック
∘ →[実行(R)]
‣ [Antビルド]
