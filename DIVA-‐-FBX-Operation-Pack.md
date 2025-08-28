## DIVA - FBX Operation Pack  
これは**DIVAモデル用のFBXデータをインポート・エクスポートするサポート**を行うアドオンです。  
使用前にBlender標準アドオン"**FBX format**"を必ず有効化してください。  

### Blend File Saverの使い方
1. **保存するBlendファイル名**を入力します。
   - Blendファイルが保存済みの場合は、ファイル名が自動反映されます。
   - "**自動ナンバリング保存**"オプションをONにすると、ファイル名に自動で番号が割り振られます。
2. **保存場所を指定**します。
   - フォルダアイコンをクリックすると保存先選択ダイアログが開きます。
   - テキストボックスに直接パスを入力することも可能です。
   - Blendファイルが保存済みの場合は、保存先パスが自動反映されます。
3. テクスチャファイルなどの外部データの格納状態を変更したい場合は、"**外部データ格納方式オプション**"を開き、変更したいオプションを切り替えて下さい。
   - 特に必要がなければ変更する必要はありません。
   - Blendファイルが未保存の状態では、**パックモード**と**パスモード**はどちらも"**変更なし/混在**"が選択されていますが、Blendファイルが保存済みの場合は保存状態に沿ったモードが自動選択されます。
4. "**Save Blend File**"ボタンを押し、Blendファイルを保存します。
   - 保存先が未指定の場合は、保存先指定ダイアログが開きます。  
   - このアドオンで新しく保存したBlendファイル（自動ナンバリング保存機能含む）は"最近開いたファイル"一覧には反映されません。
     - ファイルを開き直せば一覧に反映されます。


#### **外部データの格納方式オプション**
- **パックモード** : Blendファイルに外部データを内包するかどうかを切り替えます。
  - **"リソースをパック"** : Blendファイル内に全ての外部データを保存します。
    - パスの格納がどの方式であっても外部データが全てパックされるので、Blendファイルを別の場所に移動したり他の人に渡したりしても、リンク切れで外部データが読み込めなくなる事はなくなりますが、ファイルサイズが増加します。
    - 保存済みのBlendファイルがパック済みだった場合は、自動選択されます。
  - **"パックしない"** : Blendファイルに内包されている外部データのパックを解除します。
       - 保存済みのBlendファイルが未パック状態だった場合、自動選択されます。
    - Blenderのリソースの自動パック機能がONになっている場合、"**パックしない**"オプションを選択しても外部データは全てパックされて保存されます。
      - "**自動パック無効**"オプションをONにするとリソースの自動パック機能を解除して保存できます。
  - "**変更なし/混在**" : 外部データをパックすることもパック解除することもしません。
    - 保存済みのBlendファイル内にパック済みと未パックが混在している場合、自動選択されます。  

- **パスモード** : 外部データのファイルパス記録方法を切り替えます。
  - "**相対パスで格納**" : 外部データのファイルパスを相対位置で記録します。
    - Blendファイルと外部データの位置関係を維持していれば、ファイルを移動してもリンク切れになりません。
    - 保存済みのBlendファイルの外部データが相対パスで格納されている場合、自動選択されます。
  - "**絶対パスで格納**" : 外部データのファイルパスを絶対位置で記録します。
    - Blendファイルを移動してもリンク切れにはなりませんが、読み込んだテクスチャなど外部データを別の場所に移動するとリンク切れになり読み込めなくなります。
    - 保存済みのBlendファイルの外部データが絶対パスで格納されている場合、自動選択されます。
  - "**変更なし/混在**" : 外部データのファイルパスの格納方式を変更しません。
    - 保存済みのBlendファイル内の外部データのパスが絶対・相対パスどちらも混在して記録されている場合、自動選択されます。 


### FBX Data Importerの使い方
1. 必要に応じてオプションを選択します。
2. "**Import FBX Data**"ボタンを押すとファイル選択ダイアログが開くので、インポートしたいFBXデータを選択して下さい。
   - インポートされたデータのうちアーマーチュア名は、選択したFBXファイル名に準じます。  

#### 設定オプション
- "**カスタム法線をインポート**"
  - 通常はON推奨です。
  - インポートしたモデルの表示がおかしくなってしまったら、オプションをOFFにして再インポートしてみて下さい。
    - 再インポート後の面の向きが乱れている場合、該当面を選択して"法線の再計算"（Shift+N）を実行するなどして、適宜面の向きを直して下さい。 
- "**コレクションを作成**"
  - 新規コレクションを作成し、その中にFBXファイルのデータをインポートします。
    - コレクションはシーンコレクション直下またはアクティブコレクションの中に作成されます。
    - コレクション名はインポートするFBXファイル名に準じます。 
    - コレクションを活用すると、コレクションの中のデータをまとめて表示・非表示できたりするので便利です。
  - OFFにするとFBXファイルのデータが直接インポートされます。


### FBX Data Exporterの使い方
1. **保存するFBXファイル名を入力**します。
   - "**自動ナンバリング保存**"オプションをONにすると、ファイル名に自動で番号が割り振られます。
