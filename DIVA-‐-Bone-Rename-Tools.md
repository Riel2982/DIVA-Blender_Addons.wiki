## DIVA - Bone Rename Tools
DIVA独自の左右ボーン名規則をBlender標準機能に対応させるツール。  
DIVAの左右識別子を検出して **.R / .L** を付与して、Xミラーウエイトに対応可能な形式にします。逆にワンクリックで末尾の **.R / .L** を取り除くこともできます。  
細分化で変わってしまったボーン名・頂点グループ名をDIVAの連番規則に合わせてリネームもできます。  
サイドバーのDIVAタブから使用してください。


### Rename Selected Bonesの使い方
連続するボーン列をまとめてDIVAの連版法則でリネームするためのツールです。  
アーマチュアの編集モードで変更したいボーンを選択した状態で実行します。
1. ボーンを選択した状態で右横のボーンアイコンをクリックすると、連続するボーン列が選択されます。同時にベースネームが抽出され、連番開始番号・連番法則・末尾の接尾辞設定も反映されます。
   - テキストボックスに自分でボーン名のベースを入力することもできます。リネームしたいボーン列を選択するのを忘れないでください。
   - 連番開始番号・連番法則・末尾の接尾辞設定も自分で設定することも可能です。
2. 必要に応じて**末端にボーンを追加する**オプションをチェックして、増やしたいボーン数を設定してください。
   - 実行した後からでもオペレーターパネルから調節可能です。
3. **連番リネーム実行**ボタンを押すと、入力されたベースネームと連番法則に従って選択されているボーンがリネームされます。


### Replace Bone Nameの使い方
ボーンの連番部分はそのままでよいが、ベースネーム部分などを変更したい時に使うツールです。  
アーマチュアの編集モードで、変更したいボーンを選択した状態で実行します。
1. 左側のテキストボックスにボーン名の変更対象名を入力し、右側のテキストボックスに変更後の名前を入力します。
   - ボーンを選択した状態で右横のボーンアイコンをクリックすると連続するボーン列が選択され、ベースネームも抽出できます。
2. 変更対象のボーン名に複製した時に付与される.001などの重複識別子がついている場合、オプションにチェックを入れることでリネーム時に除去できます。
3. **指定名でボーン名変更**ボタンを押すと、選択されているボーンの中から一致する部分がリネームされます。


### Invert Selected Bonesの使い方
ボーンの左右反転版を作りたい時に使うツールです。  
アーマチュアの編集モードで、変更したいボーンを選択した状態で実行します。
1. ボーン名の左右識別子対象データセットをボーン識別子のドロップダウンリストから選択してください。
   - ボーン識別子のデータセットはアドオンのプリファレンス画面で編集できます。歯車のアイコンをクリックしてプリファレンスを開いてください。
2. 必要に応じて各チェックオプションを組み合わせてください。
   - "**左右識別子を付与**"オプションはリネーム対象となるボーン名に左右識別子が存在しない時に使ってください。右側のドロップダウンで選択したルールに則って、リネームする時に左右識別子を付与します。
   - "**複製してリネーム**"オプションは選択したボーンはそのままで、別に複製してリネームを実行します。複製されたボーンは一番上は親ボーンとのペアレントが外れている状態なので、適宜正しいボーンにペアレントし直してください。
   - "**選択ボーンをXミラー**"オプションは**複製してリネーム**オプション使用時のみ利用可能です。リネームする時に選択したボーンを一緒に左右反転する機能で、DIVAモデルに対しては**DIVA用**を設定して下さい。
3. **選択ボーン反転リネーム**ボタンを押すと、ボーン識別子データセットとオプション設定に則って選択したボーンが反転リネームされます。
   - 何もチェックオプションを使わない場合は、選択したボーンの左右識別子が反転リネームされます。
   - ボーンを選択した状態で右上のボーンアイコンをクリックすると連続するボーン列が選択されます。


### Other Rename Toolsの使い方
Blenderがミラーの時に左右を認識してくれるよう、アーマチュアのボーンとメッシュの頂点グループをリネームするツールと元に戻すツールです。  
オブジェクトモードでリネームしたいアーマチュアを選択して実行します。
- **対称化付与**： 選択したアーマチュアのボーン名またはメッシュの頂点グループ名の中に含まれるDIVA独自の左右識別子に対応するBlender用の左右識別子(.R / .L)を付与します。個別にリネームすることはできません。
  - アーマチュアとメッシュが紐ついている状態なら、アーマチュア側をリネームした段階でメッシュ側の頂点グループもリネームされます。
  - アーマーチュアの編集モードでは、選択したボーンのみを対象に左右識別子（.R / .L）を付与します。
- **対称化削除**： 全対称化付与で付与した末尾の左右識別子(.R / .L)を一括で削除します。アーマチュアまたはメッシュを選択した状態で実行してください。
  - 同じく、アーマチュアとメッシュが紐ついている状態なら、アーマチュア側をリネームした段階でメッシュ側の頂点グループも除去されます。
  - アーマチュアの編集モードでは、選択したボーンから左右識別子（.R / .L）を除去します。


