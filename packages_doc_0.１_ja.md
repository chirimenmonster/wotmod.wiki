(原文: [mod packages v0.1.pdf](docs/mod_packages_v0.1.pdf))

World of Tanks の次期アップデートでは、mod パッケージという新しい手法が実装される予定です。

## これは何?
パッケージとは特定の mod のすべての中身を一つのファイルにまとめる手法です。

## なぜ必要なの?
現在 WoT の mod はファイルが `/res_mods/<version of the game>` にインストールされます。
異なる mod のファイルが同じフォルダにあると、
どのファイルがどの mod のものかを特定することが難しくなることがよくあります。
パッケージの方式を変更することで、非常に簡単に mod ファイルをまとめることができます:
ユーザがパッケージをインストールするにはフォルダ `/mods/<version of the game>` にコピーするだけでよく、
アンインストールするにはそのファイルを削除するだけです。

## パッケージはどうやって作成するの?
パッケージは非圧縮の *zip* ファイルで、拡張子を `.wotmod` としたものです。
*圧縮された zip ファイルは現在のバージョンではサポートされていないことに注意してください。
そのため、アーカイブを作成するときにオプション「圧縮レベル」を「非圧縮/Store」に設定する必要があります*

### パッケージの内部:
+ *必須:* `res` フォルダ。mod のリソースの置き場で、
これまで `res_mods/<version of the game>` に置いていたファイルがここに置かれます
+ *推奨:* `meta.xml` (下記を参照)
+ *オプション:* mod 作者が必要としたその他のコンテンツ。readme やホームページの URL、説明書など

### 例:

    res/
    meta.xml
    readme.txt


## どうやってインストールするの?

パッケージは `<game directory>/mods/<version of the game>` にインストールします。
手動でコピーするか、mod や modpack に付属のインストーラを使います。

必要があれば、パッケージは modpack の作者によって mod の種類などのサブフォルダにまとめることができます。

## パッケージの命名規則
パッケージの名前に厳格な制限はありませんが、
配布の都合上、以下の推奨事項に従っておいた方がよいです。

+ 英数字とアンガースコアのみを使用
+ 各 mod は mod の名前と作者名からなるユニークな識別子を登録
+ 名前に mod のバージョンを含める

### 例:

    Mods/
        0.9.17.0.2/
            MultiHitLog_2.8.wotmod
            DamagePanel/
                Some_common_library_3.14.5.wotmod
                DamagePanel_2.6.wotmod
                DamagePanel_2.8.wotmod
                DamagePanel_2.8_patch1.wotmod

## ファイル `meta.xml`
省略可能なファイル `meta.xml` は mod に関する情報をオプションのフィールドに含みます。

```xml
<root>
    <!-- Techical MOD ID -->
    <id>DamagePanel</id>
    <!-- Package version -->
    <version>0.2.8</version>
    <!-- Human readable name -->
    <Name>Damage Panel</name>
    <!-- Human readable description -->
    <Description>New cool Damage Panel with feature1 ..... N</description>
</root>
```

これらのフィールドの値は、将来 mod 制御システムで使用される予定です。

## パッケージの読み込み順序は?
クライアントが起動すると、フォルダ `mods/` にインストールされているすべてのパッケージが
アルファベット順に並び替えられ A から Z に順に読み込まれます。 

必要に応じて (例えば modpack を提供する場合)、手動で読み込み順を制御することができます。
そのためには、パッケージのルートフォルダ `mods/<version of the game>/` に
オプションの `load_order.txt` ファイルを置きます。

フォーマットは、プレーンテキスト; UTF8; CR+LF です。
このファイルは mod の別の読み込み順を指定することができます。
一行ごとに相対パスを記述します:

### 例:

    zzzz.wotmod
    bbbb.wotmod
    aaaa.wotmod

Packager specified in load_order.txt, loading the first and in the order of their location
In this file. Then, in a standard way, all the remaining
specified in load_order.txt.
Conflict resolution when downloading packages
In general, the Packager system does not allow a situation where in the res / folder inside
Different packs are the same files. This situation is considered a conflict.
In the event of conflict Packager, it caused entirely excluded from
Processing, and the user is notified accordingly.
Page 4
Those. if Packager a.wotmod b.wotmod and contain within themselves the file
res / scripts / entities.xml, the a.wotmod is loaded successfully, and cause b.wotmod
Conflict and will not be loaded.
To manage the processing of conflicts, you can use:
1. File load_order.txt. Packages listed in this file are not considered
Conflicting and loaded without analysis to the intersection of file names, tk.
it is assumed that the author load_order.txt knows what he is doing and why.
2. The value of the node <id> from meta.xml. Packager, in which <id> is the same, are considered to be different
Versions / parts of the same mod, and conflicts between them are also not
Are taken into account.
If there are the same files within different packets, the conflicts between them
resolved by load_order.txt or meta.xml, it has priority file from
The last downloaded package. 





最初に load_order.txt で指定されたパッケージが指定された順に読み込まれ、 次に load_order.txt で指定されていないパッケージが標準の方法で読み込まれます。
パッケージの競合の解決

通常、異なる複数のファイルが res/ パッケージャ内の同じファイルに該当するという状況は許可されません。 こうした状況は競合状態とみなされます。 競合が発生すると、ユーザに競合が通知されるともに、パッケージは読み込みから完全に除外されます。

つまり、res/scripts/entities.xml　が a.wotmod と b.wotmod の両方に含まれている場合、 a.wotmod が正常に読み込まれ、競合する b.wotmod は読み込まれません。

競合の処理は次の場合に制御できます:

    load_order.txt ファイル。このファイルで指定されているパッケージは競合とみなされず、読み込まれます。パッケージの挙動を理解した上で load_order.txt を設置したと想定しているためです。
    meta.xml のノード <id> の値。<id> が同一の場合、同じ mod の異なるバージョンまたはパッチとみなし、競合は判定されません。


異なるパッケージに同じ (同名の) ファイルが存在する場合には、 load_order.txt か meta.xml で競合を解決します。 その場合、優先順位が最後のパッケージからファイルが読み込まれることになります。 