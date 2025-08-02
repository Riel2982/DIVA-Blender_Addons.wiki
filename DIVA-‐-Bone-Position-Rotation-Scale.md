## DIVA - Bone Position Rotation Scale  
このアドオンは、**Blenderのアーマチュアからボーンデータ（位置・回転・スケール・親ボーン情報）を取得し、ファイルに保存する** ためのツールです。  
サイドパネルの「DIVA」タブから使用してください。

### Bone Data Exporterの使い方  
1. オブジェクトモードで **ボーンデータを取得したいアーマチュアを選択** します。  
2. **Bone Data Exporter** セクションで **Export Bone Data** ボタンをクリックします。  
3. 設定に応じてボーンデータファイルが出力されます。  

#### 設定オプション  
- **File Name（ファイル名）**  
  - 保存するファイル名を入力してください（拡張子は不要）。  
  - デフォルトのままでも問題ありません。  
- **Export Path（保存場所）**  
  - フォルダアイコンをクリックして保存先を設定してください。  
  - デフォルトでは、現在作業中の `.blend` ファイルと同じフォルダに保存されます。  
- **Auto Open File（自動で開く）**  
  - エクスポート後、出力したファイルを**自動で開きたい場合** はチェックを付けてください。  
- **Overwrite Existing File（上書き保存の可否）**  
  - **既存ファイルを上書きしたくない場合** はチェックを外してください。  
  - チェックを外すと、既存ファイルがある場合はタイムスタンプ付きの新しいファイルとして保存されます。  
- **Export as JSON（JSON形式で保存）**  
  - **デフォルトではテキスト形式で保存** されます。  
  - **JSON形式で保存したい場合** はチェックを付けてください。  


### Bone Data Checkerの使い方

1. オブジェクトモードで **ボーンデータを取得したいアーマチュアを選択** します。  
2. **Bone Data Checker** セクションで **Export Bone Data** ボタンをクリックすると編集モードに切り替わり、リストに取得したボーン名が一覧表示されます。
3. リストにチェックボタンが設置されています。ボーンデータを確認したいボーン名にチェックを入れてください。
4. リストの下にチェックを入れたボーンデータが表示されます。データの右側に設置されている**コピーボタン**でコピーした値をMMMに貼り付けて下さい。

#### 補足事項

- **List Mode**（リスト表示フィルター）
   - **全て表示**: アーマーチュアのボーン全てが表示されます
   - **表示中のみ**: 3D Viewで非表示中のボーンは表示されません
   - **選択中のみ**: 3D Viewで選択状態のボーンのみ表示されます
   - **未選択のみ**: 3D Viewで選択していないボーンが表示されます
- **➕**ボタン・**➖**ボタン
   - 3D Viewで選択したボーンにデータ表示のチェックマークを付ける / 解除するボタンです。
- **マウスポインタ**のようなボタン
   - List Modeに表示されているボーンを全て3D Viewで選択状態にする / 選択解除するボタンです。
- **チェックボックス**ボタン
   - List Modeで表示されているボーン全てをボーンデータ表示対象にする / 除外するボタンです。


### コードについて  
**Original script by Saltlapse.**  
Saltlapse氏が公開しているコード（[GitHubリポジトリ](https://github.com/Saltlapse/Blender-Mod-Scripts)）をBlenderアドオン化しました。  
アドオン化に際し、**元のスクリプトの構成はほぼそのまま維持** しつつ、いくつかの機能を加えています。  
許可をくださったSaltlapse氏に感謝します。  

---  

## DIVA - Bone Position Rotation Scale(English)  
This addon allows you to **extract bone data (position, rotation, scale, and parent bone info) from a Blender armature and save it to a file**.  
You can easily access it from the "DIVA" tab in the N Panel.  

### How to Use: Bone Data Exporter  
1. **Select the armature** from which you want to extract bone data.  
2. Open the **"DIVA" tab in the N Panel** and click **Export Bone Data**.  
3. A bone data file will be generated based on your settings.  

#### Settings Options  
- **File Name**  
  - Enter the desired file name (without an extension).  
  - You can leave it as the default setting if needed.  
- **Export Path**  
  - Click the folder icon to set the save location.  
  - By default, the file will be saved in the same folder as the current `.blend` file.  
- **Auto Open File**  
  - Check this option if you want the exported file to open automatically after saving.  
- **Overwrite Existing File**  
  - Uncheck this option to prevent overwriting existing files.  
  - If unchecked, the addon will append a timestamp to new file names instead of replacing existing ones.  
- **Export as JSON**  
  - **By default, the file is saved in text format**.  
  - Check this option to save the data as a **JSON file** instead.  


### How to Use – Bone Data Checker  
1. In Object Mode, **select the armature from which you want to retrieve bone data**.  
2. In the **Bone Data Checker** section, click the **Export Bone Data** button.  
   It will switch to Edit Mode and display a list of bone names.  
3. Check the boxes next to the bones you want to inspect.  
4. Selected bone data will be displayed beneath the list.  
   Use the **Copy** button on the right to copy values and paste them into MMM.

#### Additional Notes  
- **List Mode** (List display filter)  
   - **Show All**: Displays all bones in the armature  
   - **Visible Only**: Hidden bones in the 3D View are excluded  
   - **Selected Only**: Displays only bones currently selected in the 3D View  
   - **Unselected Only**: Displays bones that are not currently selected  

- **➕ / ➖ buttons**  
   - Add or remove data-display checkmarks for bones selected in the 3D View  

- **Mouse Pointer icon**  
   - Select or deselect all bones shown in List Mode in the 3D View  

- **Checkbox icon**  
   - Mark or unmark all bones in List Mode as data-display targets


### About the Code  
**Original script by Saltlapse.**  
This addon is based on a script published by Saltlapse on GitHub ([GitHub Repository](https://github.com/Saltlapse/Blender-Mod-Scripts)).  
While adapting it into an addon, I **kept the original script's structure mostly intact** while adding some features.  
Special thanks to Saltlapse for allowing this!   