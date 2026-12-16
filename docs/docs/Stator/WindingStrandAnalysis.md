---
sidebar_position: 5
title: "Advance: 素線メッシュと過渡解析"
---

# 素線メッシュ・転位と過渡解析

:::info[Advance向け機能]
本機能は **Advance向け** の詳細解析機能です。個別素線の渦電流、並列経路の電流分配、転位による損失の変化を調べる用途を想定しています。入力・メッシュ・回路を確認できる利用者を対象とし、Nextで案内する開発中の機能です。
:::

## 基本の流れ

1. `Stator > Windings` で `Turns per Coil` と `Parallel Paths` を設定します。
2. `Stator > Winding Conductor` で素線・ターンの寸法、材料、絶縁を設定し、`Slot Packing` で配置を確認します。
3. `Mesh Individual Strands` をオンにして、素線と絶縁を解析用GEO・メッシュへ反映します。
4. 必要に応じて素線転位表を設定し、メッシュを作成します。
5. **この条件で** `Analyses > Transient` を作成し、電流・回転数・時間刻み・出力を設定して実行します。
6. `Plot Field` と `Plot Output` で発熱密度、スロット・経路別の発熱、経路電流を確認します。

`Mesh Individual Strands` はメッシュと解析入力の切替です。オン・オフでSlot Packingの導体配置を切り替えるものではありません。オフでは集約した巻線領域とPHICOIL、オンのTransientでは個別導体領域とSUFCUR2を使用します。切替後はメッシュを再作成してください。

## ターンと内部素線

| 設定 | 意味 |
| --- | --- |
| `Parallel Paths` | 1ターン内部に配置する並列素線数 |
| 丸線の `Conductor Diameter` | 内側の裸銅素線1本の直径 |
| `Inner Strand Coating Thickness` | 丸素線ごとの片側被膜厚さ |
| `Turn Outer Diameter` | 束全体の外径。0は自動決定 |
| `Turn Insulation Thickness` | ターン外側の片側絶縁厚さ |
| `Inner Insulation Material` | 内部の絶縁材料。`Same as Turn Insulation` はターン絶縁材を使用 |
| 平角線の `Conductor Width/Height` | 1ターンのコア寸法。内部絶縁の隙間を含み、ターン外側絶縁を除く |
| `Strands in Radial/Tangential Direction` | ターン内部の径方向・接線方向の分割数 |
| `Internal Insulation Thickness` | 平角線の内部分割間の絶縁隙間 |

個別素線モードでは丸線の `Strands in Hand = 1`、平角線では径方向分割数×接線方向分割数を `Parallel Paths` に一致させます。平角線の内部銅寸法は、ターン寸法・分割数・内部絶縁厚さから導出されます。材料はプロジェクトのMaterialsに登録したものを選択します。

## 導体・絶縁と表皮メッシュ

`Mesh > Stator` で次の項目を設定します。

| 項目 | 意味 |
| --- | --- |
| `Strand Copper Size` | 銅内部の要素サイズ。0は裸素線の最小寸法の1/4を自動使用 |
| `Skin Depth` | 表面から等厚層を作る深さ（mm）。0で表皮層を無効化 |
| `Skin Layers` | Skin Depthの範囲を等分する層数 |
| `Windings` | 素線の周囲の巻線領域のサイズ |

例えば `Skin Depth = 0.2 mm`、`Skin Layers = 3` は、表面から約0.0667 mmずつ3層を作ります。中心側は徐々に粗くします。深さは丸線の裸銅半径または平角線の裸銅短辺の半分より小さく設定します。表皮厚さを周波数・材料から自動計算する設定ではありません。

銅表面、絶縁層内側・外側の境界分割を揃え、隣接する巻線領域も同じ境界節点を使用します。丸線・平角線に対応し、平角線の絶縁と表皮層は層状の四角形メッシュになります。ゼロに近いターン間隔では、メッシュ品質を保つため微小な有効隙間を設ける場合があります。要素数が増えるため、必要な精度に合わせて設定してください。

`Segmentation` も併用できます。分布巻きでは半ティースのステータコアを鏡面コピーして1スロット分にし、全スロットの導体メッシュを結合して回転コピーします。集中巻きでは半スロット＋半ティースの領域を基準にします。

## 素線転位

