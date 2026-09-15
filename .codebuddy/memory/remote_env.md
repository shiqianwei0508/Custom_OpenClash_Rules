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

## 本地规则生成（派生 yaml/mrs）操作方式

### 改哪些源文件后必须重跑生成

派生文件只由 `py/generate_rules.py` 从下列「源 `.list`」生成（脚本默认 `--root` 为仓库根，只读这些 `.list`，不读 `.ini`）。
**只要改了下面任一文件，就必须重跑生成命令**，否则 `yaml/mrs` 与源不一致：

| 源文件（改了它） | 必须重生成的派生文件 |
| --- | --- |
| `rule/Custom_Direct.list` | `Custom_Direct_Domain.yaml`+`.mrs`、`Custom_Direct_IP.yaml`+`.mrs`、`Custom_Direct_Classical.yaml`、`Custom_Direct_Classical_IP.yaml`、`Custom_Direct_Classical_Port.yaml` |
| `rule/Custom_Proxy.list` | `Custom_Proxy_Domain.yaml`+`.mrs`、`Custom_Proxy_IP.yaml`+`.mrs`、`Custom_Proxy_Classical.yaml`、`Custom_Proxy_Classical_IP.yaml` |
| `rule/Steam_CDN.list` | `Steam_CDN_Domain.yaml`+`.mrs`、`Steam_CDN_IP.yaml`+`.mrs`、`Steam_CDN_Classical.yaml`、`Steam_CDN_Classical_IP.yaml` |
| `rule/Encrypted_DNS.list` | `Encrypted_DNS_Domain.yaml`+`.mrs`、`Encrypted_DNS_IP.yaml`+`.mrs`、`Encrypted_DNS_Classical.yaml`、`Encrypted_DNS_Classical_IP.yaml` |
| `rule/Game_Download_CDN.list` | `Game_Download_CDN_Domain.yaml`+`.mrs`、`Game_Download_CDN_IP.yaml`+`.mrs`、`Game_Download_CDN_Classical.yaml`、`Game_Download_CDN_Classical_IP.yaml` |
| `rule/game_rule/**/*.list`（任一游戏规则） | 该游戏 `{stem}_Domain.yaml`+`.mrs`、`{stem}_IP.yaml`+`.mrs`、`{stem}_Classical.yaml`、`{stem}_Classical_IP.yaml` |
| `py/generate_rules.py`（生成逻辑本身） | 全部派生文件（逻辑变了，所有输出都要重算） |

说明：
- 只有 `Domain` / `IP` 两种 YAML 会再编译成 `.mrs`；`Classical*` / `Classical_Port` 只有 YAML，没有 MRS。
- 在 `rule/game_rule/` 下**新增**一个 `.list`：脚本用 `rglob("*.list")` 自动发现，会生成对应新派生文件；
  **删除**一个 `.list`：脚本的孤儿清理（`remove_orphan_outputs`）会自动删掉其对应派生文件。
- 改 `cfg/Custom_Clash*.ini` 或 `py/generate_stash_configs.py` 也会触发 CI，但它们只影响 Stash 模板
  （`cfg/Custom_Stash*.ini`），**不影响** `generate_rules.py` 产出的 `rule/*.yaml|*.mrs`。

- 派生规则由 `py/generate_rules.py` 生成，依赖 Mihomo 二进制做格式转换/校验。
- 本机 Mihomo 二进制位于 `/tmp/mihomo`，版本：`Mihomo Meta v1.19.18 linux amd64`（go1.25.5，2025-12-21 构建）。
  - 注：`/tmp/mihomo` 在系统 `/tmp` 下，非项目目录；这是既有的外部依赖，不在项目内新建/删除，遵守文件操作约束。
- 本地手动生成（历史实操记录，2026-09-15 前后）：
  ```bash
  python3 py/generate_rules.py --mihomo /tmp/mihomo
  python3 py/generate_rules.py --check --mihomo /tmp/mihomo
  ```
- 注意：`python3` 直接用的是系统 Python（/usr/bin/python3，3.10.12），**未走项目根目录 venv**；
  若改用 venv，应写为 `./venv/bin/python py/generate_rules.py --mihomo /tmp/mihomo`。
  该脚本依赖 mihomo 二进制而非额外 pip 包，venv 内无需特别安装依赖即可运行（前提是 mihomo 路径正确）。
- 对应的 GitHub Action 为 `.github/workflows/auto-generate-rules.yml`，push 到 main 且改动 `.list` 时自动以
  `chore(rules): auto generate derived rule files` 消息提交派生产物（仅覆盖 `rule/*.yaml|*.mrs`、`cfg/Custom_Stash*.ini`）。

## 文件操作约束（开发/测试过程必须遵守）

- **严禁**在项目目录 `/root/source/Custom_OpenClash_Rules` 之外写入或删除任何文件。
- 所有临时脚本、构建产物、测试文件等只能创建在项目目录内。
- 清理时仅可删除项目目录内自己创建的临时文件，不得触碰 `.git`、`.codebuddy` 等目录。
