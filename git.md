# Git常用命令记录



## 丢弃本地修改，重置到远端分支

1. git fetch 从远端拉取最新的更改，但不合并到当前分支。
2. git reset 重置当前分支到远端分支的状态。
3. 清理未跟踪的文件。

```
git fetch origin
git reset --hard origin/master
git clean -fdx

git fetch origin && git reset --hard origin/master && git clean -fdx
```

4. 强制推送（可选）：

   如果你之前推送了本地的一些更改到远端，并且现在想要用重置后的分支来覆盖它们，你需要使用 `--force` 选项来推送你的更改。

```
git push origin master --force
```

注意：强制推送会覆盖远端分支上的历史，所以请确保你知道你在做什么，并且其他人没有在你想要覆盖的远端分支上做工作。