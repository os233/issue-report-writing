# issue-report-writing

一个用于把排查记录改写成 GitHub / GitLab issue 的 CodeBuddy skill。适合“写得太像 AI”“太长太技术”“不像真人用户说的”这类草稿重写。

## 它会做什么

- 先查目标仓库的 issue 模板、语言、已有 issue
- 正文用用户视角写：现象、报错原文、什么时候好什么时候坏
- 把根因、代码位置、日志、命令挪到“其他补充内容”
- 去掉“期望 1/2/3”式的条目，以及让用户配 Token 之类的要求
- 默认做脱敏：公网 IP、账号、订阅链接、密钥等不放进正文

## 目录

- `SKILL.md`：触发条件、核心原则、工作流
- `references/writing-guide.md`：语气规则、改写前后示例
- `assets/issue-draft-template.md`：可复制的草稿骨架，字段按目标仓库模板映射

## 安装

把仓库放到 CodeBuddy 的用户级 skills 目录：

```text
~/.codebuddy/skills/issue-report-writing
```

## 用法

直接说“帮我写个 issue”，把现象、报错、版本和你查到的证据一起给它。口水话描述就行；它不会替你编造没提供的事实。

## License

MIT。详见 `LICENSE`，版权归 os233（https://github.com/os233）。
