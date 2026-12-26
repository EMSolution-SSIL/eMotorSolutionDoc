---
sidebar_position: 4
title: DモデルのAPI解析
description: 電気学会の4極24スロットIPMSMを対象に、eMotorSolution APIでDXFからモデルを作成し、無負荷特性、負荷特性、損失、効率マップを評価した事例です。
---

# eMotorSolution APIで解析する電気学会Dモデル

電気学会が公開する4極24スロットのIPMSM「Dモデル」を対象に、DXFからのモデル作成、有限要素解析、数値集計、図表出力をeMotorSolution APIで実行しました。基本特性を公開値と照合したうえで、鉄損と永久磁石の渦電流損を含む効率マップまで作成しました。[電気学会のDモデル仕様とCADデータ](https://www2.iee.or.jp/~drm/PublicUseMotors/actualMotors/PMSM/Dmodel/detail.html)

## CADから解析モデルを作る

DXFから固定子のスロット、回転子の磁石とフラックスバリアを取り出し、巻線、50A350の鉄心材料、NdFeBの磁化を設定しました。巻線は三相Y結線、35ターン/コイル、相抵抗0.814 Ωです。2D解析は1極6スロットの機械角90°反周期セクターを使い、トルクと損失を全機に換算しました。

空隙は0.50 mmで、滑り境界を挟んで径方向に各3層、全体で6層です。基本計算の周方向は90°あたり60分割とし、無負荷解析では120分割の結果も比較しました。

![Dモデルの90度セクターメッシュと空隙の展開図](./dmodel-api-assets/mesh-airgap.png)

## 無負荷特性と負荷特性を確認する

| 解析 | APIで得られる結果 | Dモデルでの確認 |
|---|---|---|
| Back EMF | 無負荷の相・線間誘起電圧波形、相電圧のFFT、コギングトルク | 1,500 rpmで相電圧基波40.797 V peak。公開測定値41.133 V peakとの差は−0.82% |
| dq Analysis | dq軸鎖交磁束、電流ごとの見かけインダクタンス | 無負荷のd軸磁石鎖交磁束159.12 mWb。公開仕様156.8 mWb。3 Armsで負Id側のLd 10.20 mH、Lq 25.01 mH |
| Current vs Torque | 相電流・進角を変えたときの平均電磁トルク | 1,500 rpm・3 Armsで、評価した進角の最大は25°、1.8284 N·m。公開定格1.8 N·mとの差は約+1.6% |

相電圧の比較には電気1周期のFFTと片振幅を用いました。基波と3次は公開測定値に近く、9次は今回1.054 V peak、公開測定4.845 V peakでした。コギングトルクのピーク間差は、周方向60分割で0.1594 N·m、120分割で0.2314 N·mとなり、公開2D解析の約0.0792 N·mに対して振幅差が残りました。磁石とロータコアのクリアランスの形状・厚さは差を説明し得る要因で、寄与は未確認です。[電気学会のDモデル解析・測定結果](https://www2.iee.or.jp/~drm/PublicUseMotors/actualMotors/PMSM/Dmodel/results.html)

![相誘起電圧のFFTと公開測定値の比較](./dmodel-api-assets/phase-emf-fft.png)

トルクの進角掃引を、定格付近では10〜45°の5°刻みに細かくしました。計算の20°と25°の差は0.00025 N·mで、最大付近は平坦でした。公開測定でも評価された角度のうち25°で最大になっています。[基本特性の詳細、条件と比較CSV](https://github.com/EMSolution-SSIL/eMotorSolution_public/blob/v0.4.2/docs/dmodel/README.md)

![定格電流での進角トルク特性と公開値の比較](./dmodel-api-assets/torque-angle.png)

## 鉄損と永久磁石の渦電流損を効率マップに反映する

50 HzのFEMで相電流・進角を変え、トルク、鎖交磁束、固定子・回転子の鉄損と、反磁界を考慮しない永久磁石の渦電流損を求めました。3 Armsまでの49点に32点を追加し、5 Armsまでの基本格子を81点に拡張しました。ヒステリシス損には周波数の一次、渦電流損には二次の速度補正を適用し、独立FEMで照合しました。

Full AverageモデルでDCバス200 V、出力上限750 Wを設定し、要求トルクを満たす最小端子電流を探索しました。弱め界磁域では進角を細かく調べ、採用点のトルク・端子電流・電圧・損失を `MotorROM.evaluate_excitation` で照合しました。3,220運転点のうち、5 Armsでは2,314点で制約を満たしました。

| 指標 | 結果 |
|---|---|
| 5 Armsでの最高効率 | **94.96%**（3,200 rpm、1.10 N·m） |
| 同じ探索での最高回転数 | 3 Armsで5,100 rpm、5 Armsで**7,600 rpm**（0.10 N·m） |
| 7,000 rpmでの最大要求トルク | 5 Armsで0.40 N·m、2013年度報告書の図4.2を読み取ると約0.53 N·m |

![5 Armsの効率マップに3 Armsの上限と2013年度報告書の概算境界を重ねた図](./dmodel-api-assets/efficiency-5arms.png)

参照した「ビヘイビアモデル：報告書（2013年度）」の図4.2は、銅損と鉄損から効率を求めています。同一運転点で永久磁石の渦電流損を分母に足すと、その分だけ計算効率が下がります。今回の全採用点で、出力と他の損失を固定してPM渦電流損だけを除いたときの効率上昇は最大約0.010ポイントでした。この値はPM損単独の寄与で、図4.2との運転境界や効率分布には計算条件と制御探索の違いも関わります。

7,500 rpm・5 Arms・進角82.5°の直接FEMでは、電気1周期を60点から120点に増やすと、鉄損とPM渦電流損の合計が57.23 Wから59.72 Wに変わりました。マップの基本格子は60点でそろえており、高速側の効率にはこの時間分割への感度が残ります。

![銅損、固定子鉄損、回転子鉄損、永久磁石渦電流損の分布](./dmodel-api-assets/loss-components-5arms.png)

[5 Armsの全運転点と損失のCSV](./dmodel-api-assets/efficiency-points-5arms.csv)・[3 Arms・5 Arms・図4.2の運転境界比較CSV](./dmodel-api-assets/speed-boundary-comparison.csv)

## APIから実行・再照会する

基本特性ではモータ仕様と解析条件をJSONで渡し、計算結果を同じジョブIDで再照会しました。効率マップは製品APIで計算し、保存結果をMCP経由で再照会してPNG・CSVを照合しました。誘起電圧の表示や定格点の確認から、高速域の制約評価まで、離れた計算条件を同じモデルで比較できます。[Dモデルのセットアップと基本解析条件](https://github.com/EMSolution-SSIL/eMotorSolution_public/blob/v0.4.2/SETUP_D.md)・[MCPインターフェース](https://github.com/EMSolution-SSIL/eMotorSolution_public/tree/v0.4.2/mcp_servers/emotorsolution)
