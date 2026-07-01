## 不安装成全局 skill，怎么试用当前项目里的 skill？
**日期:** 2026-07-01
**标签:** #codex #skill #how-to

**答:** 最稳的方法是在当前项目对话里显式说“用某某 skill 帮我……”。比如这个项目里可以说：“用 `infp-nb` 帮我把这个拖延任务启动起来：……”。这样不需要安装到全局，也不会影响其他项目。

**关键坑:** 新建在项目里的 skill 不一定会立刻被所有新窗口自动识别；如果没有自动触发，就显式点名 skill，或让 Codex 读取当前项目的 `.codex/skills/<skill-name>/SKILL.md` 后按它执行。

## skill 里的 reference 和执行层是什么意思？
**日期:** 2026-07-01
**标签:** #codex #skill #reference #workflow

**答:** `reference` 像一本放在 skill 旁边的小手册，专门存放细节资料，避免主 `SKILL.md` 太长。执行层则像固定工作流，规定 Codex 被触发后先判断什么、再选择什么模块、最后输出什么格式。这个项目里的 `infp-nb` 包含三类 reference：INFP 操作模型、融合后的执行 playbook、资料蒸馏机制。

**关键坑:** reference 不是自动执行的代码；它是给 Codex 读的“操作说明”。真正让输出稳定的是：触发条件、路由规则、输出模板和模块选择逻辑。