### 識別子のセット編集の注意事項
- 各セット名・識別子名に全角文字は使用できません。**半角の英数字または記号で入力**してください。
- セット枠の左側にある▲▼ボタンでドロップダウンリストに表示されるセットの順番を変更できます。
- 編集したセットやセットの中の識別子を削除したい時は**×**ボタンをクリックしてください。
- セットの中に左右識別子ペアを増設したい場合は"**ペアを追加**"ボタンをクリックしてください。
- 識別子セットを追加したい場合はプリファレンス下部一段目左側の"**識別子セットを追加**"ボタンを押してください。
- 編集項目を破棄したくなった時はプリファレンス下部二段目中央の**リセット**ボタンを押してください。
- 編集し終わったらプリファレンス下部二段目右側の**保存**ボタンを押してください。アドオンに反映されます。
- プリファレンス下部一段目右側の"**デフォルトセットを復元**"ボタンを押すとセットの最上部にデフォルト設定が復元されます。
- プリファレンス下部二段目左側の**同期**ボタンを押すと、識別子セットを使用する他のDIVA - Blender Addonsとデータを同期することができます。
  - **同期**ボタンを押すと、そのアドオンで設定した識別子設定ファイルが**他のアドオンにコピー**されます。


---  


## DIVA - Bone Rename Tools(English)  
A set of utilities for adapting DIVA's unique left/right bone naming conventions to Blender's standard mirror functionality.  
Access from the "DIVA" tab in the Sidebar.

### How to Use - Rename Selected Bones  
A tool for renaming a continuous bone chain using DIVA-style sequential naming.  
Execute in Edit Mode with the target bones selected.  
1. With bones selected, click the bone icon to auto-select a chain and extract its base name.  
   The starting index, numbering rule, and suffix will be populated accordingly.  
   - Alternatively, enter a base name manually. Don’t forget to select the target bone chain.  
   - You can also manually set the starting number, numbering rule, and suffix.  
2. Optionally enable **Add bones at chain end** and set the number to be added.  
   - The count can be adjusted afterward in the operator panel.  
3. Click the **Execute Sequential Rename** button to apply the naming to the selected bones.

### How to Use - Replace Bone Name  
Use this to replace the base name portion while keeping the numbering unchanged.  
Execute in Edit Mode with the bones to rename selected.  
1. Enter the current base name in the left box and the new name in the right box.  
   - Clicking the bone icon will auto-select the chain and extract the base name.  
2. To remove duplicate suffixes (e.g. `.001`), check the corresponding option.  
3. Click the **Rename Bones by Specified Name** button to apply the replacement to matching bone names.

### How to Use - Invert Selected Bones  
A tool to generate mirrored versions of selected bones.  
Execute in Edit Mode with bones selected.  
1. Choose a side-identifier rule set from the dropdown menu.  
   - Rule sets can be edited in Preferences via the gear icon.  
2. Combine available options as needed:  
   - **Assign Left/Right Identifiers**: Appends .R / .L suffixes when missing, using the selected rule.  
   - **Duplicate and Rename**: Creates renamed copies without modifying original bones.  
     - Duplicated bones will lose their parent relationship, so manual re-parenting is required.  
   - **Mirror Selected Bones on X-axis**: Available only when duplicating.  
     - For DIVA models, set this to **DIVA mode**.  
3. Click the **Invert Left/Right Bone Names** button to rename based on the rule set and selected options.  
   - If no options are checked, only the side suffix will be inverted.  
   - Clicking the bone icon will auto-select a connected bone chain.

### How to Use - Other Rename Tools  
Tools for renaming bones and vertex groups so Blender can recognize symmetry.  
Execute in Object Mode with the target armature selected.  
- **Apply Symmetry Renaming**: Appends Blender-style `.R / .L` suffixes to DIVA-style side identifiers in bone or vertex group names.  
  - If mesh objects are linked to the armature, vertex group names will be updated as well.  
  - In Edit Mode, only selected bones will be affected.  
- **Remove Symmetry Renaming**: Removes `.R / .L` suffixes added via Apply Symmetry.  
  - Works on selected armatures or meshes.  
  - In Edit Mode, only selected bones will be affected.

### Notes on Editing Identifier Sets  
- Do not use full-width characters for set names or identifiers. Use half-width alphanumeric characters and symbols.  
- Use ▲▼ buttons to change the display order of rule sets in the dropdown.  
- Click the **×** button to delete individual identifiers or sets.  
- Use the **Add a Pair** button to insert new left/right identifier pairs.  
- Use the **Add Identifier Set** button to create a new rule set.  
- To discard edits, click the **Reset** button in the second row of the preference panel.  
- To apply edits, click the **Save** button in the lower right corner.  
- Click **Restore Default Set** to recover default rules at the top of the list.  
- Click the **Synchronize** button to share identifier settings across other DIVA – Blender Addons.  
  - This copies the current identifier file into other addon's directories.