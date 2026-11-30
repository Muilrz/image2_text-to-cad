# 本地开发、安装与发布

当前工作目录就是源码仓库；直接在这里维护和推送 Git。ZIP 仅用于可选的文件传输或 GitHub Release 附件。不要只把 ZIP 当作仓库中唯一的源码文件上传。

## 目录分工

| 位置 | 用途 |
|---|---|
| 仓库根目录与 `plugins/text-to-cad-visual/` | 唯一维护的源码；根目录提供 `ming-cad-lab` 市场清单，内层目录是实际插件。 |
| `~/.codex/plugins/cache/ming-cad-lab/text-to-cad-visual/<版本>/` | Codex 管理、实际加载的安装副本；不是实时链接，不手改、不提交。 |
| `uv cache dir` 返回的目录 | `uvx` 管理的 CAD 引擎及依赖缓存，不是 Codex 插件安装目录。 |
| `dist/` | 本机构建的发布文件，Git 忽略；不从 ZIP 反向改源码。 |

本机开发用 `codex plugin marketplace list --json` 核对 `ming-cad-lab` 指向当前仓库。首次注册使用 `codex plugin marketplace add . --json`。源码改完后用 `codex plugin add text-to-cad-visual@ming-cad-lab --json` 刷新安装副本，再开新会话检查；不必先生成 ZIP。若同名市场已指向另一份仓库，确认来源后再切换，不手工覆盖安装目录。

## 更新一个插件版本

1. 在 `plugins/text-to-cad-visual/` 内同步 `plugin.json`、`.codex-plugin/plugin.json`、`.claude-plugin/plugin.json`、`.claude-plugin/marketplace.json`（顶层和插件条目）、`.cursor-plugin/plugin.json` 与 `gemini-extension.json` 的版本。同步 `tests/test_distribution.py` 的版本断言、文档中的当前版本和 `CHANGELOG.md`；历史版本记录保留原样。
2. 保持插件 ID `text-to-cad-visual@ming-cad-lab` 不变。`cadgen==0.7.24` 是当前引擎固定版本，只有专门升级引擎时才改 MCP 配置并另做兼容验收；插件升版不改这个数字。
3. 完成下方发布检查后，再从仓库根目录构建。使用明确版本的文件名；已分发的同名文件不得覆盖。正式发布时，以实际用于打包的 Git 提交记录版本和 SHA-256，便于日后复查。

```powershell
$version = (Get-Content -Raw ./plugins/text-to-cad-visual/.codex-plugin/plugin.json | ConvertFrom-Json).version
python scripts/package_for_github.py --layout plugin --output "dist/text-to-cad-visual-$version-plugin.zip"
```

这个命令生成给使用者的独立插件 ZIP。若还需要交付完整市场、源码和测试，可另用 `--layout source --output "dist/text-to-cad-visual-$version-source.zip"`。打包脚本输出 ZIP SHA-256，并在包内写入逐文件校验清单 `MANIFEST.sha256.json`。

## 许可证与署名

1. 保留根目录和插件目录中的原始 MIT LICENSE，包括 Thompson Labs LLC 的版权行及完整授权、免责文字。
2. README 说明这是衍生实验版，说明改进点、安装方式、行为边界和上游来源。
3. NOTICE 记录上游和本项目改动。NOTICE 是本项目添加的归属说明，并非 MIT 强制规定的文件名。
4. 新增贡献采用 MIT。可以用自己的实际姓名、组织名称或适当署名添加新增贡献的版权行；不要把上游版权行直接替换为自己的名字。
5. 插件 JSON 的 `author.name` 为 `Ming Liu`，开发者展示为 `earthtojake, Ming Liu`，项目地址为 `https://github.com/Muilrz/image2_text-to-cad`。独立 GUI 保留原作者后追加 Ming Liu。保留这些署名及上游许可证，不把上游网站当成本项目支持承诺。

参考：

- MIT 许可证原文：https://opensource.org/license/mit
- GitHub 本地代码上传文档：https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github

## 发布前确认

- Git 应只上传插件源码、测试和公开说明；本地目录仍可能保存被 `.gitignore` 排除的验证记录和临时文件。使用 `git status --short --ignored` 核对，勿使用 `git add -f` 加入本机文件。
- 检查 NOTICE 与元数据中的署名；本项目仓库为 `Muilrz/image2_text-to-cad`。
- 运行 `python -m unittest discover -s tests -v` 和 `python scripts/check_fork.py`。
- 检查两种打包布局：`python scripts/package_for_github.py --layout source --dry-run` 与 `python scripts/package_for_github.py --layout plugin --dry-run`。发布前按 README 的宿主验收清单区分实际客户端结果与配置检查。
- 如果加入后续测试图片或 CAD 样本，另行确认有公开分享这些资产的权限。

## 创建仓库并推送

预定公开仓库为 `https://github.com/Muilrz/image2_text-to-cad.git`。先用 `git remote -v` 检查实际推送目标；`origin` 也可能是本地工作副本，不能把它当作 GitHub 地址。如果尚未配置目标远程，先确认远程名与 URL，再设置并推送。

从**当前工作目录（仓库根目录）**执行，检查 `git rev-parse --show-toplevel` 指向这个新目录：

```powershell
git rev-parse --show-toplevel
git status --short --ignored
git remote -v
git diff --cached --stat
```

只暂存本次发布的源文件，检查暂存差异后提交，再推送到已核对的公开远程。若创建 GitHub Release，应把版本标签指向用于打包的提交，并附上 ZIP 与 SHA-256。不要在包含其他工作的父目录直接执行 `git add .`。

也可以在 GitHub 网页上传源码文件，但要确认 `.agents/`、`.codex-plugin/` 等以点开头的目录没有遗漏。

推送后检查 GitHub Actions 的 Windows/Linux 测试结果，并从 GitHub 地址做一次安装验收，之后再对外宣称远程安装通过。本地测试不能证明远程下载和安装成功。

## 分享给别人

### 直接分享独立插件 ZIP

把 `dist/text-to-cad-visual-<版本>-plugin.zip` 发给对方即可，不要附上本机源码、配置或安装缓存。对方解压并保留隐藏清单，进入解压得到的 `text-to-cad-visual/`（直接包含 `.codex-plugin/`、`.claude-plugin/` 和 `skills/`）。

Codex 安装：

```powershell
codex plugin marketplace add . --json
codex plugin add text-to-cad-visual@ming-cad-lab --json
```

Claude Code 临时试用：

```powershell
claude --plugin-dir .
```

保留解压目录作为本地市场来源，便于重新安装。首次启动 CAD 功能需要 `uvx` 和可下载 `cadgen` 的网络；这不是离线包。Codex 已从 `0.7.25` 独立 ZIP 实测安装通过；Claude Code 清单包含在包中，但尚未完成客户端端到端验收。

### 从 GitHub 或源码 ZIP 安装

仓库包含发布版本、且远程安装经验证后，Codex 使用者可以运行：

```powershell
codex plugin marketplace add Muilrz/image2_text-to-cad --json
codex plugin add text-to-cad-visual@ming-cad-lab --json
```

Claude Code 和 Cursor 也有仓库根目录市场清单。若通过源码 ZIP 分享，解压后在包含 `plugins/` 和 `.agents/plugins/marketplace.json` 的仓库根目录注册，不要把源码包根目录当成独立插件目录。其他宿主见 [安装说明](README.md#安装)。

这会使用仓库内的 marketplace 定义。原维护者的本机开发版已经注册了同名市场；更换本机市场来源之前，应明确选择保留本地开发源还是改为远程源。
