# demo-test

我的第一个 GitHub 仓库 —— 用来跑通「提交 → 改坏 → 回滚」的完整流程。

## 练习清单

- [x] 注册 GitHub 账号
- [x] 建一个 Public 仓库
- [ ] 在线改这一行，提交一次
- [ ] 打开 commit 历史，看每次改了什么
- [ ] 故意改坏一句，然后用 Revert 回滚
- [ ] 装 Git，clone 到本地，再 push 一次

## 三个必须搞懂的概念

| 概念 | 是什么 | 打个比方 |
|---|---|---|
| Repository 仓库 | 一个项目文件夹，带完整修改历史 | 带"历史版本"的文件夹 |
| Commit 提交 | 一次存档，附一句说明 | 游戏存档点 |
| Branch / PR | 分支上改，改好了请人审核合入 | 草稿纸 → 誊到正式本 |

## 命令速查

```bash
git config --global user.name  "你的用户名"
git config --global user.email "注册邮箱"

git clone https://github.com/qq7721781/demo-test.git
cd demo-test

git add .
git commit -m "说明这次改了什么"
git push

git status
git log --oneline
