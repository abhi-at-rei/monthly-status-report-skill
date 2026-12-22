# Monthly Status Report skill

One file, [`SKILL.md`](SKILL.md), that teaches an AI agent to build a program's Monthly Status Report (MSR). Give the agent a folder with this month's weekly reports, plus last month's report, a Word template, or both. You get a Word draft with:

- a cover, key figures, a table that shows where each project stands, a release roadmap and native Word charts, all counted from the report's own text
- one section for each project, with everything that was open last month updated, closed or asked about
- highlighted placeholders such as `[update planned date]` where facts are missing, and a short list of questions at the end of each project
- Track Changes switched on for the reviewers

There is also a web app that uses the same method: the `monthly-status-report-app` repository. The app also makes weekly summaries, quarterly reviews, executive briefs and report types of your own.

## Use it

The agent needs to read files and run Python 3.9 or later. Nothing has to be installed.

- **Claude Code:** save the file as `.claude/skills/monthly-status-report/SKILL.md` in your project, or under `~/.claude/skills/` for all projects.
- **Claude apps:** upload `SKILL.md` as a skill in the settings.
- **Any other agent:** attach the file, or put it in the agent's instructions.

Then ask, for example:

> Create the monthly status report from the folder ~/Reports.

## What goes in the folder

| File | Needed? |
|---|---|
| This month's weekly or bi-weekly reports, in any subfolders | Yes |
| Last month's MSR (Word) | Recommended: open work can only be carried forward from it |
| A template (`.docx` or `.dotx` with "template" in its name) | Optional. The report then takes its headings, cover and styles from the template |
| Jira export, risk, issue or decision log (Excel or CSV) | Optional. Answers questions about old items |

You can name several folders, such as one synced SharePoint folder per project.

## What happens

1. **Prepare.** A helper program inside `SKILL.md` sorts the files by project and period, finds everything last month's report left open, and drafts every section that has no weekly report.
2. **Write.** The agent writes only the sections that have weekly reports, each from one short brief.
3. **Finish.** The helper checks that nothing from last month disappeared and that every ticket id, date and version is in a source. Then it builds the Word file.

Answer the questions with the agent, or send the draft to the project managers: the questions are in yellow tables. When the edited draft comes back, ask the agent what changed. It shows which facts the weekly reports should carry next time. Ask it to draw the charts again if dates, risks or tickets were edited.

## The design

The default is an executive design with the logo of your template or last month's report. The sections and headings stay yours. To keep the cover, fonts and colors of your own file, ask for "the look of the template"; the figures and charts are still added.

## Good to know

- The checks compare words, not meaning. A person still has to read the report.
- Pictures and PDF files are not read by the helper. The draft marks where a picture was.
- An agent that cannot run Python can follow the written steps by hand, without the automatic checks.
- The agent sends what it reads to its AI service. Use one that is approved for your reports, and never commit reports to this repository.
