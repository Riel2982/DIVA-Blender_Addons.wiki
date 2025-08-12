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
   - "対称化モード"は”Sync Mesh Meights”ボタンで実行します。
5. 設定に応じて **オリジナルオブジェクトが鏡像反転** され、ウエイト（頂点グループ名）もボーン識別子設定で選択した識別子セットを基にリネームされます。

### **補足事項**
- 左右対称化ではなく、両側にある非対称メッシュを左右で入れ替え、グループ名も左右識別子ルールに従って入れ替える鏡像反転処理です。
  - もちろん片側にしかメッシュが存在していない状態のオブジェクトにも使用できます。
  - 対称化モードで左右対称にしつつウエイトも左右で振り分けることができます。（股などウエイトが反対側にも微量分布するものは実行後に微調整してください）
- “Reflect Mesh Weights”または”Sync Mesh Weights”を実行する際、オリジナルに特定モディファイアが付与されている場合、適用してから処理を実行します。
  - 対象モディファイアはデータ転送・ラティス・シュリンクラップ・メッシュ変形・頂点ウエイト編集・頂点ウエイト合成・頂点ウエイト（近接）です。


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
This addon creates a **reflected version of the selected mesh**. It also supports inversion of DIVA-style **left/right identifiers**.  
It is the successor to **Splite Mirror Weight**.

### **How to Use**  
1. **Select the object** that you want to create a reflected version of.  
2. Choose an identifier set from the dropdown menu to detect **left/right vertex group identifiers**.  
   - The **default set** supports DIVA models.  
   - To add custom **left/right identifiers**, use the UI in the addon **Preferences panel**.  
     - Click the **gear icon** to open Preferences.  
3. Configure the options as needed.  
   - By default, **Duplicate and Reflect** is **ON**.  
     - When **ON**, the selected object remains unchanged, and a **reflected duplicate** is created.  
     - When **OFF**, the selected object is **reflected directly**.  
   - To perform **regular symmetry** (not reflection), enable **Symmetry Mode**.  
     - If **Merge Center** is **ON** and a threshold is set, vertices near **X = 0** will be merged during execution.  
4. In the **"DIVA" tab** of the **N Panel**, locate the **Mesh Weight Reflector** section and click **Reflect Mesh Weights**.
   - In "Symmetry Mode", use the “Sync Mesh Weights” button to execute the operation.
5. Based on your settings, the **original object will be reflected**, and **vertex group names** will be renamed using the selected **identifier set**.

### **Notes**  
- This is not symmetry merging but a **left-right reflection process** that swaps mesh sides and renames vertex groups according to **identifier rules**.  
  - Can be used even with objects that have geometry only on one side.  
  - In **Symmetry Mode**, weights are distributed between sides.  
    (If slight weight distribution remains near areas like the **hip**, manual adjustment may be necessary.)
- When “Reflect Mesh Weights” or “Sync Mesh Weights” is executed, specific modifiers on the original mesh are applied before processing.
  - The specific modifiers are: Data Transfer, Lattice, Shrinkwrap, Mesh Deform, Vertex Weight Edit, Vertex Weight Mix, and Vertex Weight Proximity.




### **Preference Setup Notes**  
- Do not use **full-width characters** in set names or identifiers. Use **half-width alphanumerics or symbols**.  
- Use the **▲▼ buttons** to change the order of sets in the dropdown list.  
- Click the **× button** to delete sets or individual identifiers.  
- Use the **Add Pair** button to insert **left/right identifier pairs** into a set.  
- Use the **Add Identifier Set** button at the **bottom left** of the first row to create a new set.  
- Use the **Reset** button at the **center of the second row** to discard changes.  
- Click **Save** (bottom right of the second row) to apply changes to the addon.  
- Click **Restore Default Set** (bottom right of the first row) to recover the default identifier set at the top.  
- Use the **Sync** button (bottom left of the second row) to synchronize identifier sets with other **DIVA - Blender Addons**.  
  - When you click **Sync**, the identifier config file will be **copied to other addons** that use it.
