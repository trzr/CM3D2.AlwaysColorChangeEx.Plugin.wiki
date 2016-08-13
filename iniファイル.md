### ◇Config/AlwaysColorChangeEx.ini

iniファイルの項目を以下に示す。  
**すべて[Config]セクション** とする。

| キー                 |型      |デフォルト | 説明            
|:---------------------|:-----:|:--------:|:----------------
|ToggleWindow          |KeyCode| F12       | メニュー表示キー
|ToggleWindowModifier  |string | -         | メニュー表示キーの修飾キー(alt, control, shiftを指定可能)<br> (カンマ区切りで複数指定可)<br> 指定キーのいずれか一つで判定
|PresetPath            |string | --        | プリセット保存先パス **[deprecated]**<br>（旧xmlファイルのパス）
|PresetDirPath         |string | --        | プリセット保存先パス
|SliderShininessMax    | float |  20       | Shininessスライダの最大値
|SliderShininessMin    | float |   0       | Shininessスライダの最小値
|SliderOutlineWidthMax | float |   0.1     | OutlineWidthスライダの最大値
|SliderOutlineWidthMin | float |   0       | OutlineWidthスライダの最小値
|SliderRimPowerMax     | float | 200       | RimPowerスライダの最大値
|SliderRimPowerMin     | float |-200       | RimPowerスライダの最小値
|SliderRimShiftMax     | float |   5       | RimShiftスライダの最大値
|SliderRimShiftMin     | float |   0       | RimShiftスライダの最小値
|SliderHiRateMax       | float |   1       | HiRateスライダの最大値
|SliderHiRateMin       | float |   0       | HiRateスライダの最小値
|SliderHiPowMax        | float |  50       | HiPowスライダの最大値
|SliderHiPowMin        | float |   0.001   | HiPowスライダの最小値
|SliderFloatVal1Max    | float | 300       | FloatValue1スライダの最大値
|SliderFloatVal1Min    | float |   0       | FloatValue1スライダの最小値
|SliderFloatVal2Max    | float |  15       | FloatValue2スライダの最大値
|SliderFloatVal2Min    | float | -15       | FloatValue2スライダの最小値
|SliderFloatVal3Max    | float |   1       | FloatValue3スライダの最大値
|SliderFloatVal3Min    | float |   0       | FloatValue3スライダの最小値
|EditShininessMax      | float | 10000     | Shininessテキスト入力最大値
|EditShininessMin      | float |-10000     | Shininessテキスト入力最小値
|EditOutlineWidthMax   | float |   1       | OutlineWidthテキスト入力最大値
|EditOutlineWidthMin   | float |   0       | OutlineWidthテキスト入力最小値
|EditRimPowerMax       | float | 10000     | RimPowerテキスト入力最大値
|EditRimPowerMin       | float |-10000     | RimPowerテキスト入力最小値
|EditRimShiftMax       | float |  10       | RimShiftテキスト入力最大値
|EditRimShiftMin       | float |   0       | RimShiftテキスト入力最小値
|EditHiRateMax         | float | 100       | HiRateテキスト入力最大値
|EditHiRateMin         | float |   0       | HiRateテキスト入力最小値
|EditHiPowMax          | float |  100      | HiPowテキスト入力最大値
|EditHiPowMin          | float |   0.00001 | HiPowテキスト入力最小値
|EditFloatVal1Max      | float | 500       | FloatValue1テキスト入力最大値
|EditFloatVal1Min      | float |   0       | FloatValue1テキスト入力最小値
|EditFloatVal2Max      | float |  50       | FloatValue2テキスト入力最大値
|EditFloatVal2Min      | float | -50       | FloatValue2テキスト入力最小値
|EditFloatVal3Max      | float |  50       | FloatValue3テキスト入力最大値
|EditFloatVal3Min      | float |   0       | FloatValue3テキスト入力最小値
|ToonTexAddon          | string|  --       | ドロップダウン追加texリスト (0.1.0.1～)
|ToonComboAutoApply    | bool  |  true     | ドロップダウン選択時に自動適用(0.2.2.0～)
|DisplaySlotName       | bool  |  false    | ボタン横にスロット名を表示 (0.1.1.0～)
|EnableMask            | bool  |  true     | falseでマスク選択画面において<br>一部アイテム(身体等)を無効化

##### 記述例
以下の設定では、Shift+F12でウィンドウの開閉が可能になります。

~~~ ini
; 設定ファイル
[Config]
; ウィンドウ開閉キー
ToggleWindow=F12
; ウィンドウ開閉 修飾キー(alt, control, shiftを指定可能）
; 複数指定時も、ToggleWindowに加えて下記のいずれか一つが押されれば良い
ToggleWindowModifier=shift
; プリセット保存パス
PresetDirPath=C:\Games\KISS\CM3D2\Sybaris\UnityInjector\Config\ACCPresets
; スライダー範囲
SliderShininessMax=20
SliderShininessMin=0
SliderOutlineWidthMax=0.1
SliderOutlineWidthMin=0
SliderRimPowerMax=200
SliderRimPowerMin=-200
SliderRimShiftMax=5
SliderRimShiftMin=-5
SliderHiRateMax=1
SliderHiRateMin=0
SliderHiPowMax=50
SliderHiPowMin=0.001
SliderFloatVal1Max=300
SliderFloatVal1Min=0
SliderFloatVal2Max=15
SliderFloatVal2Min=-15
SliderFloatVal3Max=1
SliderFloatVal3Min=0
; ToonTamp/ShadowRateToonのドロップダウンリストの
; 追加texファイル(カンマ区切り、.tex不要)
ToonTexAddon=toonGold,toonKuro,toonShiro
;ToonComboAutoApply=true
;EnableMask=true
~~~


##### 記述例2
以下の設定では、追加されたtoonを選択可能になります。(暫定処置）

~~~ ini
; 設定ファイル
[Config]
ToonTexAddon=toonblackmm1,toonblackm1,toongraymm1,toongraym1,toonpurplemm1,toonpurplem1,toonredmmm1,toonredmm1,toonredm1,toonyellowa4,toondressmm_shadow,toondressm_shadow
~~~