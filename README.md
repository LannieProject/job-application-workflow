# Job Application Workflow v1.0

[English](#english) | [简体中文](#简体中文) | [Quick Start](#quick-start) | [快速使用](#快速使用)

## English

### Quick Start

#### First use: Install and get started

Copy the prompt below into ChatGPT, Codex, or another AI tool. Installation depends on the tool and your permissions. Some platforms may require confirmation or a manual upload.

```text
Please install and enable the Job Application Workflow Skill from this GitHub repository:

https://github.com/LannieProject/job-application-workflow

1. Read the repository's README.md to understand what the Skill does and how to install it.
2. Download the project and install it in the correct user-level Skills directory for my AI tool and operating system so I can reuse it across workspaces. If the platform manages Skills through a library, use its supported installation method.
3. Preserve the original SKILL.md and all files in the references directory. Do not modify the workflow.
4. Verify that the Skill is installed and can be invoked.
5. After installation, explain in English how to start and use the Skill.
6. Ask me to upload my current resume or a document detailing my experience and provide the target job description, then begin the workflow.

Use English for our conversation, fit assessments, resume reviews, revision suggestions, and all application materials, including the resume, cover letter, and application email.

Complete the installation directly where possible. If authorization is required, guide me through it. If this platform does not support installing Agent Skills, explain the limitation and provide an alternative I can use here.
```

#### Later use: Invoke the installed Skill

For each new role, copy this prompt into a new chat and paste the job description. The Skill can reuse your resume or experience document if it is still accessible.

```text
Use the installed job-application-workflow Skill to assess my fit for this role. Use my resume or experience document if it is accessible in this chat or workspace. If you cannot access it, ask me to upload it.

First, give me the fit assessment, supporting evidence, key gaps, and a recommendation. Wait for my approval before continuing. Use English for our conversation, feedback, and application materials.

Job description:
[Paste the job description]
```

### Overview

Job Application Workflow is an Agent Skill adapted from a guide on using GPT to write resumes and cover letters. It helps you assess a role, tailor your application from your existing experience, and record your submission after you confirm it.

### Key features

- Evidence-based job-fit assessment, with a fit score, strengths, gaps, and a recommendation.
- Job requirement and applicant tracking system (ATS) keyword analysis, followed by resume tailoring and a separate recruiter-style review.
- Copy-ready cover letters and application emails, plus a one-line record after you confirm submission.

### Workflow

1. **Assess fit.** Provide the job description and an accessible resume or experience document. Below 60%, the Skill recommends stopping. Above 60%, it waits for your approval to proceed.
2. **Choose a resume format and tailor it.** Choose **Content Only (Recommended)** for copy-ready English sections and guidance on which experiences to retain, reduce, remove, or rewrite. Choose **Complete Resume** for a tailored file that follows your existing layout as closely as possible and lets readability determine the page count. The Skill summarizes employer requirements and ATS keywords before rewriting.
3. **Review the resume.** In either format, the Skill reviews the whole draft as an experienced recruiter and presents its findings separately. You can request copy-ready revisions to individual sections. Approve the resume before moving to the cover letter.
4. **Confirm cover letter details and review the draft.** The Skill gathers candidate contact details, employer and application information, and your reasons for applying. It flags missing, uncertain, or conflicting details in one request. It waits for confirmation even when all details are available. You can correct details or ask it to proceed without specific items. The letter is copy-ready English plain text, with four body paragraphs totaling 250–400 words and written to fit on one page. Review it and request revisions as needed.
5. **Submit and record the application.** The Skill drafts an application email if needed. You submit the application yourself. Once you confirm submission and the actual date, the Skill returns one line in the format `YYYY-MM-DD | Company Name | Position Title`.

### Installation

1. Download and extract the repository or clone it locally. Keep the folder named `job-application-workflow` and keep [SKILL.md](SKILL.md) and the `references/` directory together.
2. For Codex, copy the whole folder to `~/.agents/skills/` for personal use or to `.agents/skills/` inside a workspace for workspace-specific use. For another Agent Skills host, follow its documented skill installation instructions.
3. In Codex, invoke `$job-application-workflow` or select it from the skill picker. If it does not appear, restart Codex. See [Codex skill installation and discovery](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills).

### Usage guide

Provide your resume or experience document once and keep the original accessible in your job application workspace. For each application, start a separate conversation or application context and keep the posting and materials in a dedicated folder. When the candidate document remains accessible, you normally only need to provide the new job description. You can also ask for help with a specific part of the workflow.

### Demo

This example uses a fictional employer and role. With an accessible candidate document, start with:

> Use $job-application-workflow to assess my fit for the Operations Coordinator role at Northstar Example Co. Here is the job description: [paste the job description].

If the score is above 60% and you want to proceed, approve the next step and choose Content Only to use your own resume template. Review the tailored resume and the separate findings. If you continue to the cover letter, confirm the collected information before reviewing the draft. After you submit and confirm the actual date, the record looks like this:

`2026-11-18 | Northstar Example Co. | Operations Coordinator`

### Limitations

- The fit score is an evidence-based assessment. The workflow defines no scoring formula and no rule for exactly 60%.
- A reusable resume or experience document must remain accessible. Drafts rely on the information you provide or confirm.
- Cover letters are plain text only. Submit applications yourself and copy the tracking line wherever you keep your records. The Skill creates no tracking file, database, or Notion integration.

## 简体中文

### 快速使用

#### 首次使用：安装并开始

把下方整段提示词复制到 ChatGPT、Codex 或其他 AI 工具。安装方式取决于当前工具和权限，部分平台需要你确认或手动上传。

```text
请帮我安装并启用以下 GitHub 项目中的 AI 求职工作流 Skill：

https://github.com/LannieProject/job-application-workflow

请自动完成以下操作：

1. 读取 GitHub 仓库中的 README.md，了解项目功能及安装方法。
2. 根据当前 AI 工具和操作系统，下载项目并安装到正确的用户级 Skills 目录，使我可以在不同的工作区中重复使用。如果当前平台通过技能库管理安装，请使用该平台支持的安装方式。
3. 保留原始 SKILL.md 和 references 目录中的全部文件，不要修改原有工作流。
4. 检查安装是否成功，以及 Skill 是否能够正常调用。
5. 安装完成后，用中文向我介绍如何启动和使用这个求职工作流。
6. 引导我上传现有简历或完整个人经历文档，并提供目标职位描述，然后开始求职流程。

请默认使用中文与我沟通，包括岗位匹配度分析、简历审核和修改建议，但简历、Cover Letter 和求职邮件使用英文。

请尽可能直接执行安装操作，而不是仅向我提供安装教程。如果需要授权，请引导我完成。如果当前平台不支持 Agent Skills 安装，请明确说明，并提供适用于当前平台的替代使用方式。
```

#### 以后使用：调用已安装的 Skill

每次申请新职位时，把下方提示词复制到新对话，并贴上该职位的描述。如果原有简历或个人经历文档仍可访问，可以直接复用。

```text
请使用已安装的 job-application-workflow Skill，帮我评估这个职位的匹配度。优先使用当前对话或工作区中可访问的简历或个人经历文档。如果无法访问，请提醒我上传。

请先用中文给出匹配度、匹配依据、主要差距和申请建议，等我确认后再继续。请用中文沟通和提供审阅建议，用英文撰写简历、Cover Letter 和求职邮件。

职位描述：
[粘贴职位描述]
```

### 项目概述

Job Application Workflow 是一个 Agent Skill，源自一份使用 GPT 撰写简历和求职信的指南。它可以帮助你评估岗位匹配度，基于已有经历准备有针对性的申请材料，并在你确认已投递后生成申请记录。

### 主要功能

- 基于已有证据评估岗位匹配度，给出匹配分数、优势、差距和申请建议。
- 分析岗位要求和招聘管理系统（ATS）关键词，定制简历，并从招聘人员的角度单独审阅。
- 提供可直接复制的求职信和申请邮件，并在你确认已投递后生成一行申请记录。

### 工作流程

1. **评估匹配度。** 提供职位描述，以及当前可访问的简历或个人经历文档。匹配度低于 60% 时，Skill 会建议停止申请。高于 60% 时，会先等待你确认是否继续。
2. **选择简历形式并定制内容。** 选择 **仅提供内容（推荐）**，即可获得各部分可直接复制的英文内容，以及哪些经历应保留、精简、删除或改写的建议。选择 **完整简历**，即可获得一份尽可能沿用原有布局的定制简历文件，页数以可读性为准。Skill 会先总结雇主要求和 ATS 关键词，再改写简历。
3. **审阅简历。** 无论选择哪种形式，Skill 都会以资深招聘人员的视角审阅整份简历，并单独呈现审阅意见。你可以要求修改某些部分，并获得可直接复制的内容。确认简历后，再进入求职信环节。
4. **确认求职信信息并审阅草稿。** Skill 会整理你的联系方式、雇主和申请信息，以及你的申请动机，并一次性指出缺失、不确定或相互矛盾的信息。即使信息齐全，也会等待你确认。你可以更正信息，或明确要求跳过某些信息继续。求职信以可直接复制的英文纯文本提供，正文共四段、250–400 个英文单词，篇幅控制在一页以内。你可以审阅草稿并要求修改。
5. **投递并记录申请。** 如有需要，Skill 会起草申请邮件。你自行投递申请。确认已投递及实际投递日期后，Skill 会返回一行记录，格式为 `YYYY-MM-DD | 公司名称 | 职位名称`。

### 安装方法

1. 下载并解压此仓库，或将其克隆到本地。保留文件夹名称 `job-application-workflow`，并将 [SKILL.md](SKILL.md) 与 `references/` 目录放在同一个文件夹内。
2. 如果使用 Codex，将整个文件夹复制到 `~/.agents/skills/` 供个人使用，或复制到工作区内的 `.agents/skills/`，供该工作区使用。如果使用其他支持 Agent Skills 的工具，请按该工具的文档安装。
3. 在 Codex 中输入 `$job-application-workflow`，或在技能选择器中选择它。如果找不到该技能，请重启 Codex。参见 [Codex 技能安装与发现文档（英文）](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)。

### 使用指南

首次提供简历或个人经历文档，并在求职工作区保留可访问的原件。每次申请新职位时，开启独立对话或申请上下文，并将职位描述和申请材料保存在专用文件夹中。只要原始候选人文档仍可访问，后续申请通常只需提供新的职位描述。你也可以只请求协助处理流程中的某个环节。

### 使用演示

以下示例中的雇主和岗位均为虚构。在候选人文档可访问时，可以这样开始：

> 请使用 $job-application-workflow 评估我与 Northstar Example Co. 的 Operations Coordinator 岗位的匹配度。职位描述如下：[粘贴职位描述]。

如果匹配度高于 60%，且你希望继续，请确认进入下一步，并选择“仅提供内容”，以便使用自己的简历模板。审阅定制简历和单独列出的审阅意见。如果继续撰写求职信，请先确认 Skill 收集的信息，再审阅草稿。自行投递并确认实际投递日期后，记录如下：

`2026-11-18 | Northstar Example Co. | Operations Coordinator`

### 使用限制

- 匹配分数是基于证据的评估。流程未规定计算公式，也未规定匹配度恰好等于 60% 时如何处理。
- 用于重用的简历或个人经历文档必须保持可访问。草稿基于你提供或确认的信息。
- 求职信仅以纯文本提供。请自行投递申请，并将单行记录复制到你平时记录申请的地方。Skill 不会创建跟踪文件或数据库，也不会集成 Notion。
