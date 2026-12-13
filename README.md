# claude-skills

A `github` skill for Claude: the AI can do GitHub work with `git` and `gh`, but must ask before anything that deletes or overwrites data.

The skill is in [`.claude/skills/github/SKILL.md`](.claude/skills/github/SKILL.md).

## Install

- **One computer (Claude Code):** copy the folder `.claude/skills/github` to `~/.claude/skills/`.
- **One repository (including cloud sessions):** copy the same folder into that repository under `.claude/skills/`, then commit it.
- **All cloud sessions:** zip the `github` folder and upload it at https://claude.ai/customize/skills.

Start a new session after installing.

## Note

The skill is a set of instructions for the AI, not an enforced lock. To block commands for certain, use permission settings or hooks as well.

Never put tokens, passwords or webhook URLs in this repository.

## ภาษาไทย

สกิล `github` ให้ AI ทำงาน GitHub ได้ แต่คำสั่งที่ลบหรือเขียนทับข้อมูลต้องขอผู้ใช้ก่อน AI จะตอบเป็นภาษาที่คุณพิมพ์

## License

[MIT](LICENSE)
