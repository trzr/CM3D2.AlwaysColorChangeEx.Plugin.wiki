### ◇Config/AlwaysColorChangeEx.ini

iniファイルの項目を以下に示す。  
**すべて[Config]セクション** とする。

| キー                 |型      |デフォルト   | 対応版 |説明            
|:---------------------|:-----:|:---------:|:---:|:----------------
|ToggleWindow          |KeyCode| F12       | - |　メニュー表示キー
|ToggleWindowModifier  |string | -         | - | メニュー表示キーの修飾キー(alt, control, shiftを指定可能)<br> (カンマ区切りで複数指定可)<br> 指定キーのいずれか一つで判定
|PrevKey               |KeyCode| Mouse3    |0.3.0.1| ファイル参照画面の戻るキー
|NextKey               |KeyCode| Mouse4    |0.3.0.1| ファイル参照画面の進むキー
|PresetDirPath         |string | --        | - | プリセット保存先パス
|SliderShininessMax    | float |  20       | - | Shininessスライダの最大値
|SliderShininessMin    | float |   0       | - | Shininessスライダの最小値
|SliderOutlineWidthMax | float |   0.1     | - | OutlineWidthスライダの最大値
|SliderOutlineWidthMin | float |   0       | - | OutlineWidthスライダの最小値
|SliderRimPowerMax     | float | 200       | - | RimPowerスライダの最大値
|SliderRimPowerMin     | float |-200       | - | RimPowerスライダの最小値
|SliderRimShiftMax     | float |   1       | - | RimShiftスライダの最大値
|SliderRimShiftMin     | float |   0       | - | RimShiftスライダの最小値
|SliderHiRateMax       | float |   1       | - | HiRateスライダの最大値
|SliderHiRateMin       | float |   0       | - | HiRateスライダの最小値
|SliderHiPowMax        | float |  50       | - | HiPowスライダの最大値
|SliderHiPowMin        | float |   0.001   | - | HiPowスライダの最小値
|SliderFloatVal1Max    | float | 300       | - | FloatValue1スライダの最大値
|SliderFloatVal1Min    | float |   0       | - | FloatValue1スライダの最小値
|SliderFloatVal2Max    | float |  15       | - | FloatValue2スライダの最大値
|SliderFloatVal2Min    | float | -15       | - | FloatValue2スライダの最小値
|SliderFloatVal3Max    | float |   1       | - | FloatValue3スライダの最大値
|SliderFloatVal3Min    | float |   0       | - | FloatValue3スライダの最小値
|EditShininessMax      | float | 10000     | - | Shininessテキスト入力最大値
|EditShininessMin      | float |-10000     | - | Shininessテキスト入力最小値
|EditOutlineWidthMax   | float |   1       | - | OutlineWidthテキスト入力最大値
|EditOutlineWidthMin   | float |   0       | - | OutlineWidthテキスト入力最小値
|EditRimPowerMax       | float | 10000     | - | RimPowerテキスト入力最大値
|EditRimPowerMin       | float |-10000     | - | RimPowerテキスト入力最小値
|EditRimShiftMax       | float |   5       | - | RimShiftテキスト入力最大値
|EditRimShiftMin       | float |   0       | - | RimShiftテキスト入力最小値
|EditHiRateMax         | float | 100       | - | HiRateテキスト入力最大値
|EditHiRateMin         | float |   0       | - | HiRateテキスト入力最小値
|EditHiPowMax          | float | 100       | - | HiPowテキスト入力最大値
|EditHiPowMin          | float |   0.00001 | - | HiPowテキスト入力最小値
|EditFloatVal1Max      | float | 500       | - | FloatValue1テキスト入力最大値
|EditFloatVal1Min      | float |   0       | - | FloatValue1テキスト入力最小値
|EditFloatVal2Max      | float |  50       | - | FloatValue2テキスト入力最大値
|EditFloatVal2Min      | float | -50       | - | FloatValue2テキスト入力最小値
|EditFloatVal3Max      | float |  50       | - | FloatValue3テキスト入力最大値
|EditFloatVal3Min      | float |   0       | - | FloatValue3テキスト入力最小値
|EditShininessFormat   | string| F2        | 0.2.9.5| Shininessテキスト入力フォーマット
|EditOutlineWidthFormat| string| F5        | 0.2.9.5| OutlineWidthテキスト入力入力フォーマット
|EditRimPowerFormat    | string| F3        | 0.2.9.5| RimPowerテキスト入力フォーマット
|EditRimShiftFormat    | string| F5        | 0.2.9.5| RimShiftテキスト入力フォーマット
|EditHiRateFormat      | string| F2        | 0.2.9.5| HiRateテキスト入力フォーマット
|EditHiPowFormat       | string| F5        | 0.2.9.5| HiPowテキスト入力フォーマット
|EditFloatVal1Format   | string| F2        | 0.2.9.5| FloatValue1テキスト入力フォーマット
|EditFloatVal2Format   | string| F3        | 0.2.9.5| FloatValue2テキスト入力フォーマット
|EditFloatVal3Format   | string| F3        | 0.2.9.5| FloatValue3テキスト入力フォーマット
|ToonTex               | string|  --       | 0.2.9.0| ドロップダウンtexリスト
|ToonTexAddon          | string|  --       | 0.1.0.1| ドロップダウン追加texリスト
|ToonComboAutoApply    | bool  |  true     | 0.2.2.0| ドロップダウン選択時に自動適用
|DisplaySlotName       | bool  |  false    | 0.1.1.0| ボタン横にスロット名を表示
|EnableMask            | bool  |  true     | - | falseでマスク選択画面において<br>一部アイテム(身体等)を無効化
|SSWithoutUI           | bool  |  false    | 0.2.9.0| スクリーンショット時にUIを自動で隠すか
|EnableScenes          | string | -        | 0.2.9.0| 有効化するシーン番号（カンマ区切り）
|DisableScenes         | string | -        | 0.2.9.0| 無効化するシーン番号（カンマ区切り）
|EnableOHScenes        | string | -        | 0.2.9.0| Chu-B版で有効化するシーン番号（カンマ区切り）
|DisableOHScenes       | string | -        | 0.2.9.0| Chu-B版で無効化するシーン番号（カンマ区切り）


