# Fork 二次开发与同步原项目更新流程

本文记录当前仓库作为 fork 项目时，如何同步原项目 `CookSleep/gpt_image_playground` 的更新，同时保留自己的二次开发内容。

## 仓库关系

- `origin`：自己的 GitHub 仓库，用来保存自己的代码和分支
- `upstream`：原项目仓库，用来拉取原作者更新

当前推荐关系：

```bash
origin   https://github.com/liwenxiang-bot/gpt_image_playground.git
upstream https://github.com/CookSleep/gpt_image_playground.git
```

查看当前 remote：

```bash
git remote -v
```

## 第一次配置 upstream

如果还没有 `upstream`，执行：

```bash
git remote add upstream https://github.com/CookSleep/gpt_image_playground.git
git fetch upstream
```

如果已经添加过，但地址不对：

```bash
git remote set-url upstream https://github.com/CookSleep/gpt_image_playground.git
git fetch upstream
```

## 推荐分支习惯

建议让 `main` 尽量保持接近原项目，用自己的开发分支做二次开发。

```bash
git checkout main
git fetch upstream
git merge upstream/main
git push origin main

git checkout -b my-dev
```

之后日常开发都在 `my-dev` 上提交：

```bash
git checkout my-dev
git add .
git commit -m "feat: 描述本次改动"
git push origin my-dev
```

## 同步原项目更新

当原项目有更新时，先更新本地 `main`：

```bash
git checkout main
git fetch upstream
git merge upstream/main
git push origin main
```

再把最新 `main` 合进自己的开发分支：

```bash
git checkout my-dev
git merge main
```

如果出现冲突，打开冲突文件手动处理，处理完成后：

```bash
git add .
git commit
```

## 合并自己的二次开发

当自己的功能开发稳定后，可以把开发分支合并回自己的 `main`：

```bash
git checkout main
git merge my-dev
git push origin main
```

也可以在 GitHub 上从 `my-dev` 向自己 fork 的 `main` 提 Pull Request，确认后再合并。

## 每次合并后的验证

项目使用 npm。合并原项目更新或解决冲突后，优先执行：

```bash
nvm use 22.22.1
npm install
npm run build
npm test
```

如果只是本地启动开发服务器：

```bash
nvm use 22.22.1
npm run dev
```

## 常见检查命令

查看当前分支和工作区状态：

```bash
git status --short --branch
```

查看最近提交：

```bash
git log --oneline --decorate -10
```

查看本地分支：

```bash
git branch
```

查看所有远程分支：

```bash
git branch -r
```

## 一句话记忆

`upstream` 拉原项目更新，`origin` 保存自己的代码；`main` 负责跟上原项目，`my-dev` 负责二次开发；原项目更新后先更新 `main`，再把 `main` 合进 `my-dev`。
