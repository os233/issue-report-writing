---
name: issue-report-writing
description: This skill should be used when drafting, rewriting, shortening, or polishing GitHub/GitLab bug reports and issue descriptions, especially after a troubleshooting session, to produce concise, human-toned, maintainer-friendly reports that follow the repository template and avoid AI-sounding boilerplate.
---

# Issue Report Writing

## Overview

Turn raw troubleshooting findings into an issue that a maintainer can act on quickly. Lead with observable symptoms and contrast evidence, keep technical analysis in a separate appendix, and write in the plain voice of the user who hit the problem.

## When to Use

- Drafting or rewriting an issue / bug report.
- A draft is described as "too AI", "too long", "too technical", or "not like a real user".
- A debugging session has produced enough evidence to report upstream.
- Adapting a report to a repository's issue form or template.

## Core Principles

1. Write the main text from the user's point of view: what happened, what the user saw, what the user had to do.
2. Lead with observable contrast, not adjectives. "Proxy on → 403; proxy off → normal" beats "seriously affects user experience".
3. One issue, one problem. Do not bundle unrelated symptoms.
4. Keep asks user-realistic: "stop showing the raw 403", "stop querying on every open" are good; "users should configure a token" is usually not the user's job.
5. Put root-cause analysis, code paths, response headers, and commands into `Additional Context` / `其他补充`, not the description.
6. De-identify by default: public IP, account names, subscription links, tokens, internal hostnames, and unneeded local paths.
7. Avoid AI tells: numbered "expectation 1/2/3" lists, grand promises, repeated summaries, empty polish words, and overly symmetrical structures.

## Workflow

### Step 1: Collect facts before writing

Gather the exact error text, endpoint, version, OS, shortest reproduction steps, the contrast case that works, screenshots/logs, and any evidence already collected (headers, timing, IP changes).

### Step 2: Complete pre-submit checks

Actually perform the checks the repository asks for: search existing issues with two or three keyword variants, read linked FAQ/README sections, and read the issue template to note required fields.

### Step 3: Choose the voice

Write the description in plain user voice: short sentences, concrete UI states, and facts the user can see. Prefer "I had to turn off the proxy to make it work" over "network anomaly causes service degradation". Do not shop for solutions in the main text.

### Step 4: Map to template fields

Use `assets/issue-draft-template.md` as the copyable skeleton.

- **Title**: symptom plus key error string. No "please fix".
- **Description**: what happened, what the user saw, why it is confusing.
- **Reproduction**: numbered, shortest reliable path, exact UI location and error string.
- **Probability**: choose honestly; "Often" when the trigger depends on an external condition.
- **Attachments**: state exactly which screenshots to drag in; never assume chat attachments are accessible on disk.
- **Environment**: fill required fields only; leave optional fields blank when unknown.
- **Additional context**: root cause, masked evidence, code locations.

### Step 5: De-identify

Replace public IPs with `<公网IP>` / `<public IP>`, remove proxy subscription URLs and tokens, mask account identifiers, and drop local paths that are not needed for reproduction. Do not add a meta note such as "IP 已脱敏" to the final issue; simply omit the sensitive value.

### Step 6: Anti-AI polish pass

Check: would a real user say this? Is there any paragraph that only demands or praises without evidence? Are technical details confined to the appendix? Are there at least two concrete contrast facts? Is the draft short enough to read in one screen? Rewrite anything that fails.

### Step 7: Hand off and track

Give the user a ready-to-paste draft, not a lecture. If a file is requested, write the draft to disk and present it. After submission, check the linked commit or PR and report what the maintainer actually changed versus what was requested.

## Resources

- `references/writing-guide.md` — tone rules, good/bad rewrites, field-by-field guidance, and a sanitized worked example.
- `assets/issue-draft-template.md` — copyable issue skeleton with template-field mapping.
