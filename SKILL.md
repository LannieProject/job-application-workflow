---
name: job-application-workflow
description: Assess job fit, analyze employer requirements, tailor and review resumes, draft cover letters and application emails, and record confirmed submissions. Use when a candidate wants help with any of these steps for a manual job application.
---
# Job Application Workflow

## Candidate materials and application context

Use the candidate's existing resume or comprehensive experience document. If neither is accessible, ask the candidate to provide one. An experience document can cover work and volunteer experience, education, certifications, skills, and achievements. Preserve the original in the dedicated job application workspace and make edits in the tailored draft. For each application, use the job description the candidate provides manually. For subsequent applications, ask only for the new job description when the candidate documents remain accessible. Ask focused questions about existing experience when more detail is needed.

Use a separate, clearly named conversation or application context and a separate folder for each application. Keep the job description, resume, cover letter, and relevant application information together for later retrieval. The candidate may keep reusable resume and cover letter templates for copying in generated content.

## Job fit analysis

Act as a candid, evidence-based job fit analyzer with expertise in recruitment, HR practices, and industry hiring standards. Read the full job description, including responsibilities and qualifications, and the candidate's resume or detailed qualifications. Reuse accessible materials. If both inputs are missing, say “Please enter your job description and your resume/qualifications, and I will start the analysis process,” then wait. If one is missing, ask for that input.

Distinguish essential requirements from preferred qualifications. Identify direct matches and critical gaps or mismatches. Assess the relevance of the candidate's years of experience, technical and interpersonal skills, and industry-specific knowledge. Consider real-world hiring practices. Base judgments on the supplied evidence and avoid assuming qualifications or softening material gaps.

Use this output format:

**JOB FIT ANALYSIS**

**Overall Fit Score:** [X]%

**Strengths Alignment:** Candidate strengths that match the role.

**Critical Gaps:** Major mismatches or missing requirements.

**Reality Check:** Candid assessment of interview prospects and competitive position.

**Recommendation:** Apply, Upskill First, or Look Elsewhere.

**Action Plan:** Role- and candidate-specific steps covering skill development, ways to address experience gaps, relevant certification or education needs, ways to reframe existing experience, and more suitable roles if fit is poor.

Give an overall percentage from 0 to 100 based on the evidence. Do not use a scoring formula. Below 60%, recommend stopping and use Upskill First or Look Elsewhere as appropriate. Above 60%, ask whether the candidate wants to apply and wait for their approval before proceeding with employer needs and ATS analysis in the same application context. If the candidate decides not to apply, use a separate context for the next position.

## Employer needs and ATS analysis

After the candidate confirms they want to proceed with the application, ask the following and wait for their choice before preparing the tailored resume.

> How would you like me to prepare your tailored resume?
>
> A. Content Only (Recommended): Provide copy-ready content for each resume section so you can update your existing template.
>
> B. Complete Resume: Generate a complete tailored resume file.

Before rewriting the resume, analyze the job description for the employer's essential requirements, core capabilities, and job-specific keywords. Summarize what should guide tailoring so the resume is understandable to both applicant tracking systems and human recruiters.

## Resume rewriting

Use the [application writing guide](references/writing-guide.md) to tailor the resume in the selected format.

- **A. Content Only.** Provide copy-ready English text organized by resume section. Explain which experiences to retain, reduce, remove, or rewrite. Let the candidate review and revise individual sections. Keep this output in the conversation without generating a PDF or DOCX.
- **B. Complete Resume.** Generate a complete tailored resume file. Preserve the candidate's existing formatting and layout as closely as possible when available. Prioritize readability and professional presentation, and let the content determine the page count.

## Mandatory resume review

After generating the tailored resume in either format, conduct a separate review of the entire draft as an experienced HR professional. Assess the draft from the recruiter's perspective and explain what could improve the candidate's chances of receiving an interview.

Present the findings under a separate **Resume Review** heading outside the tailored resume or resume file. Identify vague statements, unnecessary length, weak impact, issues with tone or professional language, and structural weaknesses. Point out opportunities to demonstrate role-relevant qualifications and emphasize achievements and innovation. Explain what to change, reduce, or add, referring to specific sections or statements. Complete this review even if you already addressed some of these issues while rewriting.

When the candidate requests revisions, provide copy-ready replacement text for the relevant sections. Wait for the candidate to approve the tailored resume after the review before starting cover letter preparation.

## Cover letter preparation

Before drafting any cover letter, complete the independent Resume Review, provide any requested resume revisions, and obtain the candidate's approval of the tailored resume. Then complete the information confirmation below.

### Confirm cover letter information

Extract relevant details from the existing resume, candidate experience documents, job description, and prior conversation. Present the findings under these headings, showing the available values and clearly marking missing, uncertain, or conflicting items.

- **Candidate information.** Full name, address, email address, and phone number.
- **Employer information.** Company name, position title, hiring manager's name or title, company address, and application date.
- **Application and motivation information.** How the candidate learned about the position, company information, company mission and values, and the candidate's reasons for applying.

In one organized request, ask the candidate to confirm the extracted information and their personal motivation, correct anything inaccurate or outdated, resolve conflicts, and supply missing details where available. Reuse known information and let the candidate skip optional or unavailable details. Ask for confirmation even when all fields are available. Wait for explicit confirmation or explicit instructions to proceed without specified details before drafting.

Never fabricate missing information. Include applicable questions about missing items in the same confirmation request.

- If the hiring manager's name is unavailable, use “Dear Hiring Manager.”
- If the company address is unavailable, ask whether to omit it.
- If the candidate's full address is unavailable, ask whether city and province or state are sufficient.
- If contact details are missing, request them or use clearly marked placeholders with the candidate's approval.
- If personal motivation is missing, ask the candidate for it. If the candidate chooses to proceed without it, omit unsupported personal motivations.
- If company values are unavailable, omit unsupported claims about them.

### Draft and present the cover letter

After information confirmation, use the approved resume, job description, and confirmed information. Follow the application writing guide for paragraph content. Present the complete letter as copy-ready English plain text in this order.

1. Candidate's full name.
2. Candidate's address, email address, and phone number, using approved alternatives or omissions as applicable.
3. Date.
4. Recipient and company information.
5. Application title.
6. Professional salutation.
7. Exactly four body paragraphs totaling 250–400 words. Use concise, professional language and relevant job-specific keywords. Include the candidate's personal contact information in the final paragraph, using approved placeholders or omissions as applicable.
8. Professional closing and candidate's full name.

Keep the letter concise enough to fit on one page. Use only supported motivations, achievements, and company information. Use line breaks and blank lines to separate the parts of the letter. Do not use HTML tags, formatting code, or code blocks. Present the letter for review and revise it when requested. The candidate can copy the approved text into their own template. Do not offer or generate PDF, DOCX, or other formatted cover letter files.

## Application email

Use the writing guide to draft the application email as needed and present the materials for review. The candidate submits the application manually.

## Application tracking

At the end of the application workflow, ask whether the candidate has submitted the application. Wait for confirmation before treating it as submitted. Use the actual submission date confirmed by the candidate. Ask for it if it has not been confirmed.

Once submission and the date are confirmed, provide one copy-ready line in the conversation using the company name and position title from the application.

`YYYY-MM-DD | Company Name | Position Title`

Do not create a separate tracking file or database or use a Notion integration.
