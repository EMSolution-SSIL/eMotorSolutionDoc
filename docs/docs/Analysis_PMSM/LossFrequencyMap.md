---
sidebar_position: 8
title: 損失モデルと効率マップ（Next）
description: 周波数別損失計算、係数モデル作成、独立検証、後処理方式と合算G方式の使い方。
---

# 周波数別損失モデルと効率マップ

Efficiency Mapでは電流・進角・周波数ごとの鉄損・PM損失から係数モデルを作成し、選択したモデルを性能計算へ反映できます。

材料、PMの3モデル、円筒座標、結果表示は[鉄損・PM渦電流損](./LossPostprocessing.md)を参照してください。

:::info 二つの実行操作
**Run selected cases — 2D / R / losses** は、各条件のFEM sourceと損失を計算します。

**Calculate efficiency map** は、磁束・トルクのBMと選択した損失モデルから効率を計算します。損失ケースを計算しただけでは、そのモデルが効率計算へ自動で接続されるわけではありません。
:::

## 1. 磁束・トルクデータを準備する {#1-prepare-flux-and-torque-data}

Efficiency Mapの電流配列・進角配列、回転数、Sliding mesh propertiesを設定し、従来のAnalysisのRunと **Convert dq-axis and write em2bm.json** でBMを準備します。[通常のEfficiency Map操作](./Efficiency_Map.md)も参照してください。

BM作成と以下の周波数別損失source計算は別です。損失画面から選択ケースを実行するだけなら、親AnalysisのRunは必須ではありません。

## 2. 周波数と独立検証点を設定する {#2-enter-frequencies-and-validation-points}

右クリックで **Loss postprocessing…** を開き、**Common iron / PM settings…** で材料・モデル・座標を確認します。

| GUIの入力欄 | 小規模な設定例 | 意味 |
| --- | --- | --- |
| Coefficient-building frequencies [Hz] | 25, 50, 100 | 係数を作る周波数節点 |
| Independent validation frequencies [Hz] | 37.5, 75 | 係数作成には使わない周波数 |
| Independent samples per electrical period | 90 | 一電気周期の独立サンプル数 |
| Independent intermediate validation points | Add pointで50 Hz / 1 Arms / 10 deg | 電流・進角の中間点を個別に直接計算 |

「係数作成用／学習用」はFEM損失値を係数表へ組み立てるデータで、機械学習ではありません。「独立検証用」は係数作成に使わず、直接計算とモデル補間を比較するデータです。

両周波数欄では親Analysisの電流×進角の全組合せを計算し、中間点の表では指定した組合せだけを計算します。電流は相実効値、betaは電流進角、周波数は電気基本波です。

例えば電流 **[0, 2]**、進角 **[0, 20]** の4点で上記周波数と中間点1つを使うと、4×(3＋2)＋1＝21ケースです。Model 3のBr±同定では各ケースに追加解析も発生するため、最初は小規模な一覧で確認してください。

係数作成用周波数が空の場合はLoss evaluation speed、未指定ならAnalysis回転数を継承します。単一周波数だけで広い速度範囲の有効性を確認したことにはなりません。

## 3. 選択ケースを計算する {#3-calculate-selected-cases}

1. **Source / execution options** で周期・再利用・自動実行を確認します。初回は手動実行を使えます。
2. **Rebuild case list / preview** でケース数、役割、回転数を確認し、Use列で対象を選びます。
3. **Apply settings** 後、プロジェクトを保存します。
4. **Run selected cases — 2D / R / losses** を実行します。
5. State、Iron [W]、PM [W]、Samples / guard、Elapsed、Errorを確認します。
6. 行を選び、**Open selected case / plots…** でコンター・時間波形・収束履歴を確認します。

入力・source・SDKが一致する場合だけ再利用します。中断後は **Resume batch…**、保存結果の再読込みは **Refresh latest summary** を使います。

## 4. 係数を作成して検証する {#4-build-and-validate-coefficients}

直接計算が揃ったら、上側の設定欄にある **Build / validate coefficient model from latest direct run** を押します。見えない場合は設定欄をスクロールしてください。画面下部の実行ボタンとは別の場所です。

Analysis配下に次のファイルを保存します。

~~~text
loss_postprocess/frequency_runs/
  latest_batch.json
  latest_frequency_run.json
  latest_loss_model.json
  batches/<runID>/
    loss_summary.json
    frequency_sample_summary.json
    frequency_loss_model.json
    validation_report.json
    batch_manifest.json
