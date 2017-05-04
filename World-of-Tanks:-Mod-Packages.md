原文: https://koreanrandom.com/forum/topic/36987-/ の [packages_doc_0.2_en.pdf](https://koreanrandom.com/forum/index.php?app=core&module=attach&section=attach&attach_id=112813)

## version 0.2, 2017-04-10
+ Anton Bobrov, Wargaming.net
+ Mikhail Paulyshka, XVM team
+ Andrey Andruschyshyn, Independent
+ Koreanrandom.com community

License: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

# 1. General Information 概要
A package is a method of arranging modification files. According to the method, all content of a particular
modification is packed into a single file.

パッケージ形式とは、mod ファイルを整理する方法です。
この形式により特定の mod が1つのファイルにまとめられます。

In case of using the old file distribution scheme, modifications are installed into the following folder
`<WoT_game_folder>/res_mods/<WoT_version>/`. According to this scheme, files of different modifications are
located in the same folders, thus it is rather difficult to find files of a particular modification.

古い配布形式では、 mod はフォルダ `<WoT_game_folder>/res_mods/<WoT_version>/` にインストールされます。
この形式だと異なる mod のファイルが同じフォルダにあるので、特定の mod ファイルを見つけるのが難しくなります。

The package method will make arrangement of modification files far less complicated: to install a
modification, a player simply needs to copy a package to the folder `<WoT_game_folder>/mods/<WoT_version>/`,
or remove the same file to uninstall the modification.

パッケージ形式では、mod ファイルの配置がずっと単純になります。
mod をインストールするには、フォルダ `<WoT_game_folder> / mods / <WoT_version> /` にパッケージをコピーするだけですみます。
また、mod をアンインストールするには、同じファイルを削除します。

# 2. Package Structure パッケージの構成
A package is a **zip**-archive without compression with the `.wotmod` extension.

パッケージは拡張子が `.wotmod` の非圧縮 **zip** ファイルです。

**NOTE:** compressed archives are not supported in the current version of World of Tanks, thus set the
compression level to “without compression” when creating archives.

**注:** 圧縮されたアーカイブは、現在のバージョンの World of Tanks ではサポートされていません。
したがって、アーカイブを作成する際に圧縮レベルを「圧縮なし」に設定してください。

A package contains the following:
+ required: the `/res/` folder. A modification content is located in this folder, i.e., the very files that used
to be installed in the following folder: `<WoT_game_folder>/res_mods/<WoT_version>`
+ optional: utility file `meta.xml` (view **section 5**)
+ optional: file `LICENSE` containing a license agreement
+ optional: any other content that a modification developer might need: link to the modification web
page, documents, change list, etc.

パッケージには以下の内容が含まれます:
+ 必須: フォルダ `/res/`。mod の中身がこのフォルダに置かれます。
フォルダ `<WoT_game_folder>/res_mods/<WoT_version>` にインストールされるファイルが該当します。
+ 省略可: ファイル `meta.xml` (**5節** を参照)
+ 省略可: ファイル `LICENSE`。ライセンス条件です。
+ 省略可: mod 開発者が必要と判断したその他のファイル。webページへのリンクや説明書、変更記録など。

Example of a package structure:

パッケージの構成例:

    /package.wotmod
        /meta.xml
        /README.md
        /LICENSE
        /res
            /scripts
                /client
                    /gui
                        /mods
                            /mod_example.pyc

# 3. Installing a Package パッケージのインストール
Packages are to be installed in the following folder: `<WoT_game_folder>/mods/<WoT_version>`. They can either
be copied manually, or installed via a special installer file that contains a particular modification or a pack of
modifications.

パッケージはフォルダ `<WoT_game_folder>/mods/<WoT_version>` にインストールされます。
手動でコピーするか、もしくは mod または mod パックのインストーラによりインストールすることが可能です。

If required, packages can be split into sub-folders, which allows developers to arrange files in particular
groups:

