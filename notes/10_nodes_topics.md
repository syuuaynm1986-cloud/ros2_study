# ノードとトピック

## 概念（CAN との対応）
| ROS 2 | CAN |
|---|---|
| ノード | ECU |
| トピック | メッセージID |
| メッセージ型 | DBC の信号定義 |
| publish / subscribe | 送信 / 受信 |
| ros2 topic echo | トレース表示 |
- 送信側は受信側を知らなくてよい（誰も受け取っていなくても送り続ける）

## コマンド
| コマンド | 用途 |
|---|---|
| `ros2 node list` / `ros2 node info <node>` | ノード一覧 / 送受信トピック・サービス等 |
| `ros2 topic list -t` | トピック一覧（型付き） |
| `ros2 topic info <topic> -v` | 送受信しているノード名まで表示 |
| `ros2 interface show <型>` | メッセージ定義を表示 |
| `ros2 topic echo <topic>` | 中身を表示 |
| `ros2 topic hz <topic>` | 送信周期を測る |
| `ros2 topic pub --rate N / --once <topic> <型> "<値>"` | 手でメッセージを送る |

## turtlesim の通信
teleop_key --(/turtle1/cmd_vel: Twist=速度)--> turtlesim --(/turtle1/pose: Pose=位置 x,y,theta)--> 誰でも

## 学んだこと（確認問題より）
- /turtle1/pose を出しているのは turtlesim 自身。teleop が出すのは cmd_vel
- Twist は「速度」であって座標ではない。周期を上げても速くはならない
- turtlesim は cmd_vel が約1秒途切れると止まる → 周期送信は途切れへの強さ・応答性のため（実車制御と同じ考え方）
- --once は1回分の速度指令で約1秒動いて停止
- 「命令は速度、結果は位置」
