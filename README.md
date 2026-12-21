# Monthly Status Report skill

One file, [`SKILL.md`](SKILL.md), that teaches an AI agent to build a program's Monthly Status Report (MSR) from last month's report and this month's weekly reports. The result is a Word draft with Track Changes on, placeholders such as `[update planned date]` where facts are missing, and a list of questions at the end of each project.

There is also a web app that uses the same method: the `monthly-status-report-app` repository.

## Use it

The agent needs to read files and, ideally, run Python 3.9 or later. Nothing has to be installed.

- **Claude Code:** save the file as `.claude/skills/monthly-status-report/SKILL.md` in your project, or under `~/.claude/skills/` for all projects.
- **Claude apps:** upload `SKILL.md` as a skill in the settings.
- **Any other agent:** attach the file, or put it in the agent's instructions.

Then ask, for example:

> Create the November monthly status report from the folder ~/Reports.

The folder needs last month's MSR as a Word file and the weekly reports, in any subfolders. You can name several folders, such as one synced SharePoint folder per project. Jira exports and risk, issue or decision logs are optional and reduce the number of questions.

## What the agent does

1. Sorts the files by project and period, and asks you only about real doubts.
2. Writes each project from its own reports, in date order.
3. Carries last month's open work forward. Each item is updated, closed once, or asked about.
4. Checks every ticket id, date and version against the sources.
5. Builds the Word file from last month's report, so the layout stays the same.
6. Later, reads the project managers' tracked edits to learn what the weekly reports were missing.

The helper program inside `SKILL.md` does steps 1, 4, 5 and 6, so the results do not depend on the agent's memory. An agent that cannot run Python can still follow the written steps, without the automatic checks.

## Privacy

The agent sends what it reads to its AI service. Use one that is approved for your reports, and never commit reports to this repository.
