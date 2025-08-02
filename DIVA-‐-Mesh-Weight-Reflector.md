## DIVA - Mesh Weight Reflector
選択したメッシュの鏡像反転版を作成するアドオンです。DIVA独自の左右識別名も反転に対応しています。  
Splite Mirror Weightの後継アドオンです。

### **使い方**
1. **鏡像反転版を作成したいオブジェクトを選択** します。
2. 頂点グループの左右識別子検出に使う識別子セットをドロップダウンから選択します。
   - DIVAモデルに使うならデフォルトセットで対応できます。
   - アドオンのプリファレンスから独自の左右識別子名を追加する場合はプリファレンス画面に設置されたUIを編集して下さい。
       - ⚙️アイコンクリックで、アドオンのプリファレンス画面を開くことができます。
3. 必要に応じてオプションを設定してください。
   - デフォルトでは**複製して反転**がONになっています。
     - "**複製して反転**"がONだと、選択したオブジェクトはそのままで、複製が鏡写しになります。
     - "**複製して反転**"がOFFだと、選択したオブジェクトが直接鏡写しのように反転します。
   - 鏡像反転ではなく対称化（普通のミラー）をしたい場合は"**対称化モード**"をONにしてください。
     - "**中央をマージ**"オプションをONにして閾値を設定すると実行時にX=0付近の頂点がマージされます。
4. **Nパネル「DIVA」タブ** の **Mesh Weight Reflector** セクションで **Reflect Mesh Weights** ボタンで実行します。
5. 設定に応じて **オリジナルオブジェクトが鏡像反転** され、ウエイト（頂点グループ名）もボーン識別子設定で選択した識別子セットを基にリネームされます。

### **補足事項**
- 左右対称化ではなく、両側にある非対称メッシュを左右で入れ替え、グループ名も左右識別子ルールに従って入れ替える鏡像反転処理です。
  - もちろん片側にしかメッシュが存在していない状態のオブジェクトにも使用できます。
  - 対称化モードで左右対称にしつつウエイトも左右で振り分けることができます。（股などウエイトが反対側にも微量分布するものは実行後に微調整してください）


### プリファレンスの設定の注意事項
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

## DIVA - Mesh Weight Reflector(English)  
This addon creates a reflected version of the selected mesh.  
It supports inversion of DIVA-style left/right identifiers.  
This is the successor to Splite Mirror Weight.

### How to Use  
1. Select the object that you want to create a reflected version of.  
2. Choose an identifier set from the dropdown to detect left/right identifiers in vertex groups.  
   - For DIVA models, the default set is sufficient.  
   - To add your own identifier names, open the addon preferences and edit the settings.  
     - Click the gear icon to open the Preferences panel.  
3. Configure options as needed.  
   - By default, “Duplicate and Reflect” is enabled.  
     - If enabled, the selected object remains unchanged and a reflected duplicate is created.  
     - If disabled, the selected object itself will be directly reflected.  
   - To perform regular symmetry instead of reflection, enable “Symmetry Mode.”  
     - If “Merge Center” is enabled and a threshold is set, vertices near X=0 will be merged at runtime.  
4. In the “DIVA” tab of the N Panel, click the “Reflect Mesh Weights” button under the Mesh Weight Reflector section.  
5. Based on the settings, a reflected version of the original object will be created, and the vertex group names will be renamed using the selected identifier set.

### Notes  
- This is a reflection operation that swaps left and right sides of asymmetric meshes and renames vertex groups according to defined identifier rules.  
  - It can be used with objects that have geometry on only one side.  
  - In Symmetry Mode, weights are distributed symmetrically. (If weights overlap slightly near the crotch, manual adjustment may be required.)

### Preference Setup Notes  
- Do not use full-width characters in set names or identifiers.  
  Use half-width alphanumeric characters or symbols.  
- Use the up/down arrow buttons to reorder identifier sets in the dropdown list.  
- Click the × button to delete sets or individual identifiers.  
- Click “Add Pair” to add new left/right identifier pairs to a set.  
- Click “Add Identifier Set” (bottom left of the first row) to create a new identifier set.  
- Click the “Reset” button (center of the second row) to discard all edits.  
- Click the “Save” button (bottom right of the second row) to apply changes to the addon.  
- Click “Restore Default Set” (bottom right of the first row) to reset the default identifiers at the top of the list.  
- Click the “Sync” button (bottom left of the second row) to share identifier settings with other DIVA - Blender Addons.  
  - This will copy the configuration file from this addon to other compatible addons.
