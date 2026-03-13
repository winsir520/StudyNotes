# PANDAS 数据分析学习笔记

## 运行环境
- Python + VS Code  
- 在文件夹中新建一个 `.py` 文件来管理代码  
- 完成后在终端或 PowerShell 中运行

---

## PowerShell 介绍
PowerShell 是微软的 **命令行界面（CLI）**，用来非可视化操作文件和运行程序。

### 查看与新建

| 功能 | 命令 | 说明 |
|---|---|---|
| 查看当前目录文件 | `dir` 或 `ls` | 显示文件和文件夹 |
| 查看当前路径 | `pwd` | 打印当前目录 |
| 返回上一级目录 | `cd ..` | 切换到上一级目录 |
| 新建文件夹 | `mkdir 文件夹名` | 例如 `mkdir DATA` |
| 删除文件夹 | `rmdir 文件夹名` | 删除空文件夹 |
| 新建文件 | `ni 文件名.后缀` | 例如 `ni test.txt` |
| 删除文件 | `del 文件名` | 例如 `del test.txt` |

---

### 复制、移动、重命名

| 功能 | 命令 | 示例 |
|---|---|---|
| 复制文件 | `copy <源> <目标>` | `copy name.csv H:\DataAnalysis\world` |
| 移动文件 | `move <源> <目标>` | `move name.csv test1` |
| 重命名文件/文件夹 | `Rename-Item <旧名> <新名>` | `Rename-Item test1 name.csv` |

> ⭐ 注意：`Rename-Item` 是 PowerShell 的标准命令，`rename` 有时在新版本 PowerShell 中不可用。

---

### 程序运行与环境管理

| 功能 | 命令 | 示例 |
|---|---|---|
| 运行 Python 文件 | `python 文件名.py` | `python gdp_analysis.py` |
| 安装 Python 库 | `pip install 库名` | `pip install pandas` |
| 查看 Python/Git 版本 | `python --version` / `pip --version` / `git --version` |  |
| 查看 Python 库版本 | `pip show pandas` |  |
| 查看多层文件夹结构 | `ls -d -ad` | 显示所有子文件夹 |
| 读取文件内容 | `type 文件名` | 只能读取 txt、md、csv、py、bat、ps1、json、ini、yml |
| 清空屏幕 | `cls` |  |
| 查看目录结构 | `tree` | 默认只显示文件夹 |
| 显示所有文件 | `tree /F` | 显示目录及文件 |
| 分页显示 | `| more` | 例如 `tree H:\DataAnalysis /F | more` |

> 分页操作：空格翻页，回车逐行，Ctrl + C 退出

---

## Git 相关

| 功能 | 命令 | 说明 |
|---|---|---|
| 查看当前状态 | `git status` | 查看修改、未暂存、已暂存文件 |
| 暂存文件 | `git add <文件>` | 将文件放入暂存区 |
| 提交到本地仓库 | `git commit -m "备注"` | 例如 `git commit -m "更新 GDP 数据"` |
| 推送到远程仓库 | `git push` |  |
| 拉取远程仓库更新 | `git pull` |  |
| 查看分支 | `git branch` |  |
| 切换分支 | `git checkout <分支名>` | 注意：不是 `git change` |
| 合并分支 | `git merge <分支名>` |  |

> ⭐ 小提示：
> - 提交前一定要 `git add` 才能 commit  
> - PowerShell 的命令区分大小写不严格，但 Git 命令区分大小写敏感文件名