必要に応じて、パッケージをサブフォルダに分割することができます。
これにより、開発者はグループ別にファイルを整理できます

    mods/
        0.9.17.1/
            MultiHitLog_2.8.wotmod
            DamagePanel/
                Some_common_library_3.14.5.wotmod
                DamagePanel_2.6.wotmod
                DamagePanel_2.8.wotmod
                DamagePanel_2.8_patch1.wotmod

# 4. Recommendations on Naming Packages パッケージの命名に関する推奨事項
We recommend the following scheme of naming a package (hereinafter `package_id` ):

パッケージの名称 (以下 `package_id`) は次の形式が推奨されます。

    package_id = author_id.mod_id

Where:
+ `author_id` : a developer identifier. It can be either a developer’s web site ( `com.example` ) or the
developer’s nickname ( `noname` )
+ `mod_id` : a modification identifier. It is selected at developer’s discretion.
This name is used in the `meta.xml` file (view **section 5**) and as a part of the package file name.

ここで:
+ `author_id`: 開発者の識別子。開発者のwebサイト (`com.example`) や開発者のニックネーム (`noname`) が可能です。
+ `mod_id`: modの識別子。開発者が任意に選択します。
この名称は `meta.xml` ファイル (**5節** 参照) の内部や、パッケージのファイル名の一部として使用されます。

Example of package names:

パッケージ名称の例:

    com.example.coolmod
    noname.supermod

A file name is formed in the following way:

ファイル名は以下のような形式となります:

    <author_id>.<mod_id>_<mod_version>.wotmod

Where:
+ `mod_version` : modification version, set by the modification developer in `meta.xml` (view **section 5**).

ここで:
+ `mod_version`: mod のバージョン。`meta.xml` 内で開発者によって設定される (**5節** 参照)。

Examples:

例:

    com.example.coolmod_0.1.wotmod
    noname.supermod_0.2.8.wotmod

# 5. Metadata File `meta.xml` メタデータファイル `meta.xml`
The `meta.xml` optional file contains special fields for describing a modification.

省略可のファイル `meta.xml` には mod に関する情報が特定のフィールドとして含まれます。

Example:

例:

    <root>
        <!‐‐ Techical MOD ID ‐‐>
        <id>noname.crosshair</id>

        <!‐‐ Package version ‐‐>
        <version>0.2.8</version>

        <!‐‐ Human readable name ‐‐>
        <name>Crosshair</name>

        <!‐‐ Human readable description ‐‐>
        <description>New cool Crosshair with feature1.....N</description>
    </root>

Values specified in these fields will subsequently be used in the modification management system.

これらのフィールドに指定された値は、mod 管理システムで使用されることになります。

# 6. Loading Packages パッケージの読み込み
## 6.1 Order of Loading 読み込み順序
All packages located in the `<WoT_game_folder>/mods/<WoT_version>/` folder are sorted by the `<id>` node
value specified in the `meta.xml` file and are loaded according to this order. If the `meta.xml` file is missing,
the file name will be used as the package identifier.

フォルダ `<WoT_game_folder>/mods/<WoT_version>/` にあるすべてのパッケージは、
ファイル `meta.xml` で指定されたノード `<id>` の値によってソートされ、この順序に従ってロードされます。
ファイル `meta.xml` がない場合はパッケージIDとしてファイル名が使用されます。

The `load_order.xml` file can be used for changing the order of loading. It should be located in the
abovementioned folder.

ファイル `load_order.xml` は、読み込み順序を変更するために使用できます。
前述のフォルダに配置する必要があります。

If all packages are specified in the `load_order.xml` file, they are loaded according to the order set in the file.

すべてのパッケージがファイル `load_order.xml` で指定されている場合、それらはファイル内で設定された順序に従って読み込まれます。

If some packages are not specified in the `load_order.xml` file, packages specified in `load_order.xml` are
loaded first. The rest of the packages are loaded in alphabetical order.

