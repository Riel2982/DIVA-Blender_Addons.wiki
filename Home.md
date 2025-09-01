# DIVA-Blender_Addons
DIVAのモデル編集に活用するBlenderアドオン集。  
コードは **Microsoft Copilot** および **ChatGPT** を使用して生成され、一部調整が加えられています。  
**Blender 3.6** にて検証済み。


- **[Bone Position Rotation Scale](https://github.com/Riel2982/DIVA-Blender_Addons/wiki/DIVA-%E2%80%90-Bone-Position-Rotation-Scale#diva---bone-position-rotation-scale)**

  - Blenderのアーマチュアからボーンデータ（位置・回転・スケール・親ボーン情報）を取得するツール。
  - Saltlapse氏が公開しているコード（[GitHubリポジトリ](https://github.com/Saltlapse/Blender-Mod-Scripts)）のBlenderアドオン化。  

- **[Bone Rename Tools](https://github.com/Riel2982/DIVA-Blender_Addons/wiki/DIVA-%E2%80%90-Bone-Rename-Tools#diva---bone-rename-tools)**

  - DIVA独自のボーン規則名に合わせてリネームを行う関連ツール。
  - リネームと同時にボーンを複製・反転・追加する機能もあり。

- **Bone Transfer Tools**
  - ボーンを簡単に移植するためのツール。
  - 現在開発中です。

- **[FBX Operation Pack](https://github.com/Riel2982/DIVA-Blender_Addons/wiki/DIVA-%E2%80%90-FBX-Operation-Pack#diva---fbx-operation-pack)**  

  - DIVAモデルのFBXのインポートとエクスポートをサポートするツール。
  - Blender標準アドオンである"**FBX format**"導入必須です。

- **[Mesh Weight Reflector](https://github.com/Riel2982/DIVA-Blender_Addons/wiki/DIVA-%E2%80%90-Mesh-Weight-Reflector#diva---mesh-weight-reflector)**

  - 選択したメッシュの鏡像反転版を作成するツール。  



## アドオンの更新方法
アドオンのプリファレンス画面からアドオンの更新確認と、インストールが可能です。
- **更新を確認**ボタンを押すとGitHubのリリースページが開くので、そこでアドオンの更新状況を確認してください。
  - DIVA - Blender_Addonsの最新リリースに含まれているZIPファイルを確認して更新が必要か判断してください。
- **インストール**ボタンを押すと選択したZIPファイルがインストールされます。
  - **更新ファイル候補リストからZIPファイルを選択**するか、リストから選択しない場合はインストールボタンを押すと選択ダイアログが表示されるので、そこで更新に使うZIPファイルを選択してください。
  - 更新完了後はblenderを再起動して下さい。再起動されるまで更新が反映されません。
  - 識別子設定ファイルは引き継がれますが、それ以外のファイルがアドオンフォルダに入っていた場合、不要ファイル扱いで削除される可能性があります。
- **アドオンフォルダを開く**ボタンでアドオンがインストールされているフォルダを開くことができます。
- GitHubでアドオンが更新された時は、最新版のバージョンとダウンロードボタンを含む通知がプリファレンス画面に表示されます。
  - 通知は「更新を確認」または「インストール」後に自動的に非表示になります。
- **ZIP保存先フォルダパス**にパスを指定すると更新ファイル候補リストから指定した場所にある各アドオンのZIPファイルを選択できるようになります。
  - **AZ**ボタンを押すとリストが名前順ソートに切り替わります。もう一度押すと逆順ソートになります。
  - **砂時計**ボタンを押すとリストが日時順ソートに切り替わります。もう一度押すと逆順ソートになります。
  - **🔁**ボタンを押すとリストが最新のものに更新されます。リストが白紙の時もこのボタンを押してください。  




---
  
  
  
  
# DIVA-Blender_Addons(English)  
A collection of Blender addons designed to support editing DIVA models.  
The code was generated using **AI tools** including **Microsoft Copilot** and **ChatGPT**, with manual adjustments applied as needed.  
Verified on **Blender 3.6**.


- **[Bone Position Rotation Scale](https://github.com/Riel2982/DIVA-Blender_Addons/wiki/DIVA-%E2%80%90-Bone-Position-Rotation-Scale#diva---bone-position-rotation-scaleenglish)**  

  - Retrieves bone data (position, rotation, scale, and parent relationships) from Blender's armature system.  
  - Packaged as a Blender addon based on code published by Saltlapse ([GitHub repository](https://github.com/Saltlapse/Blender-Mod-Scripts)).

- **[Bone Rename Tools](https://github.com/Riel2982/DIVA-Blender_Addons/wiki/DIVA-%E2%80%90-Bone-Rename-Tools#diva---bone-rename-toolsenglish)**  

  - Renames bones to follow DIVA-specific naming conventions.  
  - Also includes functions to duplicate, mirror, and add bones during renaming.

- **Bone Transfer Tools**  
  - Simplifies the process of transferring bones between armatures.
  - Currently under development.

- **[FBX Operation Pack](https://github.com/Riel2982/DIVA-Blender_Addons/wiki/DIVA-%E2%80%90-FBX-Operation-Pack#diva---fbx-operation-packenglish)**

  - Supports importing and exporting DIVA models in FBX format.  
  - Requires the built-in Blender add-on **"FBX format"** to be enabled.  

- **[Mesh Weight Reflector](https://github.com/Riel2982/DIVA-Blender_Addons/wiki/DIVA-%E2%80%90-Mesh-Weight-Reflector#diva---mesh-weight-reflectorenglish)**  

  - Generates a mirror-image mesh with reflected vertex weights.  



## Addon Update Instructions

Addons can be checked and installed from the Blender preferences panel.

- Click **Check for Updates** to open the GitHub releases page and review the latest versions.
  - Look for ZIP files included in the latest release of DIVA - Blender_Addons and decide if an update is needed.

- Click the **Install** button to install a selected ZIP file.
  - You can either choose a file from the update candidates list or, if none is selected, the button will open a file selection dialog.
  - After installation, please restart Blender to apply the update.
  - The identifier configuration file will be retained, but other non-standard files in the addon folder may be deleted during the update process.

- Click **Open Addon Folder** to view the installation directory for the add-ons.

- When an update is available, a notification appears in the preferences panel showing the latest version and a download button.
  - The notification is automatically hidden after checking for updates or installing.

- Specify a path in the **ZIP File Storage Path** field to browse update ZIPs from that location.

  - Click the **AZ** button to sort the list alphabetically (toggle ascending/descending).
  - Click the **Hourglass** button to sort by modified date (toggle ascending/descending).
  - Click the **🔁 Refresh** button to reload the list—especially useful when the list appears empty.


