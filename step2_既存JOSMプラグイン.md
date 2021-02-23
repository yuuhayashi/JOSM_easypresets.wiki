# 既存JOSMプラグインを動かしてみる

[前回](step1_JOSMbase)からの続き、

[前回](step1_JOSMbase)は、「JOSM」を「Eclipse IDE」から実行させるところまでできた。

今回は、「JOSMプラグイン」を「デバッグモード」で実行する。

![UML](screen/dev2_001.png)<br/>[SRC](screen/dev2.pu)


## 既存JOSMプラグインの取得[easypresets]プロジェクトの作成

いきなりJOSMのプラグインの開発を開始するのはハードルが高いので、まづは既存のプリセットを動かしてみます。

maripoさまの「[EasyPresets](https://github.com/maripo/JOSM_easypresets)」をサンプルに使わせてもらいます。


### (1) プラグインのソースコードを取得する

![git](screen/dev2_git.png)<br/>[SRC](screen/dev2_git.pu)

githubにある「[EasyPresets](https://github.com/maripo/JOSM_easypresets)」を取得します。

何も考えずに、下記コマンドを打つべし

```
$ cd ~/workspace/josm/plugins

$ git clone https://github.com/yuuhayashi/JOSM_easypresets.git easypresets
```

- 「プロジェクト`josm`」の「フォルダ`plugins`」に「フォルダ`easypresets`」が作成されます

	```
	$ ll ~/workspace/josm/plugins/easypresets
		合計 124
		drwxr-xr-x   8 hayashi hayashi  4096  2月 21 11:50 .git/
		-rwxr-xr-x   1 hayashi hayashi   114  2月 21 11:50 .gitignore*
		-rwxr-xr-x   1 hayashi hayashi 18092  2月 21 11:50 GPL-v2.0.txt*
		-rwxr-xr-x   1 hayashi hayashi 35147  2月 21 11:50 GPL-v3.0.txt*
		-rwxr-xr-x   1 hayashi hayashi   289  2月 21 11:50 README*
		-rwxr-xr-x   1 hayashi hayashi  4391  2月 21 11:50 README-ja.md*
		-rwxr-xr-x   1 hayashi hayashi  2717  2月 21 11:50 README.md*
		-rwxr-xr-x   1 hayashi hayashi  1463  2月 21 11:50 build.xml*
		drwxr-xr-x   2 hayashi hayashi  4096  2月 21 11:50 data/
		drwxr-xr-x   3 hayashi hayashi  4096  2月 21 11:50 doc/
		drwxr-xr-x   2 hayashi hayashi  4096  2月 21 11:50 i18n/
		-rwxr-xr-x   1 hayashi hayashi   109  2月 21 11:50 i18n_deploy.sh*
		-rwxr-xr-x   1 hayashi hayashi   351  2月 21 11:50 i18n_start.sh*
		drwxr-xr-x   2 hayashi hayashi  4096  2月 21 11:50 images/
		drwxr-xr-x   3 hayashi hayashi  4096  2月 21 11:50 src/
		drwxr-xr-x   4 hayashi hayashi  4096  2月 21 11:50 test/
	```

### (2) プロジェクト[easypresets]のインポート

'github'から取得した「フォルダ`easypresets`」を'Eclipse IDE'のプロジェクトとして登録します。

- 'Eclipse' -> 「`ファイル...`」 -> [`ファイルシステムからプロジェクトを開く...`]<br/>
  ![002](screen/step2_002.png)
    - インポートソース: [`/home/(user)/workspace/josm/plugins/easypresets`]
    - [`完了`]

「プロジェクト`josm`」の中に「プロジェクト`easypresets`」が入れ子になって作成されます<br/>
![003](screen/step2_003.png)

- 'Eclipse' -> 「プロジェクト`josm/plugins/easypresets`」を`右クリック` -> [`プロパティ(R)...`]

  - '`Resource` / `リソース`'<br/>
    ![easypresetsのプロパティ](screen/step2_004.png)

    - 'パス(P)': [`/easypresets`]

    - 'ロケーション(L)': [`/home/(user)/workspace/josm/plugins/easypresets`]

  - '`ビルダー`': [`新規 antビルダー`]<br/>
    ![step2 005](screen/step2_005.png)
    - [`構成の編集`]
      - タブ[`メイン`]<br/>
        ![step2 005main](screen/step2_005main.png)
        - '名前(N)':　[`Ant ビルダー`]
        - '`Ant buildfile` / `ビルドファイル(L)`':　[`${workspace_loc:/easypresets/build.xml}`]
      - タブ[`JRE`]<br/>
        ![step2 005jre](screen/step2_005jre.png)
        - '`Runtime JRE` / `ランタイムJRE`':   別のJRE(P): [`java-11-openjdk-amd64`]

  - '`Java Build Path` / `Javaのビルドパス`'
    - '`Libraries` / `ライブラリー(L)`'<br/>
      ![step2_006lib](screen/step2_006lib.png)
      - '`JARの追加(J)...`': 　[`josm/core/dist/josm-custom.jar`]
      - '`JARの追加(J)...`': 　[`josm/dist/utilsplugin2.jar`]
      - '`ライブラリの追加(l)...`':  [`JRE System Library [java-11-openjdk-amd64]`]
      - '`ライブラリの追加(l)...`':  [`JUnit5`]

  - Java コンパイラー<br/>
    ![step2_006cmp](screen/step2_006cmp.png)
    - '`プロジェクト固有の設定を可能にする`': [`ON`]
    - '`コンパイラー準拠レベル`':  [`1.8`]
    - '`デフォルトの準拠設定の使用`':　[`OFF`]
      - '`生成された .class ファイルの互換性`':  [`1.8`]
      - '`ソースの互換性`':　[`1.8`]



### (#) EasyPreset 言語変換ファイルを更新する

![i18n](screen/dev2_i18n.png)<br/>[SRC](screen/dev2_i18n.pu)

`easypresets`には多言語対応用スクリプトが用意されています。

`i18n_start.sh`を実行すると`src/*.java`からテキスト部分を抜き出して`i18n/*.po`が作成されます。

- `src/*.java` からテキスト部分を抜き出して `i18n/*.po` を作ってくれる

  ```
  cd ~/workspace/josm/plugins/easypresets/
  ./i18n_start.sh 
  ```

`i18n/*.po`を編集してください。

- `~/workspace/josm/plugins/easypresets/i18n/*.po`を作ってくれるのでそれを編集する

`i18n_deploy.sh`を実行すると、`data/*lang`が作成されます。

- `i18n/*.po` から `data/*.lang` を作成

  ```
  cd ~/workspace/josm/plugins/easypresets/
  ./i18n_deploy.sh
  ```

「参考」
  - [i18n_start.sh](https://github.com/maripo/JOSM_easypresets/blob/pr46/i18n_start.sh)

  - [i18n_deploy.sh](https://github.com/maripo/JOSM_easypresets/blob/pr46/i18n_deploy.sh)


## JOSMプラグインをビルド

![ant](screen/dev2_ant.png)<br/>[SRC](screen/dev2_ant.pu)

プラグインをビルドして、`easypresets.jar`を生成します。

### (1) JOSMプラグイン[easypresets]のビルド（コマンド編）

＊ Javaのバージョンを `OpenJDK 11` に切り替える

`sudo update-alternatives --config java`

`sudo update-alternatives --config javac`

	```
	* 2            /usr/lib/jvm/java-11-openjdk-amd64/bin/javac           1111      手動モード
	```

	```
	cd ~/workspace/josm/plugins/easypresets
	ant clean
	ant dist
	```

  - フォルダ'`~/workspace/josm/dist/`'に、`easypresets.jar`が生成されます。


### (2) [easypresets]のビルド（Eclipse編）

- 'Eclipse' --> プロジェクト[`josm`]-[`plugins`]-[`easypresets`]を右クリック

  - → [`プロジェクトのビルド...`]を選択

- フォルダ'`~/workspace/josm/dist/`'に、`easypresets.jar`が生成プロジェクト「josm」を右クリック → [デバッグ(D)] → [Javaアプリケーション]されます。


## [easypresets.jar]を配置

![deploy](screen/dev2_deploy.png)<br/>[SRC](screen/dev2_deploy.pu)

- フォルダ'`~/.josm/plugins/`'に、`easypresets.jar`をコピーしてください。

	```
	cp ~/workspace/josm/dist/easypresets.jar ~/.josm/plugins/
	```


## プラグインの実行

ビルドに成功したらいよいよ実行してみます。

ただ実行しただけではつまらないのでブレークポイントを設定してみます。

プラグインの開始地点にブレークポイントを設定してみます。プラグインの開始地点は`org.openstreetmap.josm.plugins.Plugin`を extend 舌クラスのコンストラクタです。
「EasyPresets」の場合には、クラス`org.maripo.josm.easypresets.EasyPresetsPlugin` になります。

- コンストラクタ`EasyPresetsPlugin()`の`super(info)`にブレークポイントを設定してみてください。<br/>
  ![break point](screen/step2_010.png)

- (1) プロジェクト「josm」を右クリック → [デバッグ(D)] → [Javaアプリケーション]
  ![012](step2_012.png)
  - '一致する項目(M)': [`MainApplication - org.openstreetmap.josm.gui`]
  - [OK]

「josm」が起動します

- (2) 「JOSMメニュー」 → 「`プリセット`」 → 「`Preset preferences...`」
  - [`プラグイン`]<br/>
    ![プラグイン](step2_014.png)
    - [`OFF`] '`EasyPresets`:' ... "これはJOSMから提供された`EasyPresets`"
    - [`ON`] '`easypresets`:' ... "こちらが開発中のプラグイン"
    - [`OK`]
  - JOSMを「再起動」する
  - 「再起動」しても起動されないので、プロジェクト「josm」を右クリック → [デバッグ(D)] → [Javaアプリケーション] を再実行する。

- (3) ブレークポイントで止まります<br/>
  ![stop](screen/step2_015.png)

ここまでくればあとはなんとかなるでしょう。

では、プログラミングを楽しんでください。

---------------------------------

## Eclipse Checkstyle

Eclipse Checkstyleプラグインのインストールと使い方
	https://itsakura.com/eclipse-checkstyle


Class not found `oauth.signpost.OAuthConsumer`.