いくつかのパッケージがファイル `load_order.xml` で指定されていない場合、
`load_order.xml` で指定されたパッケージが最初に読み込まれます。
残りのパッケージはアルファベット順に読み込まれます。

**NOTE:** currently, it is rather difficult to use the `load_orders.xml` file (view **section 9.4**).

**注:** 現在のところ、ファイル `load_orders.xml` の利用はかなり難しいものとなります (**9.4節** 参照)。

## 6.2 Using Packages Together with the `res_mods` Folder フォルダ `res_mods` とパッケージの併用
From the point of the game client, the virtual system root is formed of:
+ `/res_mods/<WoT_version>`
+ `/mods/<WoT_version>/<package_name>.wotmod/res/`
+ `/res/packages/*.pkg/`
+ `/res/`
+ Other locations specified in the `<WoT_game_folder>/paths.xml` file

ゲームクライアント側から見た場合、仮想システムルートは次のように構成されています:
+ `/res_mods/<WoT_version>`
+ `/mods/<WoT_version>/<package_name>.wotmod/res/`
+ `/res/packages/*.pkg/`
+ `/res/`
+ ファイル `<WoT_game_folder>/paths.xml` で指定されたその他の場所

These paths are listed descending by priority. I.e., files located in the `/res_mods/<WoT_version>/` folder have
higher priority regardless of the `load_order.xml` file.

これらのパスは、優先度の高い順にリストされます。
つまり、フォルダ `/res_mods/<WoT_version>/` にあるファイルは、ファイル `load_order.xml` に関係なく、より高い優先度を持ちます。

## 6.3 Resolving Conflicts that Occur upon Loading 読み込み時に発生する競合の解決
Generally, the package method does allow a situation, when identical files are located within different
packages in the `res/` folder. Such situations are considered to be conflicts.

通常、パッケージ形式では、異なるパッケージのフォルダ `res/` に同名のファイルが存在する状況がありえます。
このような状況は競合とみなされます。

If a conflict is detected, the conflicted package is entirely excluded from processing. In such a manner, a
corresponding notification is displayed to the user.

競合が検出された場合、競合するパッケージは完全に処理から除外されます。
そのようにして、対応する通知がユーザに表示されます。

In other words, if both packages `a.wotmod` and `b.wotmod` contain the `res/scripts/entities.xml` file, the
`a.wotmod` package will be loaded successfully, while the `b.wotmod` will cause a conflict and thus will not be
loaded.

言い換えると、`a.wotmod` と `b.wotmod` の両方のパッケージにファイル `res/scripts/entities.xml` が含まれている場合、
`a.wotmod` パッケージは正常に読み込まれますが、 `b.wotmod` は競合を引き起こし、読み込まれません。

Use the following to handle conflicts:

1. The `load_order.xml` file. Packages specified in this file are not regarded as conflicts. They are loaded
without checking for identical names.
2. The `<id>` node value from `meta.xml` . Packages that have identical `<id>` values, are regarded as
different versions or parts of one modification. Conflicts between such elements are not considered.

競合の制御は次のように行います:
1. ファイル `load_order.xml`。このファイルで指定されたパッケージは競合とみなされません。同名ファイルをチェックせずに読み込まれます。
2. `meta.xml` のノード `<id>`  の値。同一の `<id>` を持つパッケージは、1つの mod の異なるバージョンまたは一部と見なされます。
これらの要素間の競合は考慮されません。

If different packages contain files with identical names, and the conflicts they cause are resolved with the
`load_order.xml` or `meta.xml` files, the file from the most recently added package has a higher priority.

異なるパッケージに同名のファイルが含まれていて、それらの競合が `load_order.xml` または `meta.xml` ファイルで解決された場合、
最近追加されたパッケージに含まれるファイルの方が優先度が高くなります。

