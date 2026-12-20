# tailor-resume

A [Claude](https://claude.ai) skill that turns one master list of everything you've
done into a one-page, job-specific LaTeX resume.

Give it a job posting. It picks your most relevant projects and bullets, fills in your
LaTeX template, makes sure everything fits on one page, and reports which keywords from
the posting it covered and which it couldn't. It never invents experience.

## How it works

```
master-library.md  ─┐
job posting        ─┼─►  tailor-resume  ─►  Resume.tex + Resume.pdf + keyword/gap report
resume template    ─┘
```

- **Master library:** a Markdown file with every project, job, course and skill you
  have, each tagged by theme (`python`, `backend`, `systems`, ...) and with alternate
  phrasings of each bullet. It holds far more than fits on a page.
- **Profiles:** presets in your library (for example AI/ML, Systems, Backend, General)
  that set which projects and skills lead for each kind of role.
- **The skill** reads the posting, picks a profile, chooses the 4–5 best-matching
  projects, mirrors the posting's wording where your facts allow, compiles, and trims to
  one page.

## Repository layout

| Path | What it is |
| --- | --- |
| `tailor-resume/SKILL.md` | The skill. This is what you install. |
| `templates/master-library-template.md` | Blank master library to start from. |
| `templates/resume-template.tex` | The default one-page LaTeX template (placeholders in `<...>`). |
| `examples/master-library-example.md` | A complete library for a fictional student, to show the format. |

## Install

**Claude app (web, desktop, mobile)**

1. Zip the skill folder:
   ```sh
   zip -r tailor-resume.zip tailor-resume
   ```
2. In Claude, open **Settings**, find **Skills**, and upload `tailor-resume.zip`.
3. Make sure it's turned on. It's then available in every chat on your account.

**Claude Code**

```sh
mkdir -p ~/.claude/skills
cp -r tailor-resume ~/.claude/skills/
```

## First run: build your master library

Prefer to start from an example? Copy `examples/master-library-example.md` or
`templates/master-library-template.md` and fill it in.

The master library (`master-library.md`) is the only source of facts for your
resumes. Everything on a tailored resume comes from it.

1. Start a chat and say something like *"Set up my resume library"*. Upload your current
   resume. If you have the `.tex` source, upload that too so the output matches your
   look.
2. Claude turns each project, job and activity into tagged entries, then asks follow-up
   questions: team sizes, which parts you personally built, test counts, tools. Answer
   whatever you can. Links to public repos help, since Claude can check facts against
   them.
3. Choose your focus areas (for example AI/ML, Systems, Backend, DevOps, plus General).
   Each becomes a **profile**: a preset choice of which projects and skills lead.
4. Download `master-library.md` and keep it somewhere safe. It's your main copy.

## Everyday use

Upload `master-library.md` (and your `.tex` template if you have one) along with a job
posting (pasted text, a file, or a link), and ask for a tailored resume. If you work
in a Claude Project, put the library in the project's files and you won't need to
upload it each time.

You get:
- a `.tex` file and, when LaTeX is available, a one-page PDF
- a short report covering which profile it used, matched keywords, **gaps** (things the
  posting asks for that your library doesn't have), and what was cut to fit one page

For a general application with no posting (like a company careers profile), say which
kind of role you're aiming for.

If the PDF wasn't compiled, upload the `.tex` to [Overleaf](https://www.overleaf.com)
and click Recompile.

Before uploading to an application, rename the file to `First_Last_Resume.pdf`.

## Keeping it accurate

- **It won't make things up.** Asking it to "make it sound more impressive" gets you
  stronger wording of real facts, never invented skills, numbers or responsibilities.
  Interviewers ask about every line.
- **Notes are rules.** Add a `note:` to any entry to set limits, for example
  `note: "contribute to" is the ceiling; never say I built it` or
  `note: personal tool, never imply users`.
- **TODO, planned and CONFIRM items are skipped** until you fill them in.
- **Future courses** with a status like `Spring 2027` only appear once that term starts,
  marked "(in progress)".
- **Answer the gaps.** When the report lists a gap you actually have experience in, tell
  Claude. It adds the fact to your library so every future resume gets it.

## Tips

- Put more in the library than fits on a page. That's the point: each resume picks the
  best 4–5 projects for that job.
- Give each bullet one or two `alt:` phrasings with the same facts and a different
  emphasis (for example, one testing-focused and one architecture-focused).
- Re-download your library after any session where it changed.

## Privacy

Your `master-library.md` and generated resumes contain personal information. The
included `.gitignore` keeps `master-library.md` and `*_Resume*` files out of commits,
so you can work inside a clone of this repo without publishing them by accident.

## License

[MIT](LICENSE)
