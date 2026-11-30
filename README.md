# text-to-cad Visual

基于 **earthtojake/text-to-cad 0.7.24** 的独立实验性衍生插件，在图像重建之前增加 Visual Inspector，并把标准 CAD Visual Spec 交回原主会话。

本项目由本地改造版本整理而来，不是上游官方发布，也不代表上游对这些改动的认可。上游项目：https://github.com/earthtojake/text-to-cad 。

## 改进与流程

```text
原始用户需求 + 原始参考图片
          │
          ├── 当前 Agent 识图（Codex 可选隔离预检）
          │                    ↓
          │            标准 CAD Visual Spec
          │                    │
          └────────────────────┘
                               ↓
           当前主会话：需求 + 原图 + Spec
                               ↓
              原有 CAD 建模、验证与导出流程
                               ↓
                              CAD
```

- 预检重点：主表面、表面过渡、轮廓曲线、截面变化，以及容易遗漏的浅凸/浅凹、渐变和扭转。
- 以 P0/P1/UNKNOWN 分组，保留置信度、视图、视觉依据和建模影响。
- 主会话保留原始需求和原图；Spec 是补充证据，P0 不自动高于原图。
- JSON 经本地校验后生成 Markdown，记录图片与需求哈希、执行模式和 run ID。
- 主会话可以直接识图，不需要 Codex CLI 或额外模型账号；如果使用 Codex 隔离预检，则单独记录执行模式。
- 继承上游 CAD、工程图、DFM/DfAM、零件查找、切片及机器人描述等 skills。CAD 运行时继续固定为 cadgen 0.7.24。

图片预检位于 `plugins/text-to-cad-visual/skills/image-cad-preflight/`。插件版本为 0.7.25，CAD 运行时仍固定为 `cadgen==0.7.24`。

## 安装

需要 Python 3.10+、uv/uvx 和能查看参考图的 Agent。Python 仅用于校验视觉规格和记录来源；首次 CAD 启动需要联网取得固定版本的运行时。Windows 上没有 `python` 时可尝试 `py -3`，macOS/Linux 可用 `python3`。

```powershell
python scripts/doctor.py
```

`doctor.py` 默认不检查 Codex，也不联网、不运行模型或下载 CAD 引擎。选用 Codex 隔离预检时，运行 `python scripts/doctor.py --host codex --isolated-codex`，另外确认 `codex login status`。不要在同一宿主重复安装完整插件和独立 skills。

### Codex

```powershell
codex plugin marketplace add . --json
codex plugin add text-to-cad-visual@ming-cad-lab --json
```

仓库包含适配改动并已推送后，也可用 GitHub 源替代本地的 `.`：

```powershell
codex plugin marketplace add Muilrz/image2_text-to-cad --json
codex plugin add text-to-cad-visual@ming-cad-lab --json
```

用 `codex plugin marketplace list --json` 确认 `ming-cad-lab` 指向正在维护的仓库根目录，而不是另一份 Git 副本。如果仍指向旧副本，先取消注册旧的同名市场，再从当前仓库注册；不需要删除插件缓存目录。选择 **text-to-cad Visual (experimental)**，即可使用 Codex 定制 Viewer。

### Claude Code

在源码仓库根目录执行：

```sh
claude plugin marketplace add .
claude plugin install text-to-cad-visual@ming-cad-lab
```

单次测试也可用 `claude --plugin-dir ./plugins/text-to-cad-visual`，无需改用户市场配置。远程源码更新后，市场地址也可以填写 `Muilrz/image2_text-to-cad`。

### Cursor、Gemini CLI、Grok Build

- **Cursor**：团队市场可导入本 Git 仓库，读取根目录 `.cursor-plugin/marketplace.json`。本地方式是把整个 `plugins/text-to-cad-visual` 目录放到 `~/.cursor/plugins/local/` 下，再重启 Cursor；保留隐藏清单和目录结构。
- **Gemini CLI**：在仓库根目录运行 `gemini extensions install ./plugins/text-to-cad-visual`，再启动新会话。路径要指向有 `gemini-extension.json` 的目录，不能指向仓库根目录。
- **Grok Build**：可试用 `grok --plugin-dir ./plugins/text-to-cad-visual`，沿用上游兼容的 Claude 插件清单。这是候选安装路径，尚未在 Grok 客户端实测。

若使用发布包，解压 `--layout plugin` 生成的 ZIP 后，使用解压出来的 `text-to-cad-visual/` 替代上述插件目录。

### 其他 Agent（Skills + MCP）

在支持 Agent Skills 的宿主中运行 `npx skills add ./plugins/text-to-cad-visual`，或把其中需要的 skill 目录完整复制到宿主的 skills 路径（图片建模至少要 `cad` 和 `image-cad-preflight`）。若宿主还支持本地 stdio MCP，把插件目录内 `mcp.json` 的 `mcpServers.cad_visual` 按宿主格式注册；不识别 `type` 时只复制 `command`、`args` 和 `env`。没有 MCP 卡片支持时，使用 `cadgen viewer` 打开本地浏览器 Viewer，不影响建模和导出。只有 MCP、不能读取 skills 或图片的宿主，仅具备对应的 CAD 工具，不能宣称支持完整图片重建流程。

### 使用与验收

