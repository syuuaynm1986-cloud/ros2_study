# 環境構築メモ

## WSL2 + Ubuntu 24.04
- PowerShell(管理者): `wsl --install -d Ubuntu-24.04`
- 確認: `wsl -l -v` → VERSION 2
- 作業は Linux 側の ~ で行う（/mnt/c は遅い）

## Git
- git 2.43.0 はプリインストール済み
- user.name / user.email（noreply）/ init.defaultBranch main / core.editor nano を設定

## GitHub SSH
- `ssh-keygen -t ed25519 -C "<noreplyアドレス>"`
- 公開鍵を GitHub の SSH and GPG keys に登録
- `ssh -T git@github.com` で接続確認

## GitHub アカウント
- Settings → Emails で「Keep my email addresses private」を有効化
- 表示される noreply アドレスを git の user.email に設定（公開リポジトリでメールアドレスを晒さないため）

## リポジトリ作成と初回 push（2026-12-14）
- GitHub で空の ros2_study リポジトリを作成（README などのチェックは外す）
- `mkdir -p ~/ros2_study/notes && cd ~/ros2_study && git init`
- README.md / .gitignore（build/ install/ log/）/ notes/00_setup.md を作成
- `git add .` → `git commit -m "..."` → `git remote add origin git@github.com:<user>/ros2_study.git` → `git push -u origin main`
