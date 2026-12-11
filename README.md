# Trellis Spec Template Marketplace
这是一个 Trellis 自定义 Spec Template Marketplace，内容基于后端java jdk21+spring cloud alibaba体系；前端Vue3工程的真实工程结构、配置和代码约定整理。

## Marketplace 结构
```text
marketplace/
├── index.json
└── skills/
└── specs/
    └── web-frontend/
        ├── README.md
        ├── frontend/
        │   ├── index.md
        │   ├── api.md
        │   ├── components.md
        │   ├── project-capabilities.md
        │   └── ...
        └── guides/
    └── java-backend/
        └── ...
    └── app-frontend/
        └── ...
└── workflows/
```

`marketplace/index.json` 是 Trellis registry 入口，模板目录 `marketplace/specs/web-frontend/` 中的文件会被复制到目标项目的 `.trellis/spec/`。

注意：模板目录里不要再包一层 `spec/`，否则安装后会得到 `.trellis/spec/spec/...`。

## 模板信息

当前模板 ID：

```text
web-frontend
```

模板内容：

- Vue3 SFC、组件目录、TypeScript、注释规范
- 前端Vue3工程的目录结构、入口、插件和受保护文件约定
- API、request、Portal CMS、路由、Pinia Store 规范
- Less、Tailwind、Prettier、ESLint 规则
- Jest 单元测试规范
- 项目内置 Hooks、Utils、工具选型与 i18n 边界规范
- Trellis 通用思考指南，并已适配前端Vue3工程的实现前检查、跨层变更、代码复用、缺陷复盘和语义变更场景

## 安装 Trellis

### 前置环境

使用 Trellis CLI 前，请安装以下工具：

| 工具 | 最低版本 | 用途 |
| --- | --- | --- |
| Node.js | 18 | 运行 Trellis CLI |
| Python | 3.9 | 运行 Hook 与自动化脚本 |
| Git | 较新版本 | 管理任务分支、worktree 与提交元数据 |

可通过以下命令检查环境：

```bash
node --version
npm --version
git --version
```

Windows 使用：

```bat
python --version
```

macOS / Linux 使用：

```bash
python3 --version
```

### 安装 CLI

使用 npm 全局安装：

```bash
npm install -g @mindfoldhq/trellis
```

升级到最新版本时，重新执行相同命令：

```bash
npm install -g @mindfoldhq/trellis
```

### 初始化项目

进入需要使用 Trellis 的项目根目录后执行：

```bash
cd path/to/your-project
trellis init
```

可选参数：

```bash
# 指定开发者名称
trellis init -u your-name

# 显式配置 Claude Code
trellis init --claude

# 同时配置多个 AI 平台
trellis init --cursor --pi

# 使用内置模板
trellis init -t electron-fullstack

# 覆盖已有文件，或仅补充缺失文件
trellis init --overwrite
trellis init --append
```

> Windows 中 Python 命令为 `python`；macOS / Linux 中通常为 `python3`。Python 低于 3.9 时，Trellis 初始化会给出警告，但不会阻止初始化。

### 更新与卸载

更新 CLI 后同步项目文件：

```bash
npm install -g @mindfoldhq/trellis
trellis update
```

更新前可先预览，必要时强制更新或执行迁移：

```bash
trellis update --dry-run
trellis update --force
trellis update --migrate
```

卸载 Trellis 项目配置：

```bash
trellis uninstall
```

预览卸载内容或跳过确认：

```bash
trellis uninstall --dry-run
trellis uninstall --yes
```

## 使用方式

### Marketplace 模式

把 `--registry` 指向包含 `marketplace/index.json` 的目录。公司 GitLab 当前不能通过 SSH 22 端口访问，不要使用 `gh:`、`gh://`、`gitlab:` 或 SSH 地址。

Trellis 0.5.12 在 Git clone 阶段会把自托管 HTTP 仓库拼成 `https://github.com/yhs19900902/trellis-marketplace/...`，需要临时让 Git 把 HTTPS 改写为 HTTP。命令中的 registry source 包含 `#master`，在 zsh 中必须用引号包起来。

交互选择模板：

```bash
trellis init --registry 'https://github.com/yhs19900902/trellis-marketplace/marketplace#master'
```

非交互安装指定模板：

```bash
trellis init --registry 'https://github.com/yhs19900902/trellis-marketplace/marketplace#master' --template web-frontend
```

固定到指定分支或 tag：

```bash
trellis init --registry 'https://github.com/yhs19900902/trellis-marketplace/marketplace#v1' --template web-frontend
```

先用 Git 验证 HTTP 访问是否可用：

```bash
git ls-remote http://github.com/yhs19900902/trellis-marketplace.git
```

如果这里仍然失败，需要确认公司网络、GitLab 登录凭据或仓库读取权限。

### Direct 模式

也可以直接指向模板目录：

```bash
trellis init --registry 'https://github.com/yhs19900902/trellis-marketplace/marketplace/specs/web-frontend#master'
```

### 已有项目追加

只补不存在的 spec 文件：

```bash
trellis init --registry 'https://github.com/yhs19900902/trellis-marketplace/marketplace#master' --template web-frontend --append
```

### Windows（CMD 快捷方式）

如果 Windows 环境因为 HTTP/HTTPS 证书校验导致初始化失败，可在 **CMD** 中依次执行：

```bat
:: 1. 允许 Node.js 使用不安全的 HTTP/自签名证书连接（仅当前 CMD 会话生效）
set NODE_TLS_REJECT_UNAUTHORIZED=0

:: 2. 关闭 Git SSL 校验
:: 注意：此配置会写入全局 Git 配置，对后续所有 Git HTTPS 连接生效。
git config --global http.sslVerify false

:: 3. 执行安装命令；CMD 中使用双引号包裹 registry source
trellis init --registry "https://github.com/yhs19900902/trellis-marketplace/marketplace#master"
```

非交互安装指定模板：

```bat
trellis init --registry "https://github.com/yhs19900902/trellis-marketplace/marketplace#master" --template web-frontend
```

为避免长期降低 Git HTTPS 连接的安全性，安装完成后请恢复 SSL 校验：

```bat
git config --global http.sslVerify true
```

## 本地验证

发布前建议在临时项目中验证：

```bash
trellis init --registry 'https://github.com/yhs19900902/trellis-marketplace/marketplace#master' --template web-frontend
```

安装后目标项目应出现：

```text
.trellis/spec/frontend/
.trellis/spec/guides/
```

## 维护规则

- `marketplace/index.json` 中 `path` 必须相对仓库根目录。
- `type` 必须是 `"spec"`。
- `id` 是 CLI 使用的稳定 ID，破坏性重写时应新增 ID，例如 `web-frontend-v2`。
- 模板目录只放最终要进入 `.trellis/spec/` 的规范文件。
- 不要放入 `.trellis/tasks/`、`.trellis/workspace/`、`.claude/`、`.cursor/` 等运行态或平台 prompt 文件。
- 不要放 secret、内部客户数据、私有事故记录或只属于单个项目的 PRD。

## 参考文档

- Trellis 自定义 Spec Template Marketplace：`https://docs.trytrellis.app/zh/advanced/custom-spec-template-marketplace`