2. Blendファイルと同じ場所にFBXデータを出力したい場合は、"**Blendファイルと同じ場所に保存**"オプションをONにしてください。
   - オプションを使わない場合は、実行ボタンを押した時に保存先指定ダイアログが開きます。
     - Blendファイルが保存されていない場合もダイアログが開きます。
3. Blenderで作成したデータの一部だけを出力したい場合は、"**出力オプション**"を設定してください。
4. "**Export FBX Data**"ボタンを押すと設定に従ってFBXデータが出力されます。
   - ボーンを出力データに含めるのを忘れないでください。  
  
  
#### **出力オプション**
- **カーソルアイコン** : 選択したデータのみ出力
- **目のアイコン** : 表示中のデータのみ出力
- **コレクションアイコン** : アクティブコレクションに入っているデータのみ出力  

複数の出力オプションを組み合わせて使用可能です。
 - 例：**目のアイコン**＋**コレクションアイコン** → 表示中のデータのうちアクティブコレクション内のデータのみ出力
  

---  
  
  
  

## DIVA - FBX Operation Pack(English)  
Supports importing and exporting DIVA models in FBX format.  
Requires the built-in Blender addon "FBX format" to be enabled.  

### How to Use : Blend File Saver
1. Enter the name of the Blend file to save.
   - If the Blend file has already been saved, the filename is auto-filled.
   - Enabling **“Auto Numbering”** will automatically append a number to the filename.
2. Specify the save location.
   - Click the folder icon to open the directory selection dialog.
   - You can also enter the path directly in the text box.
   - If the Blend file has already been saved, the path is auto-filled.
3. If needed, adjust how external data is stored.
   - Expand the **“External data storage method selection”** section and select the desired settings.
   - If no changes are required, you may leave the default values.
   - If the Blend file is unsaved, both Pack Mode and Path Mode default to **“Auto / Mixed”**.
   - If the Blend file is saved, the modes are auto-selected based on the file’s current state.
4. Click the **“Save Blend File”** button to save.
   - If no save location is set, a dialog will prompt you to choose one.
   - Blend files saved using this addon (including auto-numbered saves) will not appear in the “Recent Files” list.
     - Reopening the file will add it to the list.


#### **External data storage method Options**
- **Pack Mode** : Controls whether external data is embedded in the Blend file.
  - "**Pack Resources**" : Embeds all external data into the Blend file.
    - Prevents broken links when moving or sharing the file, but increases file size.
    - Auto-selected if the current file is already packed.

  - "**Unpack Resources**" : Unpacks external data from the Blend file.
    - Auto-selected if the current file is unpacked.
    - If Blender’s auto-pack feature is enabled, this option may be overridden.
      - Enable **“Disable Auto Pack”** to prevent automatic packing during save.
  - "**Auto / Mixed**" : Leaves the current packing state unchanged.
    - Auto-selected if the file contains both packed and unpacked data.
- **Path Mode** : Controls how file paths to external data are stored.
  - "**Make Paths Relative**" : Records paths relative to the Blend file.
     - As long as folder structure is preserved, links remain intact.
     - Auto-selected if the current file uses relative paths.
  - "**Make Paths Absolute**" : Records full file paths.  
     - Moving the Blend file won’t break links, but moving external files will.
     - Auto-selected if the current file uses absolute paths.
  - "**Auto / Mixed**" : Leaves path settings unchanged.
     - Auto-selected if both absolute and relative paths are present.




### How to Use : FBX Data Importer
1. Select import options as needed.
2. Click the **“Import FBX Data”** button and choose the FBX file to import.
   - The imported armature will be named based on the selected FBX filename.


#### **Setting Options**
- "**Import Custom Normals**"
   - Recommended to keep ON.
   - If the model looks incorrect, try importing again with this OFF.
      - If face normals are broken after re-import, select the affected faces and run “Recalculate Normals” (Shift+N).
- "**Import into New Collection**"
   - Imports the FBX data into a new collection.
      - The collection is created under the Scene Collection or inside the active collection.
      - The collection name matches the FBX filename.
      - Collections allow you to toggle visibility for all contained objects at once, making scene management easier.
   - If OFF, the data is imported directly into the scene.


### How to Use : FBX Data Exporter
1. Enter the name of the FBX file to save.
   - Enabling **“Auto Numbering ”** will automatically append a number to the filename.
2. To export to the same folder as the Blend file, enable **“Save in the same location as the blend file”**.
   - If disabled, a dialog will prompt you to choose a location when exporting.
      - The dialog will also appear if the Blend file has not been saved.
3. If you want to export only part of the scene, configure the **“Export Options”**.
4. Click the **“Export FBX Data”** button to export the file.
   - Make sure bones are included in the export.
 

#### **Export Options**
- **Cursor icon** : Export selected objects only
- **Eye icon** : Export visible objects only
- **Collection icon** : Export objects in the active collection only  

You can combine multiple options.
- Example: **Eye icon** + **Collection icon** → Only visible objects within the active collection will be exported.


   

