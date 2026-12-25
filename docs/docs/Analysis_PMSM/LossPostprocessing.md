---
sidebar_position: 7
title: 鉄損・PM渦電流損（Next）
description: 材料設定から鉄損・永久磁石渦電流損の計算、結果表示までの操作。
---

# 鉄損・永久磁石渦電流損のポスト処理

解析チェックポイントを右クリックし、**Loss postprocessing…** を開きます。材料設定から、損失用磁界波形の保存、鉄損・PM損失計算、結果表示までGUIで操作できます。

:::info Nextの対応範囲
Transient、Back EMF、dq analysis、torque vs current、Efficiency Mapに対応します。Static単独の解析は対象外です。途中のStatic初期化は自動実行される場合があります。

ここではeMotorSolutionの操作を説明します。計算手法の定式化や精度検証の詳細は、EMSolutionDocsまたは技術解説サイトで扱います。
:::

## 1. 材料と解析条件を準備する {#1-prepare-materials}

[Materials](../Materials/index.md)で、次の物性を確認します。

| 対象 | 確認する値 |
| --- | --- |
| 磁石 | 導電率。PM損失画面にもMaterialsの値が表示されます |
| 鉄心 | 密度、鉄損係数、選択した鉄損モデルに必要な物性 |
| Post1Dを使う鉄心 | 上記に加え、板厚、導電率、積層方向など |
| 巻線 | 通常の回路・導体設定。効率計算では巻線抵抗も確認 |

不足値は画面下部のエラー／警告に従って設定します。必要条件が満たされるまで損失計算は実行できません。

通常の2D磁界解析で磁石や鉄心の渦電流を解かない場合は、Analysisの **No eddy current** を有効にします。Materialsの物性を保持したまま、磁界解析入力の導電率を0にします。巻線導体の導電率は回路連成のため保持されます。PM損失にはMaterialsの実際の導電率を使います。

:::warning 損失の重複
PM sourceに使う磁石の2D導電率は0にします。同じ磁石領域の2D渦電流損とPM専用損失を重ねて採用しないでください。**FEM Joule** は保存磁界からのジュール損評価で、巻線回路の銅損やPM専用損失の追加コピーとして合算しません。
:::

## 2. 鉄損を設定する {#2-configure-iron-loss}

**Iron / FEM Joule** タブで **Calculate saved-field iron / FEM Joule loss** を有効にし、Adopted componentsの **Iron** を選びます。

| 項目 | 操作 |
| --- | --- |
| Material IDs | 評価するステータ・ロータ鉄心の材料IDを確認 |
| Iron loss model | 波形係数法は **waveform**、Post1Dは **lamination_1d**。保存入力の設定を使う場合は **inherit_source** |
| Iron-loss coordinates | 通常は **Cylindrical motor coordinates (Br / Btheta / Bz)** を選択 |
| Coordinate origin / axis | モータ中心と回転軸。XYモデルの例は原点 **[0, 0, 0]**、軸 **[0, 0, 1]** |
| 平均範囲 | 定常な完全一周期。まずはsourceに追従する自動設定を使用 |

円筒座標の選択は波形係数法とPost1Dの両方に適用されます。Post1Dの局所zは積層方向に合わせます。既存入力の座標を使う場合は **Inherit saved source COORD_ID** を選び、参照先を確認します。座標番号0が自動的に円筒座標になるわけではありません。

座標の追加・選択だけなら、対応する保存磁界を使って後処理できます。通常2D解析の再実行は不要です。過去結果は自動更新されないため、損失ジョブは再実行してください。

### Post1Dの並列数 {#post1d-threads}

元入力からの継承、逐次、自動、スレッド数指定を選択できます。元の **PARALLEL_NO** が大きい場合も継承されます。実行結果で要求数・実使用数・逐次へ戻った理由を確認します。

複数運転点の同時実行では、ケースの並列数と各Post1Dジョブのスレッド数を合わせて管理してください。並列数を増やしても、時間刻みや非線形収束条件の確認は必要です。

