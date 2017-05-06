World of Tanks の次期アップデートでは、mod パッケージという新しい手段が実装される予定です。


What it is?
Packages are a way of organizing mod files, in which all the content of a particular mod
Packed in one file.
Why is this necessary?
Now mods for WoT files are installed in / res_mods / <version of the game>. When
The files of different mods are located in the same folders, and therefore often
It is difficult to determine which file belongs to which mode. Switching to the Packaging Format
It will greatly simplify the organization of mod files: for user installation
Packager simply copy the directory / mods / <version of the game>, and to uninstall
- delete exactly the same file.
How is the package arranged?
Packager represents ZIP --Secondary uncompressed extension .wotmod.
!! Please note that archives with compression in the current version are not supported,
So when creating an archive, you need to set the option
"Compression level" to "No compression / Store".
Inside a package:
• must contain the folder res /. This places the resources of the mod, that is, all those files,
which were previously established in / res_mods / <version of the game>;
• desirably contains service meta.xml file (described. Below)
• may contain other content, which may be necessary to the author's fashion
Comfortable distribution, - home page url, readme, instructions, etc.
For example:
Page 2
How is the package installed?
Packager are installed in <game directory> / mods / <version of the game>.
This can be either manual copying or installation via the installer mod
Or modpack.
If necessary, the packages can be organized into subfolders, which allows the author
Modpack, for example, group modes by type.
Naming rules for packages
There are no strict limitations on the name of the packages, however, for convenience
Distribution and use it is better to adhere to the following recommendations:
• Use only letters, numbers, and an underscore.
• To invent for each mod a unique identifier based on the name of the mod and
Name of the author and begin naming with it.
• Use the version of the mod in the name.
For example:
Mods /
0.9.17.0.2 /
MultiHitLog_2.8.wotmod
DamagePanel /
Some_common_library_3.14.5.wotmod
DamagePanel_2.6.wotmod
DamagePanel_2.8.wotmod
DamagePanel_2.8_patch1.wotmod
Meta.xml file
Page 3
The optional meta.xml file contains optional fields that describe the mod.
Possible filling option.
<Root>
<! - Techical MOD ID ->
<Id> DamagePanel </ id>
<! - Package version ->
<Version> 0.2.8 </ version>
<! - Human readable name ->
<Name> Damage Panel </ name>
<! - Human readable description ->
<Description> New cool Damage Panel with feature1 ..... N </ description>
</ Root>
The values ​​from these fields in the future will be used in the control system
Modes.
In which order are the download files uploaded?
When a client starts, all Packager installed in the mods / directory, sorted by
Alphabet and are loaded in order from A to Z.
If necessary (for example, when preparing a modpack), you can organize a manual
Load order control. To do this, place it in the root folder with the
Packager mods / <version of the game> / optional load_order.txt file.
The format is Plain text; UTF8; CR + LF. It may indicate an alternative order
Load mods. Relative paths, one file per line:
For example:
Zzzz.wotmod
Bbbb.wotmod
Aaaa.wotmod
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


wotmod とは

それぞれの mod のコンテンツ全体を単一のファイルにまとめて整理する枠組みです。
長所

これまで mod は WoT のインストールフォルダの下の /res_mods/XXX (XXX はクライアントのバージョン) に展開した状態で設置していましたが、 複数の mod を設置した場合に、どのファイルがどの mod に属しているのかを判別するのが困難になっていました。

新しい方式では、 mod は WoT のインストールフォルダの下の /mods/XXX 以下に展開せずに置くことになります。 異なる mod のコンテンツが混在しないので、mod のアンインストールが容易に、かつ正しく行えるようになります。
パッケージの仕組み

パッケージは非圧縮の zip ファイルで、拡張子を .wotmod としたものです。 圧縮された zip ファイルはサポートされていません。
パッケージ内の構成

    必須: res フォルダ。これまで res_mods/XXX に置いていたファイルがこのフォルダに置かれます
    推奨: meta.xml
    オプション: readme や URL などその他のコンテンツ

例:

res/scripts/client/gui/mods/mod_YYY.pyc
meta.xml
readme.txt

インストール方法

パッケージは WoT のインストールフォルダの /mods/XXX 以下にインストールします。 インストールはインストーラを使う方法、手動でコピーする方法のどちらでも可能です。

また、必要に応じて mod の種類や著者毎のサブフォルダにグループ化することもできます。

例:

mods/
  └─0.9.17.0.2/
      ├─MultiHitLog_2.8.wotmod
      └─DamagePanel/
          ├─Some_common_library_3.14.5.wotmod
          ├─DamagePanel_2.6.wotmod
          ├─DamagePanel_2.8.wotmod
          └─DamagePanel_2.8_patch1.wotmod

meta.xml

オプションの meta.xml には mod に関する情報が記述されます。

<root>
    <id>DamagePanel</id>
    <version>0.2.8</version>
    <name>Damage Panel</name>
    <description>New cool Damage Panel with feature1.....N </description>
</root>

これらのフィールドは今後、システムの制御情報として使用される予定です。
パッケージの読み込み順序

クライアント起動時に mods フォルダが走査、ソートされ、全パッケージが A から Z の順に読み込まれます。

必要に応じて、読み込み順序を操作することができます。 そのためには　mods/XXX フォルダに load_order.txt を設置します。

load_order.txt は UTF8、CR+LF のプレーンテキストです。

例:

zzzz.wotmod
bbbb.wotmod
aaaa.wotmod

最初に load_order.txt で指定されたパッケージが指定された順に読み込まれ、 次に load_order.txt で指定されていないパッケージが標準の方法で読み込まれます。
パッケージの競合の解決

通常、異なる複数のファイルが res/ パッケージャ内の同じファイルに該当するという状況は許可されません。 こうした状況は競合状態とみなされます。 競合が発生すると、ユーザに競合が通知されるともに、パッケージは読み込みから完全に除外されます。

つまり、res/scripts/entities.xml　が a.wotmod と b.wotmod の両方に含まれている場合、 a.wotmod が正常に読み込まれ、競合する b.wotmod は読み込まれません。

競合の処理は次の場合に制御できます:

    load_order.txt ファイル。このファイルで指定されているパッケージは競合とみなされず、読み込まれます。パッケージの挙動を理解した上で load_order.txt を設置したと想定しているためです。
    meta.xml のノード <id> の値。<id> が同一の場合、同じ mod の異なるバージョンまたはパッチとみなし、競合は判定されません。


異なるパッケージに同じ (同名の) ファイルが存在する場合には、 load_order.txt か meta.xml で競合を解決します。 その場合、優先順位が最後のパッケージからファイルが読み込まれることになります。 