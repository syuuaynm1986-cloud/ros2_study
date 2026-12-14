# Git 基本メモ

## 全体の流れ
作業フォルダ --git add--> ステージ --git commit--> ローカル履歴 --git push--> GitHub

- commit = セーブポイント。「何をしたか」を一言でメッセージに書く
- push = ローカルの履歴を GitHub に送る（バックアップ・公開）

## よく使うコマンド
| コマンド | 意味 |
|---|---|
| `git status` | 今の状態を確認（赤=未ステージ、緑=ステージ済み） |
| `git diff` | まだ add していない変更の中身を確認 |
| `git add .` | フォルダ内の変更をすべてステージに乗せる |
| `git commit -m "メッセージ"` | ステージの内容を記録 |
| `git log --oneline` | 履歴を1行ずつ表示 |
| `git push` | GitHub に送る（初回は `git push -u origin main`） |

## 初期設定（1回だけ）
- `git config --global user.name / user.email / init.defaultBranch main / core.editor nano`
- `git config --global --list` で確認

## SSH 鍵
- 公開鍵 `~/.ssh/id_ed25519.pub` = 錠前。GitHub に登録する
- 秘密鍵 `~/.ssh/id_ed25519` = 鍵。絶対に人に見せない
- `cat ~/.ssh/id_ed25519.pub | clip.exe` で Windows のクリップボードにコピーできる
- `ssh -T git@github.com` で接続確認

## .gitignore
- Git で管理しないものを書く。ROS 2 では colcon が作る build/ install/ log/ を除外