## 3. PMモデルを選ぶ {#3-choose-the-pm-model}

**PM eddy loss** タブで **Calculate PM loss** を有効にし、Modelを選択します。同じ物理領域には1モデルを採用します。

| GUIのモデル | 使い方 |
| --- | --- |
| **1. 3D potential (no reaction field)** | 反作用磁界なし。まずsource・操作・結果を確認する場合に使用 |
| **2. Local 3D reaction field / external R = 0** | 磁石内の反作用を計算。外部R=0は自動設定され、JSON手入力は不要 |
| **3. Local 3D reaction field + identified / specified external R** | Br±追加解析から外部Rを同定、または同定済み／指定Rを使用 |

磁石導電率、**One segment's FULL height**、分割数、絶縁ギャップ、軸方向の全域／半域、メッシュ分割を確認します。長さはGUIに表示された単位で入力します。

**Central / end layer thickness ratio** の新規既定値は **8.0** です。中央の最も厚い層と物理端の最も薄い層の厚み比で、隣接層同士の比ではありません。1は等分割です。保存済みの値は保持されます。分割数・比を変えた場合はメッシュ依存性を確認してください。

**Inspect source / list MagnetIDs** で対象磁石を確認できます。Material ID、MagnetID、軸方向segment IDは別の識別子です。

### Br±から外部Rを同定する {#identify-r-from-br-cases}

1. Model 3と **External R source → Identify from Br+ / Br− 2D solves** を選択します。
2. **Br perturbation [%]** と対象MagnetIDを確認します。初回は **Check epsilon / 2 sensitivity** で摂動量への依存も確認します。
3. **Apply settings** 後、**Run workflow — 2D / R / losses** を実行します。
4. Baseの準備、対象磁石ごとのBr±解析、R同定、PM損失の順に進みます。Baseは入力・source・SDKが一致する場合だけ再利用されます。

複数磁石では、対象MagnetIDを1つずつ独立に摂動します。M個の磁石なら通常2Mケース、半幅確認ありなら4Mケースの追加Transientが必要です。各sourceには必要に応じたStatic初期化も含まれます。

