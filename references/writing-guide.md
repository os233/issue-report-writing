# Issue Writing Guide

## The one-screen test

A maintainer should be able to read the first paragraph and know: what broke, when it breaks, when it works, and what to look at. If the first paragraph needs a second read, shorten it.

## Voice: user first, engineer second

Bad (AI-ish):

> 该问题严重影响了用户体验，建议开发团队优化接口请求策略，增加缓存机制与容错处理，以提升产品稳定性。

Good:

> 开代理的时候打开插件页就报 403，关掉代理再打开就正常。看不懂这串英文，也不知道该等还是换网络。

Rules:

- Describe what was seen in the main text, not what should be fixed.
- Prefer "我看到 / 我只能 / 用户看不懂" over "严重影响体验".
- One fact per sentence. Short sentences.
- Match the repository language: Chinese repository, Chinese issue; English repository, English issue.

## Title

Formula: `<触发条件> + <现象 / 关键错误>`.

Good:

- 插件页开代理就报 403 rate limit exceeded
- Windows 11 开启 HDR 后截图全黑

Bad:

- 请修复插件下载失败的问题
- BUG: 严重问题急需解决

## Description

Three moves:

1. State the condition that triggers it.
2. Quote the exact visible error or state.
3. State the contrast case that works.

An optional fourth move explains why this is confusing for a user. Stop there.

## Reproduction

- Use 3–6 numbered steps.
- Put the shortest reliable path first.
- Include the exact UI location and the exact error string.
- End with the working contrast when one exists.

## Asking for change without sounding like a spec

Bad:

> 期望：1. 支持 Token；2. 缓存成功/失败查询；3. 识别限额后显示友好提示和重置时间。

Good:

> 希望别这么容易 403；真撞上了也给个中文提示，比如说“接口暂时限流，几点几分恢复”，别直接甩个 403 出来。默认能用最好，不想为了这个去折腾配置。

Principle: describe the user-visible outcome, not the implementation. Let maintainers choose the implementation.

## Technical appendix

Put these in `Additional Context` / `其他补充`, never in the description:

- response headers such as `X-RateLimit-Remaining`, `Retry-After`
- code file paths and line numbers
- curl commands and masked output
- IP comparison, masked
- links to upstream code

## De-identification checklist

Replace or remove:

- public IP → `<公网IP>` or `<public IP>`
- proxy subscription URL / token → delete entirely
- account name / email → `<账号>`
- internal hostname → `<内网地址>`
- local absolute path not needed for reproduction → relative path or delete

Do not write "已脱敏" in the final issue. The absence of sensitive data is enough.

## Anti-AI checklist

Delete if present:

- "首先 / 其次 / 最后" with no evidence behind them
- "严重影响用户体验" without a user story
- "建议开发团队…" as the main body
- a repeated summary at the end
- a perfectly symmetrical 1/2/3 list of demands

Keep:

- one short paragraph of user voice
- the exact error string
- one concrete contrast
- minimal steps

## Worked example (sanitized)

Before:

> 该应用在特定网络环境下调用 GitHub API 触发速率限制，建议增加 Token 支持与缓存机制。

After:

> 开代理时打开插件页报 `403 rate limit exceeded`，关掉代理就正常，插件都能显示版本。用户看不懂这串英文，也不知道该等还是换网络。多人共用的网络更容易碰到。
>
> 复现：1. 开启代理 2. 打开插件页 3. 看到 403 4. 关闭代理后恢复正常
>
> 补充：接口未认证限额 60 次/小时/出口 IP；错误体为 `API rate limit exceeded for <公网IP>`，重置后恢复。
