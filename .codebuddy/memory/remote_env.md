# 远程仓库环境与文件操作约束

## 远程仓库环境

- 本地路径：`/root/source/Custom_OpenClash_Rules`
- 远程 origin：`git@github.com:shiqianwei0508/Custom_OpenClash_Rules.git`（SSH / GitHub）
- 默认分支：`main`，与 `origin/main` 同步
- 当前归属 fork：`shiqianwei0508`
- 早前历史来自上游：`Aethersailor/Custom_OpenClash_Rules`

## 远程机器系统环境（部署/运行机）

- 系统：Ubuntu 22.04.5 LTS（jammy），内核 `5.15.0-151-generic x86_64`
- 主机名：`deployTest`
- Docker：`23.0.1`（build a5ee5b1）
- Docker Compose：`v5.1.4`
- Python：`3.10.12`（系统自带，`/usr/bin/python3`）
- pip：`pip 22.0.2`（来自 `/usr/lib/python3/dist-packages`，python 3.10）
- Node：`v5.12.0`
- Git：`2.34.1`
- 备注：系统缺 `python3.10-venv` apt 包（`python3 -m venv` 会失败），但已安装 `virtualenv` 20.25.0（PyPI）。

## Python 虚拟环境约定

- 执行 Python 脚本必须使用项目根目录的 `venv` 环境：`/root/source/Custom_OpenClash_Rules/venv`
- 若不存在则创建；因系统 `python3-venv` 不可用，使用 `python3 -m virtualenv venv` 创建（依赖已装的 `virtualenv` 20.25.0）
- `venv/` 已在 `.gitignore` 中排除，不纳入版本控制
- 运行方式：`./venv/bin/python script.py` 或先 `source venv/bin/activate`

## 文件操作约束（开发/测试过程必须遵守）

- **严禁**在项目目录 `/root/source/Custom_OpenClash_Rules` 之外写入或删除任何文件。
- 所有临时脚本、构建产物、测试文件等只能创建在项目目录内。
- 清理时仅可删除项目目录内自己创建的临时文件，不得触碰 `.git`、`.codebuddy` 等目录。
