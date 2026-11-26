# Software Team plugin

A complete AI software team for Claude Code and Claude Cowork.

| Member | Role |
|---|---|
| requirements-analyst | Turns a business need into a spec with roles, screens, rules, edge cases and acceptance criteria |
| backend-engineer | APIs, database, business rules, import/export |
| ui-ux-engineer | Screens, layout, accessibility, polish (uses the `impeccable` skill if installed) |
| code-reviewer | Read-only review for bugs, security and data-loss risks |
| qa-tester | Runs the app, tests flows and edge cases against the acceptance criteria |
| devops-engineer | Install, auto-start, backups, safe updates and rollback |
| technical-writer | User guide (English/Arabic), admin guide, README, release notes (Word/PDF) |
| video-producer | Animated videos on any topic (MP4), captions, optional English/Arabic voiceover |

## Usage

```
/team <describe the feature you want>
```

Runs: Plan (stops for your approval) -> Build -> Review -> Test -> Release (only if asked) -> short final report.

You can also call any member directly, e.g. "Use the qa-tester to test the login page."

## What's new in 1.4
- **Your own team office:** run `/team-office` once. It creates your own private live office page (8 desks, Now board, team chat, notes to the Team Lead, past projects) and connects `/team` to it, so you can watch your team work. Each person gets their own office; share it from the page's Share menu if you want others to watch.

## What's new in 1.3
- **New member: Video Producer.** Give it any topic (a policy, a process, an announcement, results, a tool demo) and it writes the script, shows it to you, then builds an animated video that exports to MP4, with captions and optional English/Arabic voiceover (ElevenLabs). It cannot film people or generate realistic AI footage.

## What's new in 1.2 (uses fewer tokens)
- **Cheaper models:** six members run on Sonnet; only the Code Reviewer keeps the session's model. Each member has a set effort level.
- **Job sizing:** `/team` classifies each request as Small, Medium or Large and runs only the steps that size needs. Small changes skip the team entirely.
- **Lean briefs:** agents get file paths instead of pasted files; review and re-test cover only what changed; minor items go to the final report instead of extra fix rounds.

## What's new in 1.1
- **Alerts:** the Team Lead sends a notification when it needs your approval, when someone is blocked, and when the project is done.
- **Project memory:** each project gets a short `CLAUDE.md` (stack, how to run it, conventions, lessons learned) so the team starts informed and doesn't repeat mistakes.

## Notes
- The UI/UX Engineer works best with the `impeccable` skill installed; without it, it still follows its own design rules.
- The Technical Writer uses the built-in docx and pdf skills for Word/PDF output.
