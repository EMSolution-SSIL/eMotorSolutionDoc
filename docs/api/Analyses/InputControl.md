---
sidebar_position: 1
title: InputControl
---

# InputControl

The `MS_InputControl` class is a base class for all analysis types in the eMotorSolution API. It provides a common interface and shared functionality for managing analysis input data, including puring, serialization, the dictionary representation of the `pyemsol` input, etc.

## Methods
| Method | Description |
|--------|-------------|
| update() | Updates the input control based on the project data (e.g., materials, stator winding, rotor speed, etc.). |
| init_network() | Initializes the network settings for the analysis. It may vary based on the type of child class. |
| init_time_functions() | Initializes the time functions for the analysis. It may vary based on the type of child class. |
| save_json() | Saves the analysis data to a JSON file. |
| purge_all() | Purges all the data in the analysis, resetting it to its default state. |

## Attributes
| Attribute | Description |
|---|---|
| `name` | `str` The name of the analysis. |
| `directory` | `str` The directory where the analysis data is saved. :warning: *read-only* |
| `path` | `str` The file path to the analysis JSON file. :warning: *read-only* |
| `input_control` | `dict` The dictionary representation of the `pyemsol` input for the analysis. |

## Analysisごとのモデル条件の保持（Next）

`update()` を明示的に呼び出すと、現在のプロジェクト条件をそのAnalysisへ取り込み入力を再生成します。以降のプロジェクト変更・Validate・Runでは既存条件を保持します。`analysis.project_data` は保持したモデルを返し、project JSONの任意フィールド `project_settings` に保存されます。解析用メッシュも保持します。操作は[素線解析とケース比較](../../docs/Stator/WindingStrandAnalysis)、APIの詳細は[設定保持](../Stator/winding-strand-analysis#saved-analysis-model-settings)を参照してください。
