# Software Team for Claude Code

A full AI software team that works inside Claude Code. You describe what you want; the team plans it, builds it, reviews it, tests it and documents it.

| Member | What it does |
|---|---|
| Requirements Analyst | Turns your idea into a clear spec and asks the right questions |
| Backend Engineer | Builds APIs, data and business rules |
| UI/UX Engineer | Builds the screens people use |
| Code Reviewer | Reads the code to catch bugs and security problems |
| QA Tester | Uses the app like a real user and tries to break it |
| DevOps Engineer | Installs the app, keeps it running and backed up |
| Technical Writer | Writes user and admin guides (English/Arabic, Word/PDF) |
| Video Producer | Makes animated videos on any topic (MP4) |

## Install (2 commands in Claude Code)

```
/plugin marketplace add OWNER/REPO
```

```
/plugin install software-team@software-team
```

Replace `OWNER/REPO` with this repository's GitHub path (for example `jane/software-team`).

## Use

- **Run the whole team on a feature:** `/team Add an Excel export of KPI scores for HR managers`
  The team sizes the job (small, medium, large), stops after the plan for your approval, then builds, reviews and tests.
- **Call one member:** "Use the qa-tester to test the login page."
- **Watch your team work (optional):** run `/team-office` once. It creates your own private live office page and connects `/team` to it. Needs the Claude desktop app with Artifacts.

## Good to know

- Everything runs on **your own** Claude account and computer, using your own usage.
- Nothing from the author's account, projects or office is included: the office template starts empty.
- The Video Producer's voiceover needs your own ElevenLabs connection and spends your ElevenLabs credits; it asks before generating.
- The team can be wrong: always review the spec it asks you to approve and the final report.

## Requirements

- Claude Code (desktop app Code tab, terminal or IDE extension) with a Claude plan that includes it.