## 6.4 Executing Python Code / Python コードの実行
After adding all packages and resolving conflicts, all .pyc files with names starting from `mod_` located the
`/scripts/client/gui/mods/` folder are executed in alphabetical order.

すべてのパッケージを追加して競合を解決した後、フォルダ `/scripts/client/gui/mods/` 内の
ファイル名の先頭が `mod_` であるすべての `.pyc` ファイルがアルファベット順に実行されます。

Within a package, this file should be located here:

パッケージ内では、このファイルは次の場所にあります:

    <author_id>.<mod_id>_<version>.wotmod/res/scripts/client/gui/mods/mod_<anything>.pyc

# 7. Recommended Paths for Modification Files / mod ファイルの推奨パス
## 7.1 Configuration Files 設定ファイル
Modification configuration files are recommended to be located here:

mod の設定ファイルは次の場所が推奨されます:

    <WoT_game_foler>/mods/configs/<author_id>.<mod_id>/

Where:
+ `author_id` и `mod_id` - identifiers described in **section 4** of this document.

ここで:
+ `author_id` と `mod_id` - 本文書の **4節** で説明した識別子

## 7.2 Log Files ログファイル
Apart from the `python.log` standard file, it is recommended to use the following path:

標準ファイルの `python.log` とは別に、以下のパスの仕様が推奨されます:

    <WoT_game_folder>/mods/logs/<author_id>.<mod_id>/

Where:
+ `author_id` и `mod_id` - identifiers described in **section** 4 of this document.

ここで:
+ `author_id` と `mod_id` - 本文書の **4節** で説明した識別子

## 7.3 Temporary Files 一時ファイル
Temporary files are recommended to be located here:

一時ファイルの置き場は以下が推奨されます:

    <temp>/world_of_tanks/<author_id>.<mod_id>/

Where:
+ `temp` - path to a folder containing temporary files for a current user in the OS;
+ `author_id` и `mod_id` - identifiers described in **section 4** of this document.

ここで:
+ `temp` - OS の現在のユーザに対応する一時ファイル用フォルダのパス
+ `author_id` と `mod_id` - 本文書の **4節** で説明した識別子

## 7.4 Other Modification Files その他の mod ファイル
Use the following path to store content that should be accessible in the game client:

ゲームクライアントでアクセス可能なコンテンツを格納するには、次のパスを使用します:

    <package_name>.wotmod/res/mods/<author_id>.<mod_id>/

Where:
+ `author_id` и `mod_id` - identifiers described in **section 4** of this document.

ここで:
+ `author_id` と `mod_id` - 本文書の **4節** で説明した識別子

# 8. Working with Files within Packages パッケージ内のファイルの操作
Use the `ResMgr` module for working with files within packages.

パッケージ内のファイルを操作するにはモジュール `ResMgr` を使います。

## 8.1 Standard Operations 標準的な操作
### 8.1.1 Reading a File from a Package パッケージからのファイルの読み込み

    #import
    import ResMgr
    
    #function
    def read_file(vfs_path, read_as_binary=True):
        vfs_file = ResMgr.openSection(vfs_path)
        if vfs_file is not None and ResMgr.isFile(vfs_path):
            if read_as_binary:
                return str(vfs_file.asBinary)
            else:
                return str(vfs_file.asString)
        return None
    
    #example
    myscript = read_file('scripts/client/gui/mods/mod_mycoolmod.pyc')

### 8.1.2 Obtaining a List of Elements in a Folder フォルダ内の要素のリストを取得

    #import
    import ResMgr
    
    #function
    def list_directory(vfs_directory):
        result = []
        folder = ResMgr.openSection(vfs_directory)
        
        if folder is not None and ResMgr.isDir(vfs_directory):
            for name in folder.keys():
                if name not in result:
                    result.append(name)
        
        return sorted(result)
    
    #example
    content = list_directory('scripts/client/gui/mods/')

