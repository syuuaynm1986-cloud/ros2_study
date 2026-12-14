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
