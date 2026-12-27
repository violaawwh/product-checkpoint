# 产品需求与自动验收 · V4

[English](README.en.md)

把一句想法整理成产品需求和最小可用版本。已有项目可以直接做自动验收，或按需生成带自动判定的测试控制台。

## 复制这句话给你的 Agent

```text
请从 https://github.com/violaawwh/product-checkpoint/tree/main/zh-CN/product-checkpoint 安装中文版 product-checkpoint。请用你支持的安装方式，把这个目录完整安装到你的用户级 Skills 目录。已有相同版本就跳过，有差异先备份到 Skills 目录外再更新。安装后核对全部文件，告诉我安装结果、位置和是否需要重启。如果不支持安装或缺少权限，请说明具体原因。
```

[下载中文版](product-checkpoint-ZH.zip) · [下载英文版](product-checkpoint-EN.zip) · [中文源文件](zh-CN/product-checkpoint/SKILL.md)

## 手动安装（Codex）

任选一个语言包，解压后将整个 `product-checkpoint` 文件夹放入 `~/.codex/skills/`。自定义了 CODEX_HOME 时使用其中的 skills 目录。两个版本调用名相同，已安装时先备份自己的改动。重新启动 Codex 后在目标项目中调用。

## 可以直接这样说

- `$product-checkpoint 把我的待办应用想法写成需求文档，选出首版最值得验证的功能。`
- `$product-checkpoint 自动验收当前项目，给我结论和证据，不修改产品。`
- `$product-checkpoint 给这个项目做一个能自动判定结果的可视化测试控制台。`

此包只包含指令与参考指南。实际执行能力取决于 Agent 能访问的代码、工具和设备。模拟与实测分开报告。
