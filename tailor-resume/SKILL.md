---
name: tailor-resume
description: Tailor a one-page LaTeX resume to a specific job posting using your tagged master library of projects and experience, and report keyword matches and gaps. Also builds the library from an existing resume.
---

# Tailor resume to a job posting

Builds a one-page, job-specific resume from the user's **master library** (a Markdown
file holding every project, job and skill, tagged by theme) in a LaTeX template, then
reports which posting keywords it covers and which it can't. If the user has no library
yet, it builds one with them first.

## Inputs

1. **Master library** (`master-library.md`). Use an uploaded or attached file named
   `master-library*.md`, or one in the project's files. If there isn't one, go to
   **Setup** below before anything else.
2. **Job posting.** Pasted text, an uploaded file, or a URL (fetch it). For a general
   application with no posting (e.g. a company careers profile), ask which kind of role
   they're aiming for and use that company's typical requirements for it, saying so.
3. **LaTeX template.** Use the `template:` file the library names, or an uploaded `.tex`
   resume. Otherwise use the default template at the end of this skill.
4. **Today's date**, for the coursework date rules.

## Ground rules (these override everything else)

- **Only facts in the library.** No new skills, tools, metrics, team sizes, users,
  outcomes or responsibilities, even if the user asks to "make it sound better" or
  "embellish." Strengthen wording within the facts, and ask for real details that would
  make a bullet stronger. Rewording is fine; inventing is not. Interviewers ask about
  every bullet.
- **Obey every `note:` in the library.** Notes record limits such as "contribute to is
  the ceiling", "personal tool, no user base", "no database", "never quote overall
  coverage". They are as binding as these rules.
- **Skip anything marked `planned`, `TODO`, or `CONFIRM`.**
- **Coursework dates.** An item with a future-term status appears only once that term
  has started, suffixed " (in progress)". Before then, leave it off. Once it has ended,
  drop the suffix.
- **Respect "never show" choices** in the library (e.g. GPA).
- **Every bullet stands on its own.** No "the bot" or "the project above".
- **One page.** Always.

## Setup: building the master library (first run only)

1. Ask for their current resume (`.tex`, PDF or Word) and, if they have it, the `.tex`
   source so outputs match their look.
2. Create `master-library.md` in the format of the **Library format** section below:
   one entry per project, job and activity, each with an id, `tags`, `tech-pool`, and
   bullets with ids, tags and one or two `alt:` phrasings (same facts, different
   emphasis).
3. Add `TODO` questions where a detail would strengthen a bullet: team size, their own
   part in team work, test counts, metrics, tools used. Ask them in small batches.
   If they share a public repo link or a zip, read it to verify facts (test counts,
   tech stack) and record them as `facts:`. For team projects, always ask which parts
   they personally built; the repo alone can't tell.
4. Ask which focus areas they want (e.g. AI/ML, Systems, Backend, Frontend, DevOps,
   Data, General) and write a **Profiles** section into the library (format below).
   Always include a `general` fallback.
5. Save the library and tell them to keep it as their main copy: every resume comes
   from it, and new facts go into it.

## Workflow

### 1. Read the posting
Pull out: job title, company, must-have and nice-to-have skills, the 8–15 most
important keywords, and whether it values leadership/teamwork. Note the posting's exact
wording so bullets can mirror it when the library fact is the same thing (posting says
"unit testing", library says "pytest suite": "unit tested with pytest" is fine).

### 2. Pick a profile
Score each profile in the library by how many of its `triggers` appear in the posting,
must-haves counting double. Pick the highest. Use `general` when no profile clearly
leads (top two within ~20%) or the role is generic. State the choice in one line.

### 3. Select content
Start from the profile's defaults, then adjust for the posting:
- **Projects:** 4–5. Rank by how many posting keywords each entry's tags, tech line and
  bullets hit; break ties by the profile's order, then recency.
- **Bullets:** 1–3 per project, highest keyword overlap first. Pick between the main text
  and its `alt:` versions to match the posting's emphasis.
