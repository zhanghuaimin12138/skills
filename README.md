# Skills

个人整理的 AI Agent 技能，供安装、使用和交流。

## 技能列表

| 技能 | 用途 |
| --- | --- |
| [Technical Visualization](skills/technical-visualization/SKILL.md) | 根据技术内容选择并绘制架构图、流程图、泳道图、时序图、数据流图、状态机等；支持 SVG 和自包含交互 HTML。 |

## 在 Codex 中安装

把下面这段话发送给 Codex：

```text
使用 $skill-installer 安装这个技能：
https://github.com/zhanghuaimin12138/skills/tree/main/skills/technical-visualization
```

Codex 会自动发现安装的技能。如果技能没有出现，重启 Codex 后再试。

### 手动安装（macOS / Linux）

首次安装，在终端运行：

```bash
mkdir -p ~/projects ~/.agents/skills
git clone https://github.com/zhanghuaimin12138/skills.git ~/projects/zhanghuaimin-skills
ln -s ~/projects/zhanghuaimin-skills/skills/technical-visualization ~/.agents/skills/technical-visualization
```

如果本地已经克隆了仓库，直接将其中的 `skills/technical-visualization` 文件夹链接或复制到 `~/.agents/skills/`。请保留完整目录，包括 `references/`。

仅在某个项目使用时，也可以将完整的 `technical-visualization` 文件夹放到该项目的 `.agents/skills/` 下。

## 使用示例

在 Codex 中输入：

```text
使用 technical-visualization，画一张 HTTP 请求经过网关、业务服务和数据库的时序图。
```

```text
使用 technical-visualization，根据当前项目的真实代码，画出服务之间的架构关系，附关键源码位置。
```

```text
使用 technical-visualization，把任务从 PENDING 到 RUNNING、SUCCEEDED 或 FAILED 的状态转换做成可逐步演示的 HTML。
```

技能默认采用现代极简彩色矢量风格。静态技术图优先输出 SVG；需要交互或动画时，可输出自包含 HTML。技能本身是 Markdown 指令与参考规范，无需安装专用绘图库；实际生成与预览能力取决于所用 Agent 的工具环境。

## 更新

如果使用上述 Git 克隆和软链接方式安装，运行：

```bash
git -C ~/projects/zhanghuaimin-skills pull --ff-only
```

如果通过安装器或复制文件安装，请重新安装或同步更新后的技能目录。

## 目录结构

```text
skills/
└── technical-visualization/
    ├── SKILL.md
    └── references/
        └── diagram-guide.md
```
