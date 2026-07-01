# INFPnb.skills

**INFPnb.skills** 是一个面向 INFP 创作者的 Codex skill，目标不是把 INFP 纠正成“更自律的人”，而是帮助他们把自己的共情力、审美力、想象力、真实表达和价值感，转化成可以开始、可以完成、可以发布的具体行动。

它适合那些常常有很多想法、很强感受力和审美判断，却容易卡在内耗、拖延、完美主义、反馈恐惧和收尾困难里的创作者。

## 它解决什么

很多 INFP 并不是没有能力，而是优势没有被正确接入执行系统：

- 共情力强，但容易被他人的评价影响。
- 审美力强，但容易因为“还不够好”而迟迟不发布。
- 想象力强，但容易产生太多方向，无法选定第一步。
- 真实表达很重要，但一旦任务变得功利、粗糙或不像自己，就会失去动力。
- 价值感很强，但如果看不到“为什么要做”，行动就很难启动。

INFPnb.skills 的核心思路是：**先保护优势，再推动行动。**

## 它怎么工作

当用户说“我拖延了”“我开始不了”“我想做但怕做不好”“我不敢发布”“我想把表达变成作品/产品”时，这个 skill 会：

1. 判断真正的卡点：情绪过载、意义断裂、完美主义、反馈恐惧、选择过载、收尾恐惧等。
2. 找到需要保护的 INFP 优势：共情、审美、想象力、个人声音、真实感、价值判断。
3. 选择合适的执行机制：降低羞耻、设置 if-then 行动轨道、保护一个审美核心、分级发布、产出可见痕迹。
4. 使用融合后的执行 playbook，直接产出草稿、清单、发布文案、冲刺卡、产品雏形或反馈处理稿。
5. 推动用户完成一个非常具体的下一步，而不是停在咨询建议。

## 核心执行机制

| 机制 | 作用 |
|---|---|
| Mood Shield | 先降低羞耻和情绪威胁，再行动 |
| If-Then Rail | 把“等会儿做”变成“如果 X，我就做 Y” |
| Taste Kernel | 保住一个审美/意义核心，其他先允许粗糙 |
| Exposure Ladder | 用分级展示替代一次性公开发布 |
| Autonomy Hook | 把行动连回用户自己的价值和选择 |
| Visible Trace | 必须产出一个看得见的痕迹 |

## 资料蒸馏

INFPnb.skills 不是只写了一段“INFP 鼓励话术”。它把三类资料蒸馏成了可执行机制：

| 蒸馏来源 | 提炼成什么 |
|---|---|
| INFP 人格资料 | 共情、审美、想象力、真实表达、价值感是优势，不是要被压掉的“敏感” |
| MBTI 相关边界 | INFP 只作为语言镜头，不作为心理诊断或人格决定论 |
| 拖延与情绪调节研究 | 拖延常常是在保护情绪，所以要先降低羞耻，再进入行动 |
| implementation intention / if-then plan | 把“等会儿做”改成“如果 X，我就做 Y” |
| WOOP / mental contrasting | 同时看见愿望、障碍和下一步，而不是只打鸡血 |
| self-compassion 研究 | 用自我同情降低重启成本，避免越内疚越拖延 |
| 低保真原型 / 创作流程 | 先保住一个审美核心，再做 Version 0，避免完美主义卡死 |

这些资料最终被压缩成 6 个底层机制：`Mood Shield`、`If-Then Rail`、`Taste Kernel`、`Exposure Ladder`、`Autonomy Hook`、`Visible Trace`。

## 融合后的 playbook

它内部是一套融合后的 INFP 创造力执行系统：

- **Fog-to-Shape**：把混乱想法、感受和草稿整理成一个可见形状。
- **Meaning-to-Motion**：把意义感重新接回行动，做出第一步。
- **Taste-to-Version-Zero**：保护审美核心，同时允许作品先成为 Version 0。
- **Gentle-Pressure Sprint**：用温和但明确的 10-15 分钟冲刺推动启动。
- **Feedback Alchemy**：把评价、沉默、数据和批评转化成可用信号。
- **Finish Gate**：锁定范围，完成最后一公里，推动发布或交付。
- **Expression-to-Offer**：把个人表达、经验和审美转化成作品、产品或服务雏形。

## 使用示例

```text
用 infp-nb 帮我启动一下：我想做小红书账号，但一直觉得定位不够好，所以迟迟不发第一篇。
```

```text
用 infp-nb 帮我收尾：我这个作品已经做了 80%，但一直不敢发布。
```

```text
用 infp-nb 帮我产品化：我很会写情绪和审美类内容，但不知道怎么变成一个可以卖的产品。
```

```text
用 infp-nb 帮我处理反馈：我收到一个负面评价后完全不想继续做了。
```

## 安装

下面的命令适合在 GitHub 仓库上传后使用。仓库地址是：

```text
https://github.com/xf686/INFPnb.skills.git
```

### 一键安装到 Codex

```bash
tmpdir="$(mktemp -d)" && git clone "https://github.com/xf686/INFPnb.skills.git" "$tmpdir/INFPnb.skills" && mkdir -p ~/.codex/skills && cp -R "$tmpdir/INFPnb.skills/.codex/skills/infp-nb" ~/.codex/skills/
```

安装后，在 Codex 里这样使用：

```text
用 infp-nb 帮我启动一下：我想做____，但一直卡住。
```

### 一键安装到 Claude Code

```bash
tmpdir="$(mktemp -d)" && git clone "https://github.com/xf686/INFPnb.skills.git" "$tmpdir/INFPnb.skills" && mkdir -p ~/.claude/skills && cp -R "$tmpdir/INFPnb.skills/.codex/skills/infp-nb" ~/.claude/skills/
```

安装后，在 Claude Code 里这样使用：

```text
用 infp-nb 帮我启动一下：我想做____，但一直卡住。
```

### 本地开发试用

如果还没有上传 GitHub，也可以在当前项目里直接显式调用：

```text
用 infp-nb 帮我收尾：我这个作品已经做了 80%，但一直不敢发布。
```

## 项目结构

```text
.codex/skills/infp-nb/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── infp-operator-model.md
    ├── modules.md
    └── research-distillation.md
```

## 命名说明

- Skill 机器名：`infp-nb`
- 展示名：`INFPnb.skills`
- 推荐仓库名：`INFPnb.skills`

`infp-nb` 是给 Codex 识别的机器名，所以使用小写和连字符。`INFPnb.skills` 是给人看的展示名，保留品牌感。

## 边界说明

INFPnb.skills 不把 INFP 当作心理诊断，也不把 MBTI 当作决定论。它只是把 INFP 当成一个实用语言镜头，用来理解用户对意义、真实、审美、共情和创造表达的敏感需求。

如果用户处在严重心理危机、自伤风险或无法正常生活的状态，这个 skill 不会把问题当作普通拖延处理，而会优先建议寻求人类支持和专业帮助。

## 一句话总结

**INFPnb.skills 帮助 INFP 创作者把共情、审美、想象力和真实表达，转化成可以落地、可以完成、可以发布的创作行动。**