追加解析はAnalysis配下の **loss_postprocess/workflows/** に保存され、元の材料やBase入力を直接書き換えません。再利用では同定済みworkflowをロードし、異なる運転条件のRを無条件に流用しないでください。

## 4. Transient / Back EMFで実行する {#4-run-transient--back-emf-losses}

Model 1 / 2は、損失sourceを保存した通常解析のあとに実行します。

1. **Execution / source export** の **Use pyemsol loss processing when running this Transient**（Back EMFでは末尾がBack EMF）を有効にします。
2. 鉄損・PM損失を設定します。PM損失を有効にすると必要なPM source出力も有効になります。
3. **Automatically follow recommended cycle / saved steps (iron and PM)** を有効にし、周期・評価範囲を確認します。旧プロジェクトでは30点などの手動範囲が残っていないか確認します。
4. **Apply settings → プロジェクト保存 → 設定画面を閉じる → 通常のRun** の順に操作します。
5. 通常解析終了後、Loss postprocessingを開いて **Run loss jobs** を押します。

**Apply settingsは設定の反映だけ**で、計算を開始しません。**Run loss jobsは保存済みsourceの後処理**で、通常Transientを自動再実行しません。sourceがない／不足している場合は案内に従って通常解析を再実行します。Model 3の同定は前節のworkflowボタンから実行できます。

通常解析の直後に損失も実行したい場合は **Run selected loss jobs after the Transient solve** を有効にします。Back EMFも同様です。新規既定値は自動損失ジョブOFFです。

### 時間ステップと周期 {#steps-and-periods}

Transient / Back EMFの **Number of time steps** には、出力したいステップ数Nを入力します。中央差分では将来点が別に計算されます。

| 一周期90点の例 | 計算点数 | 保存点 | 損失平均 |
| --- | --- | --- | --- |
| 通常Transient / Back EMF、GUIでN=90 | 91 | 1～90 | 1～90 |
| バッチで90独立点＋実端点検査あり | 92 | 1～91 | 1～90 |

90という数自体が一周期を意味するわけではありません。時間刻み・回転数・極数から周期を確認します。4極、1500 rpmなら電気基本波は50 Hz、一周期は0.02 sです。PM波形が一電気周期で繰り返さない場合は、実際の繰返しに合う長いsource周期を使います。

### 反作用計算の収束と進捗 {#reaction-convergence}

**Reaction / convergence** の新規推奨初期値は、最小2周期、周期相対許容値1e-3、PM線形相対許容値1e-6、TP-EECなしです。保存済みの独自設定は自動上書きしません。

TP-EECは対応モデル・外部R条件で選択します。PM反作用ソルバの周期加速であり、通常2D Transientの設定とは別です。周期数、収束履歴、実行時間を確認してください。別の絶対許容値などを周期相対許容値と混同せず、条件変更後は損失・分布の変化も確認します。

## 5. dq analysis / torque vs currentでまとめて計算する {#5-dq-analysis--torque-vs-current-batches}

1. 親Analysisに電流配列・進角配列・回転数を設定します。dq analysisの位相は−90/0/90°です。
2. 右クリックで **Loss postprocessing…** を開きます。
3. **Common iron / PM settings…** で共通の損失条件を設定します。
4. **Independent samples per source period**、source周期、実端点検査を確認します。
5. **Rebuild case list / preview** で一覧を更新し、Use列で対象を選びます。
6. **Run selected cases — 2D / R / losses** を押します。点ごとの周期Transient、必要なR同定、損失を実行します。先に親の通常Runを実行する必要はありません。
7. 行を選び、**Open selected case / plots…** で詳細を開きます。

通常のdq・トルク・BM結果は保持し、損失用周期sourceを別に計算します。**Prepare 2D sources** はsource準備だけ、**Run losses from saved sources** は一致する完了sourceだけを使います。後者は不足sourceを新規計算しません。

## 6. 結果を見る・発熱データを取り出す {#6-inspect-results-and-heat-output}

単一ケースでは **Jobs / results** のジョブ行を選び、その後に対応する表示ボタンを使用します。

| 表示 | 確認する内容 |
| --- | --- |
| Full motor [W] | 周方向・軸方向の扱いを反映した全機換算値 |
| Calculated domain [W] | 実際に計算した領域の値。全機値と区別 |
| View average element losses | 出力された時間平均損失密度のコンター |
| Plot PM loss versus time | PM損失の時間波形 |
| View reaction convergence | 反作用の周期・収束履歴。失敗／取消ジョブも対象 |
| Elapsed | ジョブの計算時間 |

コンターは平行投影に対応し、XY方向では二次元図と同じ向きで確認できます。ビューの移動・拡大、Mesh edge表示切替を利用できます。鉄損コンターには対応する発熱密度／QVOL出力が必要です。未選択・未出力でボタンが無効でも、計算失敗とは限りません。

単一ケースの再実行では最新の損失結果一組へ更新します。バッチは履歴を分離し、最新サマリーへ過去の成功行を黙って代入しません。失敗・取消行を確認してください。

バッチの **loss_summary.json** にケース別鉄損・PM損失、状態、運転条件を保存します。密度はW/m³、積分損失はWです。全機換算倍率を損失密度へ再度掛けないでください。

eMachineSimへ渡す場合は発熱密度／QVOL出力を有効にし、対象の完了ジョブの結果フォルダを使います。運転条件・座標・体積・全機／計算領域を合わせて渡してください。eMachineSim側の写像・結合熱解析の受入は別工程です。

## 次の操作 {#next-steps}

- [周波数別損失モデルと効率マップ](./LossFrequencyMap.md)
- [Transient](./Transient.md) / [Back EMF](./BackEMF.md)
- [DQ Analysis](./dqAnalysis.md) / [Torque vs Current](./TorqueVsCurrent.md)