### 8.1.3 Copying a File from a Package to a Folder パッケージからフォルダへのファイルのコピー

    #import
    import os
    import ResMgr
    
    #function
    def file_copy(vfs_from, realfs_to)
        realfs_directory = os.path.dirname(realfs_to)
        if not os.path.exists(realfs_directory):
            os.makedirs(realfs_directory)
        
        vfs_data = file_read(vfs_from) #view 8.1.1
        if vfs_data:
            with open(realfs_to, 'wb') as realfs_file:
                realfs_file.write(vfs_data)
    
    #example
    file_copy('scripts/client/gui/mods/mod_my.pyc','res_mods/0.9.17.1/scripts/client/gui/mods/mod_my.pyc')

# 9. Known Issues 既知の問題点
## 9.1 Case-Sensitive File Names 大文字と小文字が区別されるファイル名
### Issue Description 問題の説明
Currently, when adding files to the virtual file system:
+ files from packages are added in the lower-case
+ files from the `<WoT_game_folder>/res_mods/` folder are added as they are

現在、仮想ファイルシステムにファイルを追加する場合：
+ パッケージからのファイルは小文字で追加されます
+ フォルダ `<WoT_game_folder>/res_mods/` のファイルはそのまま追加されます

As a result, if a file is located both in a package and in the `res_mods` folder, and the file name contains at
least one upper-case letter, the file may load twice.

その結果、ファイルがパッケージと `res_mods`フォルダの両方にあり、ファイル名に少なくとも1つの大文字が含まれていると、
ファイルが2回読み込まれることがあります。

### Temporary Solution 一時的な解決策
Use only lower-case letters for names of files and folders located in the `<WoT_game_folder>/res_mods`
folder.

`<WoT_game_folder>/res_mods` フォルダのファイルとフォルダの名前には小文字のみを使用してください。

## 9.2 Working with the GNU Gettext Files GNU Gettextファイルの操作
### Issue Description 問題の説明
Currently it is impossible to assign the `.mo` files in a package instead of the `.mo` files located in the
`<WoT_game_folder>/res/text/LC_MESSAGES/` folder.

現在、 `<WoT_game_folder>/res/text/LC_MESSAGES/` フォルダにある `.mo` ファイルの代わりに
`.mo` ファイルをパッケージに割り当てることはできません。

### Temporary Solution 一時的な解決策
Use net.openwg.vfsgettext as a temporary solution:
http://openwg.net/download/vfsgettext/net.openwg.vfsgettext_1.0.0.wotmod

一時的な解決策としてnet.openwg.vfsgettextを使用します:
http://openwg.net/download/vfsgettext/net.openwg.vfsgettext_1.0.0.wotmod

## 9.3 Executing the `.py` Files / `.py` ファイルの実行
### Issue Description 問題の説明
Currently, the `.py` files located in a package cannot be executed.

現在、パッケージにある `.py` ファイルは実行できません。

### Temporary Solution 一時的な解決策
Add the compiled into byte code `.pyc` files to a package, in addition to the `.py` files.

コンパイルされたバイトコード `.pyc` ファイルを `.py` ファイルに加えてパッケージに追加します。

## 9.4 Changing the Order of Loading Packages パッケージの読み込み順序の変更
### Issue Description 問題の説明
Currently, it is impossible to change the order of loading packages using the `load_order.xml` file.

現在、ファイル `load_order.xml` を使用してパッケージの読み込み順序を変更することはできません。

### Temporary Solution 一時的な解決策
There is no temporary solution to the issue. The issue is going to be resolved soon.

この問題に対する一時的な解決策はありません。 問題はまもなく解決される予定です。

# Attachment А. Change-list 付録 A. 変更リスト
## v 0.2 (2017-04-10)
+ reworked design: new layout, separation into articles
+ reworked description of the package naming scheme
+ reworked description of the package loading order
+ added recommendations concerning the locations of logs and configuration files
+ added examples of the source code for working with files within packages
+ added description of currently known issues

## v 0.1 (2017-01-13)
+ First versio
