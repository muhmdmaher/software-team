---
name: team-office
description: Create your own private Software Team Office - a live page where you watch the software team (8 members) work during /team runs, chat with them, leave notes and see past projects - and connect /team to it. Run once per person.
disable-model-invocation: true
---

Set up the user's own **Software Team Office** and connect `/team` to it.

The page template is `office.html` in this skill's base directory (shown above as "Base directory for this skill").

## 1. Check for an existing office
Read the user's global memory file `~/.claude/CLAUDE.md` (on Windows `%USERPROFILE%\.claude\CLAUDE.md`). If it already has a line starting with `Team office board:` followed by a claude.ai link, tell the user they already have an office, give them the link, and stop. Do not create a second one unless the user asks for a new one.

## 2. Publish the office as the user's own artifact
1. Copy `office.html` from this skill's base directory into your scratchpad directory (the Artifact tool publishes files from the working directory or the scratchpad). Do not modify it.
2. Publish it with the `Artifact` tool (load it with ToolSearch if needed): `file_path` = the copied file, `icon` = "users", `description` = "A live office where my software team works during /team runs.", and exactly these capabilities:
   `{"db": {"rules": [{"path": "", "read": "view", "write": "admin"}]}, "sample": {}, "user": {}}`
3. Note the artifact URL from the result.

If the Artifact tool is not available here, tell the user the office needs the Claude app (Code tab or Cowork) with Artifacts turned on, and stop.

## 3. Put the team at their desks
With the `ArtifactData` tool (load it with ToolSearch if needed), one `batch` on the new URL that creates (no `if_version`, these are new):
- Collection `agents`, one document per member: `requirements-analyst`, `backend-engineer`, `ui-ux-engineer`, `code-reviewer`, `qa-tester`, `devops-engineer`, `technical-writer`, `video-producer`. Each: `{"status": "idle", "task": "", "updatedAt": "<ISO time now>"}`.
- Collection `office`, doc `state`: `{"project": "", "request": "", "phase": 0, "updatedAt": "<ISO time now>", "log": [{"t": "<ISO time now>", "who": "Team Lead", "text": "Office is open. Run /team to start a project"}]}`.

Then do one `list` of collection `agents` to confirm the 8 documents are there.

## 4. Connect /team to it
Append this line to `~/.claude/CLAUDE.md` (create the file if it does not exist; never remove anything already in it):

```
Team office board: <the artifact URL>
```

`/team` reads this line and updates the office during every run.

## 5. Tell the user (short and plain)
- The office link, and that it is private: only they can open it until they share it from the page's Share menu.
- Open it next to Claude while `/team` runs to watch the team work.
- Click any team member to see their job description; use the chat to ask them questions or leave a note for the Team Lead.
- The first time they ask a question, the page may ask permission to use Claude.