`Parallel Paths >= 2` で `Strand Transposition` をオンにし、`Edit Strand Transposition...` を開きます。各コイル側の **Electrical path → Physical position** を入力します。位置番号は断面内の場所、経路番号は電気的に追跡する並列枝です。各コイル側で位置1〜並列数を重複なく指定します。同じコイル側内の全ターンに同じ表を適用します。

4並列・8極48スロットの例:

| スロット | 経路1,2,3,4が通る物理位置 |
| --- | --- |
| 1〜6 | 1,2,3,4 |
| 7〜12 | 4,3,2,1 |

これにより同相のコイル側の間で経路が占める位置が変わります。全スロットを一律に4,3,2,1にすると経路番号全体の付け替えになり、スロット間の相対的な転位にはなりません。

`Identity (all)` は全コイル側を同じ番号への対応に戻し、`Reverse selected coil side` は選択したコイル側を反転します。Slot Packingでは位置番号と `P` 付きの経路番号を併記します。表の戻り側スロットはSWATのoverhangによる参考表示です。

転位時は最低1極対（2極）を解析します。8極48スロットでは2極・12スロットとなり、周期が合わない巻線ではより広い領域が必要です。転位をオンにして解析領域が変わったときはメッシュを再作成します。対応表のみの変更では形状・Physical IDは変えず、SUFCUR2が参照する銅領域を変更します。NETWORKの系列番号と節点が同じでも転位は反映されます。

転位は2D断面間の離散的な結線変更です。軸方向の連続した撚り、転位部の追加長さ・抵抗、コイルエンドの3D渦電流を直接モデル化する機能ではありません。

## Analysisごとの条件保持と比較

Analysisは作成時の転位表・材料・寸法・メッシュ条件を保持します。プロジェクト設定の変更、Validate、Runで既存Analysisの入力を自動再生成しません。転位なしで `transient` を作成した後、プロジェクトの表を変更して `transient_1` を作成すると、異なる条件を同じプロジェクト内に保持できます。

現在のプロジェクト条件を既存Analysisへ反映したいときは、**そのAnalysisの右クリックメニュー → Update from Input Control** を選択します。選択したAnalysisだけを更新し、結果は再計算するまで残ります。直接編集したJSONを解析プロパティへ読み戻す操作はInput Controlタブの **Save JSON** です。

取り込んだ解析用メッシュも各Analysis内に保持します。後でプロジェクト側のメッシュを再生成しても自動上書きしません。未取込のケースには、保持した形状条件と互換性のあるメッシュが必要です。メッシュを削除した場合も、この互換性を確認してから取り込みます。

比較時は時間刻み・ステップ数・電流・回転数・Static restartを揃えます。基準側も転位オン＋Identityにすると、両条件で同じ2極領域を比較できます。過去の版で既に上書きされた入力・未保存の転位条件は復元できません。

## SUFCUR2、Static restartと初期過渡

同一相・経路・コイル側の各ターン断面を1つのSUFCUR2にまとめ、NETWORKでコイル側間を直列、経路間を並列に接続します。`Restart from Static` の初期計算では、同じ銅領域・SERIES_ID・NETWORKを持つPHICOILへ切り替えます。確認用に `static_input.json`、`static_check`、`static_output`、`static_output.json` を保存します。

Staticの並列電流分配は抵抗の影響による初期状態です。Transientでは位置ごとの誘導電圧・インダクタンスの影響が加わるため、開始直後に経路電流の過渡変化が発生し得ます。これだけで再スタートの受け渡し失敗とは判断できません。十分な時間幅と時間刻みで確認し、転位による循環電流・損失の変化を評価してください。

## 発熱の出力と表示

- `Heat Density Field`: `10_3_Post_Files.HEAT`。`Save fields` も有効にし、Plot Fieldで `Heat generation density (W/m3)`（HEAT-elem-1）を選択します。
- `Heat Totals`: `11_Print_Output.HEAT`。物性別の発熱量をoutput.jsonへ出力します。
- `Plot Output > PMSM Transient`: スロット・半スロット領域・並列経路別のWinding HeatとTotalを確認できます。Totalは解析セクタ内の合計で、全周換算ではありません。

個別素線解析では両HEAT出力が既定でオンですが、チェックボックスで変更できます。経路電流と発熱を同じ時間範囲で比較してください。転位による損失低減量は運転条件と配置によって変わります。

APIは[個別素線解析API](../../api/Stator/winding-strand-analysis)を参照してください。
