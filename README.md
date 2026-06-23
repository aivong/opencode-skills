# OpenCode Skills

A collection of reusable [opencode](https://opencode.ai) skills — modular instruction sets that the opencode CLI loads on demand to handle specific tasks.

Each skill is a self-contained directory under `skills/<skill-name>/` containing a `SKILL.md` (the main instructions) and optional `references/` (supporting material). Drop a directory into your opencode skills location to install.

## Installation

### Per-user (recommended)

```bash
# Clone this repo
git clone https://github.com/<owner>/opencode-skills.git

# Symlink the skills you want into your opencode skills dir
ln -s "$PWD/opencode-skills/skills/pr-description-alignment" \
      "$HOME/.config/opencode/skills/pr-description-alignment"
```

On Windows, use a directory junction or just copy:

```powershell
Copy-Item -Recurse `
  "C:\Users\aivon\dev\opencode-skills\skills\pr-description-alignment" `
  "$env:USERPROFILE\.config\opencode\skills\pr-description-alignment"
```

### Per-project (team-shared)

Copy the desired skill into `.opencode/skills/<skill-name>/` (or `.agents/skills/`) inside your repo and commit it. opencode auto-discovers skills from these locations.

## Available skills

| Skill | Description |
|---|---|
| [pr-description-alignment](skills/pr-description-alignment/SKILL.md) | Verify a pull request's changes actually achieve what its description claims. Detects scope creep, misaligned descriptions, and missing verifications before merging. |

## Adding a new skill

1. Create `skills/<your-skill>/SKILL.md` with proper frontmatter:
   ```markdown
   ---
   name: your-skill
   description: >
     Trigger phrases and a one-line description. opencode uses this
     to decide when to load the skill.
   ---

   # Your Skill Title

   Instructions go here.
   ```
2. Add supporting material under `skills/<your-skill>/references/`.
3. Update the table above.

## License

MIT — see [LICENSE](LICENSE).