新会话可这样开始：“用 `text-to-cad-visual` 先检查这两张参考图，生成 CAD Visual Spec，再按原图和 Spec 建模，注明预检模式。”检查宿主能加载 `cad` 和 `image-cad-preflight`、看到参考图、生成同一 run ID 的两份 Spec，并能构建、查看一个 CAD 样件。若启用了 MCP，还要检查 `cad_visual` 和 `cad_show` 是否可用。

原版插件 ID 是 `text-to-cad@earthtojake`；本项目插件 ID 是 `text-to-cad-visual@ming-cad-lab`，MCP 服务键为 `cad_visual`。可保留原版分别进行对比；每次明确选择所用插件。

## 输出与边界

输出保存在当前 CAD 项目的 `.cad_context/`，不写入插件目录：

```text
request.txt       原始需求
visual_spec.md    主会话读取的 Spec
visual_spec.json  来源记录与 inspection 对象
```

- `isolated-child`：由独立 `codex exec` 子会话完成。
- `main-session`：由当前宿主检查，使用 `--from-json` 校验；不需要 Codex，也不宣称有隔离分析。

临时目录减少项目上下文干扰，不保证移除全局配置。子会话默认使用 Codex CLI 配置，不能据此保证与主会话 UI 的模型选择完全相同。单图无法确定的隐藏几何、精确尺寸和半径仍然属于未知或明确标注的假设。

预检路由通过 skill 指令实现；不是应用层强制钩子。未使用图像重建时不要求额外预检。

## 独立 GUI

`plugins/text-to-cad-visual/gui/` 保存基于 cadgen 0.7.24 的独立 GUI 文件。
Codex 使用实验版配置中的插件相对工作目录和 `CADGEN_MCP_APP_DIR=gui`
加载它，原版插件和共享 cadgen 缓存保持不变。界面作者显示追加 `, Ming Liu`，
GitHub 菜单与反馈入口指向本项目；引擎版本信息不变。

更改仅在同步安装缓存并重新启动 MCP 服务后生效。仅修改工作目录不会让当前已打开的界面热更新。
重建命令与来源哈希见 `gui/README.md`。当前为 Codex 集成界面配置，独立浏览器 Viewer 与其他宿主的界面未修改。

## 验证与对比

```powershell
python -m unittest discover -s tests -v
python scripts/check_fork.py
```

程序测试覆盖来源追踪、输出校验、多视图、输入保护、降级标记、失败与超时。子会话成功路径使用模拟结果，不能作为识图质量基准。原维护者报告在本地实验中获得了较好效果，目前未提供可公开复现的量化数据集。

进行 A/B 对比时，新开独立会话，固定原始需求、参考图片、模型设置和输出要求，分别选择原版与实验版。不要把实验版 Spec 带入原版会话。记录模板见 `AB_TEST_TEMPLATE.md`。

## 开发与发布

只在选定的开发工作副本修改源码；其 Git 根目录应包含 `plugins/` 和市场清单，而不是包含其他项目的父目录。Codex 的本地市场是安装来源，`~/.codex/plugins/cache/` 是 Codex 管理的安装副本。修改后通过市场刷新安装副本，再用新会话验证；不手动覆盖缓存，也不需要先打 ZIP。

日常开发只需要刷新本地安装；发给朋友，使用 `dist/` 中按版本命名的独立插件 ZIP；要交付完整仓库，再使用源码 ZIP。插件版本和 `cadgen` 引擎版本分别管理。具体目录、版本更新清单、打包命令以及 ZIP 解压后的安装方法，见 [PUBLISHING.md](PUBLISHING.md)。

GitHub Actions 会在 Windows 和 Linux、Python 3.10 和 3.12 上运行程序测试及来源检查；CI 不运行需要个人登录的真实模型推理或完整 CAD 引擎。首次推送后需查看这些检查的实际结果。

本机验证记录和临时文件由 `.gitignore` 排除。运行 `python scripts/check_fork.py` 可检查衍生范围；存在本机 baseline 时会额外核验原版文件。

## 目录

```text
.agents/plugins/marketplace.json
plugins/text-to-cad-visual/
  .codex-plugin/plugin.json
  codex.mcp.json
  skills/
  gui/             实验版独立界面与来源记录
  LICENSE
  NOTICE.md
  UPSTREAM_README.md
tests/
LICENSE
NOTICE.md
UPSTREAM.json
PUBLISHING.md
```

Codex 的插件与定制 Viewer 有此前的客户端实测记录。其他宿主的安装入口、打包路径和共用预检可通过自动化检查验证；在对应宿主完成上述验收前，不视为端到端实测通过。

## 来源与许可

原版许可证保留在根目录及插件目录的 `LICENSE` 中，包含 **Copyright (c) 2026 Thompson Labs LLC**。本项目的新增代码和文档沿用 MIT 条款。上游作者与项目归属见 `NOTICE.md`，来源版本及原始文件哈希见 `UPSTREAM.json`，修改范围见 `CHANGELOG.md`。

插件清单中的 `author.name` 为 `Ming Liu`，Codex 开发者展示为 `earthtojake, Ming Liu`。CAD GUI 保留原作者并追加 `, Ming Liu`，GitHub 和反馈入口指向本项目。署名不替代上游版权声明。仓库包含独立 GUI 页面及其许可证说明；cadgen Python 引擎、build123d、Open CASCADE 等仍作为外部运行时依赖获取。
