# パラメータ

## 概念（INCA との対応）
| ROS 2 | INCA |
|---|---|
| パラメータ | キャリブレーション値 |
| `ros2 param set` | オンラインキャリブレーション |
| `ros2 param describe` | A2L の型・上下限 |
| `ros2 param dump` → YAML | データセット保存 |
| `--ros-args --params-file <yaml>` | データセットを読み込んで起動 |

- トピック = 刻々と変わる状態 / パラメータ = 振る舞いを決める設定（たまに変える）

## コマンド
| コマンド | 用途 |
|---|---|
| `ros2 param list` | 一覧 |
| `ros2 param get <node> <name>` | 値を読む |
| `ros2 param describe <node> <name>` | 型・範囲 |
| `ros2 param set <node> <name> <value>` | 動作中に変更 |
| `ros2 param dump <node> > file.yaml` | 保存 |
| `ros2 param load <node> file.yaml` | 動作中のノードに読み込み |
| `ros2 run <pkg> <exe> --ros-args --params-file file.yaml` | 起動時に読み込み |

## 学んだこと（確認問題より）
- 範囲外の set は失敗し、値は維持される。範囲チェックはノード側の宣言による（自作時は宣言する側）
- set した値はメモリ上だけ。再起動でデフォルトに戻る → 残すなら dump して params-file
- 最高速度の上限 = パラメータ（Nav2 の max_vel_x 等）、今の速度 = トピック（/odom 等）
