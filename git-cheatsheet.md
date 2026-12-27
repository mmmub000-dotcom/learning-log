# Git Cheatsheet

## 基本概念
- Git = 给文件夹拍照存档的工具，每一张照片叫一次 commit
- repo（仓库）= 被 Git 管理的文件夹，历史都存在隐藏的 .git 文件夹里（别动它）

## 三个区域
工作区 → `git add` → 暂存区 → `git commit` → 仓库
- 工作区：正在改的文件
- 暂存区：准备拍进这次照片的改动
- 仓库：存好的历史
- 分两步的好处：可以只挑一部分改动放进这次 commit

## git status 怎么看
| 显示 | 意思 |
|---|---|
| 红色 Untracked files | 新文件，Git 从来没管过 |
| 红色 Changes not staged for commit | 管着的文件被改了，还没 add |
| 绿色 Changes to be committed | 已经 add，等着 commit |
| nothing to commit, working tree clean | 全部存好了 |

## 常用命令
| 命令 | 作用 |
|---|---|
| `git init` | 让当前文件夹开始被 Git 管理 |
| `git status` | 看现在的状态（不确定的时候先跑它） |
| `git add 文件` | 放进暂存区 |
| `git commit -m "说明"` | 拍照存档 |
| `git log` | 看所有 commit，最新的在最上面（q 退出） |
| `git log --oneline` | 精简版，每个 commit 一行 |
| `git diff` | 看还没 add 的改动 |
| `git diff --staged` | 看已经 add 的改动 |

⚠️ 已经 add 的改动，git diff 什么都不显示，要用 --staged
⚠️ 顺序：改文件 → 保存 → add → commit。没保存就 add 等于白 add

## .gitignore
- 写在里面的文件，Git 会忽略
- 一行一个，`*` 是通配符：`*.log` = 所有 .log 文件
- 原则：自己写的存，电脑生成的不存
- 该忽略的：密码 / token / 密钥、编译产物（a.out、hello）、.DS_Store、大数据文件
- .gitignore 本身要 commit

## 好习惯
- commit 之前先 `git diff` 看一眼
- commit 说明要具体：❌ "update"，✅ "Add processes section to cheatsheet"

## 分支 branch
- branch = 平行的时间线，在上面随便试，main 不受影响
- 每做一个新功能就开一个分支，做完合并回 main

| 命令 | 作用 |
|---|---|
| `git branch` | 列出分支，* = 现在所在的分支 |
| `git switch -c 名字` | 新建分支并切过去 |
| `git switch 名字` | 切换分支 |
| `git merge 名字` | 把那个分支合并进**当前**分支 |
| `git branch -d 名字` | 删除已经合并的分支 |

⚠️ 合并方向：先切到接收改动的分支（main），再 merge 提供改动的分支
⚠️ merge 之前先 `git branch` 确认自己在哪；在同一个分支上 merge 自己 → Already up to date

## 冲突 conflict
- 两个分支改了同一行，Git 不知道听谁的，就要你自己决定
- 文件里会出现：
```
  <<<<<<< HEAD        ← 当前分支的版本
  =======
  >>>>>>> 分支名      ← 要合并进来的版本
```

解决三步：
1. 打开文件，找到 <<<<<<< 标记（VS Code 会标颜色，有 Accept 按钮）
2. 决定最终内容，删掉所有标记，保存
3. `git add 文件` → `git commit`

- `git status` 显示 both modified = 正在冲突
- `git merge --abort`：放弃这次合并，回到合并之前

## 本地和远程
- 一个 repo 有两份：电脑上（local）和 GitHub 上（remote，名字叫 origin）
- 两份不会自动同步，要手动 push / pull

| 命令 | 方向 | 作用 |
|---|---|---|
| `git clone 地址` | GitHub → 电脑 | 第一次下载整个 repo（只用一次） |
| `git push` | 电脑 → GitHub | 上传本地的新 commit |
| `git pull` | GitHub → 电脑 | 下载 GitHub 上的新 commit 并合并 |
| `git remote -v` | | 查看连的是哪个远程地址 |

- push 被拒绝，显示 rejected ... fetch first → GitHub 上有本地没有的 commit → 先 `git pull` 再 `git push`
- pull 时两边改了同一行 → 冲突，按三步口诀解决
- ✅ 好习惯：每次开始干活之前，先 `git pull`