- **Tech line** (italic, right of the role): 3–5 items from the entry's `tech-pool:`,
  posting keywords first.
- **Skills:** three lines (Languages; Frameworks & Libraries; Tools & Platforms) from the
  skills pool, posting keywords first, then the profile's order. Drop irrelevant items
  (keep at least 5 per line).
- **Coursework:** the profile's list after the date rule, 4–7 items, topic names only.
- **Work experience:** keep real jobs even if non-technical; trim to one bullet each when
  space is tight.
- **Activities:** keep what fits; lead with leadership items when the posting values them.

### 4. Write the LaTeX
Fill the template exactly: same preamble and macros, same section order. Escape special
characters in all text: `&` → `\&`, `%` → `\%`, `$` → `\$`, `#` → `\#`, `_` → `\_`,
`~` → `\textasciitilde{}`. Use `---` for an em dash and `--` for date ranges. Keep list
spacing tight; loose spacing between items reads as empty space.

Save as `<First>_<Last>_Resume_<Company>_<Role>.tex`.

### 5. Compile and check length
If `pdflatex` is available (install it if the environment allows), compile and check the
page count with `pdfinfo`. Render the page to an image and look at it. If over one page,
cut one step at a time and recompile: lowest-scoring third bullets, then coursework
(down to 4), then extra bullets on non-technical jobs, then the lowest-ranked project
(down to 4), then least relevant skills. If more than ~4 lines are empty at the bottom,
add back the best bullet that was cut.

If LaTeX isn't available, say the PDF wasn't compiled and that Overleaf (upload the
`.tex`, compile) will produce it.

### 6. Report
Deliver the `.tex` and PDF, then briefly:
- **Profile** chosen and why.
- **Matched keywords.**
- **Gaps:** posting keywords the library has nothing for. Ask whether they have that
  experience but it's missing from the library, or it's a true gap.
- **Cuts:** what was left out to fit one page.
- Remind them to rename the file to `<First>_<Last>_Resume.pdf` before uploading.

When they add a fact or approve a new wording, save it back to `master-library.md`
(with tags, id and alt) so future resumes get it.

## Library format

```markdown
# Master Resume Library: <Name>

## Header
- name: <Full Name>
- phone: <optional>
- email: <email>
- github: <optional>
- linkedin: <optional>
- template: <optional path to their .tex>

## Education
### <School>
- degree: <Degree — Major>
- dates: Expected <Year>
- coursework-pool:
  - <Course topic> `tag` `tag`
  - <Course topic> `tag` — status: <Term Year> (future term)
- never show: GPA            # optional

## Technical skills pool
- **Languages:** Python `python` `ai`, C++ `cpp` `systems`, ...
- **Frameworks & Libraries:** ...
- **Tools & Platforms:** ...

## Projects
### P1: <Project name>
- role: <Role>
- dates: <Mon Year – Mon Year>
- tags: `tag` `tag`
- tech: <default tech line>
- tech-pool: <all tech they may list>
- facts: <verified details: team size, test counts, what they personally built>
- bullets:
  - **P1-1** `tag` `tag` — <bullet text>
    - alt: <same facts, different emphasis>
  - **P1-2** ...
- note: <limits, e.g. "contribute to is the ceiling; never say built">
- TODO: <open question>

## Work experience
### W1: <Employer>
- role / dates / location / tags / bullets as above

## Activities & interests
- **A1** `tag` — **<Org>** — <description>

## Profiles
### <id> — <Name, e.g. Backend / Java>
- triggers: <posting words that point to this profile>
- lead tags: `tag` `tag`
- projects (default order): P2, P1, P4, ...
- bullet picks: P2-1, P2-2 · P1-1 · ...
- languages line order: ...
- coursework: ...
- activities: A2 first
### general — General (fallback)
- use when: no profile clearly wins, or the role is generic
```

## Default LaTeX template

Use when the user has no template of their own. Fill the `<...>` parts; drop the phone
or links the user doesn't give.