~~~

**validation_report.json** で周波数だけでなく、中間電流・進角の誤差も確認します。ファイルが作成されたことと、精度基準合格は別です。不合格なら節点、時間分解能、メッシュ、解析条件を見直し、未検証領域へ外挿しないでください。

## 5. 効率計算にモデルを選択する {#5-select-a-model-for-efficiency}

Efficiency Mapのプロパティ内 **Efficiency Map → lossModel** を設定します。対応するems_motor_ntと補助Pythonモジュールが必要です。後処理／合算G接続にはv0.7.1対応基盤を使います。

1. **enabled** を有効にし、**source=frequency_file** を選びます。
2. **Select frequency model JSON...** で係数JSONを選びます。モデルのSHAが記録されます。
3. **components** は鉄損のみなら **["iron"]**、鉄損＋PMなら **["iron", "pm"]**。銅損はNT側で計算します。
4. モデルに合う **purpose** を指定します。D1の実験モデルは明示的に **experimental** を使います。
5. **application** で下表の方式を選びます。
6. BM種類、電圧・電流制限、速度範囲、モデルの周波数・電流・進角範囲を確認して保存します。
7. **Calculate efficiency map** を実行し、Performance MapのQuantityを選んで表示します。

| application | 動作 |
| --- | --- |
| **postprocess** | 選択された運転点へ損失を反映。新損失で電流・電圧を再探索しません |
| **combined_conductance** | 鉄損・PM損失を合算Gとして回路・探索へ反映。端子電流、銅損、制約・選択点も変わり得ます |

合算Gは平均磁束・トルク表のAVERAGE（type=0）／FULL_AVERAGE（type=1）が対象です。FULL、Ld/Lq、固定Id／固定Iqなどの未対応条件は選択不可または明示エラーで、別方式へ自動切替しません。

モデル未指定では従来のBM鉄損設定を維持します。鉄損を返すモデルは旧BM鉄損と二重加算しません。ただし後処理では旧鉄損を使った探索の影響は戻せません。純粋な後処理比較は、従来BMの **IronLoss=0** で探索し、選択した損失を後から適用する条件を使います。

## 6. 結果とモデル状態を確認する {#6-inspect-results-and-model-status}

効率だけでなく、BM参照電流と端子電流、銅損、鉄損、PM損失を分けて確認します。点別状態を出力するAPIでは **ok** に加え **converged、feasible、point_status** も確認します。ファイルAPIが返さない状態を、表示効率だけから推定しないでください。

モデル適用後の表示には結果JSON／Performance Mapを使います。後処理の従来CSVやLegacyLossには適用前の値が残る場合があります。方式、モデルID・SHA、BMのSHA、SDK版、条件を一緒に保存します。

次は共通の軸とカラースケールを使った機能説明用の例です。両図とも銅損を含みます。

![鉄損のみと鉄損＋PM損失の効率マップ比較](./img/loss_postprocessing/efficiency_maps_comparison.png)

D1の既存BMと25～100 Hzモデルを使用。750～3000 rpm、要求トルク0.1～3.5 N·m、4 Arms制限、後処理方式・MIN_CURRENT、従来BMのIronLoss=0による比較です。[比較図SVG](./img/loss_postprocessing/efficiency_maps_comparison.svg)。

![PM損失追加による効率低下](./img/loss_postprocessing/efficiency_decrease_due_to_PM.png)

効率同士の差で、単位はパーセントポイントです。[差分図SVG](./img/loss_postprocessing/efficiency_decrease_due_to_PM.svg)。

:::warning D1の例は実験用
今回の係数はdraft・独立検証不合格で、正式利用不可です。中間電流・進角で合計損失約19.27%、PM約113.94%の相対誤差が残り、1%基準未達です。図は機能説明用であり、実機性能や効果量の精度認定ではありません。

使用範囲は選択ファイルの軸で決まります。この例のファイルは25～100 Hzですが、同梱D1プリセットは50 Hz一層です。プリセットを他速度へ外挿せず、experimental表示とproduction_use_allowed=Falseを保持します。
:::

保存・再読込み後も、選択モデル、方式、条件、最新ケース結果と図を確認します。履歴や保存済み設定を削除してやり直す必要はありません。