| キー                 | 型     | デフォルト  | 対応版   | 説明 
|:--------------------|:------:|:--------:|:-------:|:----------------
| EnableTexAnimator   | bool   | false    | 0.3.2.0 | TexAnimator機能の有効化
| AnimeFPS            | int    | 30       | 0.3.2.0 | テクスチャのデフォルト切替え間隔<br>CM3D2側の描画速度にも影響をうけます
| DetectRate          | int    | 60       | 0.3.2.0 | 更新検知間隔.単位はフレーム
| TextureScaleRestore | bool   | false    | 0.3.2.0 | テクスチャのオフセット/スケールのリセット機能

<!--
| SliderFPSMax        | float  | 80       | アニメーション切替え速度スライダー最大値
| SliderFPSFormat     | string | F3       | スライダーの表記フォーマット<br>（書式はC#の数値書式）
| SliderScrollFormat  | string | F5       | スライダー(スクロール)の表記フォーマット<br>（書式はC#の数値書式）
-->

* **シーン番号について**  
指定するシーン番号については、[[Scene|Scene]] を参照してください。  
0.2.9.6以降では、プログラム内部で扱っていない未知のシーン番号となった場合、デフォルトで有効となります。  
また、EnableSenes,DisableScenes両方に同番号を指定した場合、EnableSenesが優先となります。

#### ○設定例１: UI表示キーの変更
以下の設定では、Shift+F12でウィンドウの開閉が可能になります。

~~~ ini
; 設定ファイル
[Config]
; ウィンドウ開閉キー
ToggleWindow=F12
; ウィンドウ開閉 修飾キー(alt, control, shiftを指定可能）
; 複数指定時も、ToggleWindowに加えて下記のいずれか一つが押されれば良い
ToggleWindowModifier=shift
~~~


#### ○設定例２: エディット画面と撮影モードで動作しないようにする場合  

通常版・Chu-B版ともに設定した例です。

~~~ ini
; 設定ファイル
[Config]
; 強制的に無効化するシーン番号
DisableScenes=5,27
; 強制的に無効化するシーン番号(ChuB版)
DisableOHScenes=4,21
~~~