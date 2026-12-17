# prototype-prd-html

一个写产品需求文档的 Agent Skill。产出的是一份可离线打开的单文件 HTML：左侧固定目录，右侧正文；前端页面左边是界面原型，右边是对应说明，后面接状态流转、后端规则、接口和 DDL。

![示例：会议室预约列表与说明并排](assets/preview.png)

[在线打开完整示例](https://lsc1609532696-lab.github.io/prototype-prd-html/references/example-meeting-room.html)

## 为什么做这个

现在不少需求文档 Skill 会把很小的需求也套进大厂 PRD 的全套格式里。章节很齐，正文很长，读完还是不清楚到底要改什么。

我觉得需求文档讲清楚业务流程、前端和后端具体要改什么就够了。最重要的是让人看得懂：看完知道业务是怎么发生的，系统流程是怎么走的。篇幅跟着需求走，没必要为了格式完整硬写。

## 适合什么场景

- 需要产品、设计、前后端一起评审的功能方案
- 有多个页面、弹窗、状态和异常分支的需求
- 在现有系统上做增量改造，原型要贴着已有页面的需求

## 安装

Claude Code：

```bash
git clone https://github.com/lsc1609532696-lab/prototype-prd-html.git ~/.claude/skills/prototype-prd-html
```

Codex / DSH：

```bash
git clone https://github.com/lsc1609532696-lab/prototype-prd-html.git ~/.agents/skills/prototype-prd-html
```

也可以从 [Releases](https://github.com/lsc1609532696-lab/prototype-prd-html/releases) 下载 zip，解压后把整个目录放进对应的 skills 目录。目录名保持 `prototype-prd-html`。

装好后直接说需求，或者点名这个 Skill：

> 用 prototype-prd-html 写一份「会议室预约」原型需求说明。

## 写出来的文档长什么样

- 正文按这个顺序展开：更改记录 → 需求背景与价值 → 需求流程 → 前端需求 → 后端需求 → 数据字典与建表语句。
- 页面按业务发生的先后排；弹窗、驳回、失败、重试也有对应画面。
- 每个界面配一段说明：哪里新增，哪里调整，哪里保持不变。
- 示例数据前后对得上，合计等于明细。
- 历史系统迭代时，先读现有前端代码，原型不凭空重画界面。
- 交付前按 checklist 检查 HTML 结构、锚点、表格溢出，并截图复核。

## 仓库内容

| 文件 | 说明 |
| --- | --- |
| `SKILL.md` | Skill 正文，Agent 读这一份 |
| `references/skeleton.html` | 可复制的 HTML 骨架与样式 |
| `references/example-meeting-room.html` | 虚构场景的完整示例：会议室预约与门禁授权 |
| `references/checklist.md` | 交付前检查清单 |
| `assets/preview.png` | 示例页面截图 |

示例里的公司、人名、编号和规则都是虚构的，只用来展示版式、信息密度和写法。

## 许可

MIT
