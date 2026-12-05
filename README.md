# coScene 子场景清洗 Skill

根据飞书表格或 Excel 的逐行映射清洗 coScene 记录。动作成功后，回填「质检结论」「质检员」和「QA质检时间」并读回核对。

## 安装到 Codex

先用 GitHub 账号接受本私有仓库的访问邀请，并确认能打开[技能目录](https://github.com/Later998/coscene-scene-cleanup/tree/main/skills/coscene-scene-cleanup)。在 Codex 中发送：

> $skill-installer 请安装 https://github.com/Later998/coscene-scene-cleanup/tree/main/skills/coscene-scene-cleanup

如果无法使用安装器，在 GitHub 仓库选择 **Code → Download ZIP**。解压后，将 `skills/coscene-scene-cleanup` 整个目录复制到 `~/.agents/skills/`，或复制到当前项目的 `.agents/skills/`。安装后开启新的 Codex 对话。

## 调用

> $coscene-scene-cleanup 按这份表格清洗第 1 条。用「要清洗成的子场景」列的链接调用同步动作。成功后把「质检结论」设为「合格」，按同行填质检员，并记录实际 QA 质检时间。表格链接或 Excel 附件随消息提供。

使用者需要表格读取权限，以及 coScene 参考记录读取、目标记录编辑和动作调用权限。可使用各自已登录的浏览器，有配置时也可使用 coCLI 及飞书 CLI。