```latex
%-------------------------
% Resume template
% Compile with: pdflatex resume.tex
%-------------------------

\documentclass[letterpaper,10pt]{article}

\usepackage[empty]{fullpage}
\usepackage{titlesec}
\usepackage[usenames,dvipsnames]{color}
\usepackage{enumitem}
\usepackage[hidelinks]{hyperref}
\usepackage{tabularx}
\usepackage[T1]{fontenc}
\usepackage{lmodern}
\input{glyphtounicode}
\pdfgentounicode=1

% ---------- Page layout ----------
\addtolength{\oddsidemargin}{-0.55in}
\addtolength{\evensidemargin}{-0.55in}
\addtolength{\textwidth}{1.1in}
\addtolength{\topmargin}{-0.6in}
\addtolength{\textheight}{1.2in}

\urlstyle{same}
\raggedbottom
\raggedright
\setlength{\tabcolsep}{0in}

% ---------- Section formatting ----------
\titleformat{\section}{
  \vspace{-4pt}\scshape\raggedright\large
}{}{0em}{}[\color{black}\titlerule \vspace{-5pt}]

% ---------- Custom commands ----------
% Two-column heading line: \resumeSubheading{Left bold}{Right}{Left italic}{Right italic}
\newcommand{\resumeSubheading}[4]{
  \vspace{-1pt}\item
    \begin{tabular*}{0.97\textwidth}[t]{l@{\extracolsep{\fill}}r}
      \textbf{#1} & #2 \\
      \textit{\small #3} & \textit{\small #4} \\
    \end{tabular*}\vspace{-6pt}
}

% Bullet item
\newcommand{\resumeItem}[1]{\item\small{#1 \vspace{-2pt}}}

% List wrappers
\newcommand{\resumeSubHeadingListStart}{\begin{itemize}[leftmargin=0.15in, label={}]}
\newcommand{\resumeSubHeadingListEnd}{\end{itemize}}
\newcommand{\resumeItemListStart}{\begin{itemize}[leftmargin=0.3in]}
\newcommand{\resumeItemListEnd}{\end{itemize}\vspace{-5pt}}

\begin{document}

%-----------HEADER-----------
\begin{center}
  {\Huge \scshape <Full Name>} \\ \vspace{3pt}
  \small
  <phone> $|$
  \href{mailto:<email>}{<email>} $|$
  \href{https://<github>}{<github>} $|$
  \href{https://<linkedin>}{<linkedin>}
\end{center}

%-----------EDUCATION-----------
\section{Education}
\resumeSubHeadingListStart
  \resumeSubheading
    {<School>}{<Expected Year>}
    {<Degree --- Major>}{}
    \resumeItemListStart
      \resumeItem{\textbf{Relevant Coursework:} <courses>}
    \resumeItemListEnd
\resumeSubHeadingListEnd

%-----------TECHNICAL SKILLS-----------
\section{Technical Skills}
\begin{itemize}[leftmargin=0.15in, label={}]
  \small{\item{
    \textbf{Languages:} <...> \\
    \textbf{Frameworks \& Libraries:} <...> \\
    \textbf{Tools \& Platforms:} <...>
  }}
\end{itemize}

%-----------TECHNICAL PROJECTS-----------
\section{Technical Projects}
\resumeSubHeadingListStart
  \resumeSubheading
    {<Project name>}{<dates>}
    {<role>}{<tech line>}
    \resumeItemListStart
      \resumeItem{<bullet>}
    \resumeItemListEnd
\resumeSubHeadingListEnd

%-----------WORK EXPERIENCE-----------
\section{Work Experience}
\resumeSubHeadingListStart
  \resumeSubheading
    {<Employer>}{<dates>}
    {<role>}{<location>}
    \resumeItemListStart
      \resumeItem{<bullet>}
    \resumeItemListEnd
\resumeSubHeadingListEnd

%-----------ACTIVITIES & INTERESTS-----------
\section{Activities \& Interests}
\begin{itemize}[leftmargin=0.15in, label={}, itemsep=0pt, parsep=0pt, topsep=2pt]
  \small
  \item \textbf{<Activity>} --- <description>
\end{itemize}

\end{document}
```
