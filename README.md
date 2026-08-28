# LinkedIn Backend & AI Posting Skill

An installable [Claude Agent Skill](https://code.claude.com/docs/en/skills) for credible LinkedIn content by backend, platform, cloud, software, and applied-AI professionals.

It turns verified experience into original posts while protecting factual accuracy, confidentiality, and professional trust. It also includes current LinkedIn growth guidance, anti-engagement-bait rules, mobile formatting checks, and a simple analytics loop.

## What it can do

- Draft incident-to-insight engineering stories.
- Turn a technical opinion into a defensible thesis post.
- Present a repository, demo, resource, or build without overclaiming.
- Write honest learning-in-public updates.
- Review and rewrite an existing LinkedIn draft.
- Plan content pillars and a sustainable posting mix.
- Analyse post results across six to ten posts instead of chasing one viral outlier.

## Design principles

- No invented incidents, metrics, tools, results, or production claims.
- Established experience is separated from demonstrations and active learning.
- Confidential work is anonymised by default.
- The first two lines deliver the topic and value.
- Posts optimise for qualified attention and useful conversation, not raw reactions.
- Engagement bait, automated comments, pods, and irrelevant media are blocked.
- Reference creators inform the mechanics; their wording and stories are never copied.

## Installation

The skill lives in `skills/linkedin-backend-ai-posting/` (entry point `SKILL.md`, supporting protocols in `references/`). Pick whichever method fits how you use Claude.

### Option 1 — Claude Code plugin (recommended, one-time setup)

Inside any Claude Code session, run:

```text
/plugin marketplace add danishrehman7/linkedin-backend-ai-posting
/plugin install linkedin-backend-ai-posting@danishrehman7
```

Or from your terminal:

```bash
claude plugin install linkedin-backend-ai-posting@danishrehman7 --scope user
```

(If the marketplace is not added yet, run the `/plugin marketplace add` step first inside Claude Code.)

The skill is then available in every project, and plugin updates arrive when you run `/plugin marketplace update danishrehman7`.

### Option 2 — Claude Code personal skill (available in all your projects)

Copy the skill folder into `~/.claude/skills/`:

**macOS / Linux**

```bash
git clone https://github.com/danishrehman7/linkedin-backend-ai-posting.git
mkdir -p ~/.claude/skills
cp -r linkedin-backend-ai-posting/skills/linkedin-backend-ai-posting ~/.claude/skills/
```

**Windows (PowerShell)**

```powershell
git clone https://github.com/danishrehman7/linkedin-backend-ai-posting.git
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills"
Copy-Item -Recurse linkedin-backend-ai-posting\skills\linkedin-backend-ai-posting "$env:USERPROFILE\.claude\skills\"
```

No git? Download the repo ZIP from GitHub (**Code → Download ZIP**), extract it, and copy the `skills/linkedin-backend-ai-posting` folder to the same location. Keep the folder structure intact — `SKILL.md` must sit directly inside the `linkedin-backend-ai-posting` folder next to `references/`.

### Option 3 — Claude Code project skill (shared with your team via git)

Copy the same folder into your repository at `.claude/skills/linkedin-backend-ai-posting/` and commit it. Everyone who clones the project gets the skill automatically.

```bash
mkdir -p .claude/skills
cp -r path/to/linkedin-backend-ai-posting/skills/linkedin-backend-ai-posting .claude/skills/
```

### Option 4 — Claude apps (claude.ai web, desktop, mobile)

1. Create a ZIP where the skill folder is at the top level of the archive:

   ```text
   linkedin-backend-ai-posting.zip
   └── linkedin-backend-ai-posting/
       ├── SKILL.md
       └── references/
   ```

   From this repo: zip the `skills/linkedin-backend-ai-posting` folder itself (not the whole repository, and not the loose files).

2. In claude.ai, open **Settings → Capabilities → Skills** (also reachable via Settings → Customize) and upload the ZIP.
3. Enable the skill. It then applies to your chats on web, desktop, and mobile.

### Option 5 — Claude API / Agent SDK

Custom skills can be uploaded through the Skills API (`POST /v1/skills`) and used with the code-execution container, and the Claude Agent SDK loads skills from a `skills/` directory in its workspace. See the [Agent Skills docs](https://docs.claude.com/en/docs/agents-and-tools/agent-skills) for current API details.

### Verify the install (Claude Code)

Run `/plugin list` (plugin install) or type `/linkedin` and check the skill appears in the slash-command suggestions. Repo authors can validate the plugin manifest with:

```bash
claude plugin validate .
```

## Usage

Once installed, the skill activates in two ways:

- **Automatically** — Claude reads the skill description and loads it whenever you ask for LinkedIn post help. Just write naturally: "Turn these incident notes into a LinkedIn post."
- **Explicitly** — invoke it by name in Claude Code:

```text
/linkedin-backend-ai-posting turn these verified incident notes into a LinkedIn post for engineering managers
```

Example prompts:

```text
Use the linkedin-backend-ai-posting skill to review this draft for factual integrity, clarity, mobile readability, and engagement bait.
```

```text
Use the linkedin-backend-ai-posting skill to plan eight posts across my established backend skills and the AI topics I am currently learning.
```

For the best result, provide the audience, verified facts, your contribution, the outcome, any confidentiality limits, and the claim you do not want overstated.

## Files

```text
linkedin-backend-ai-posting/
├── README.md
├── .claude-plugin/
│   ├── plugin.json          # Claude Code plugin manifest
│   └── marketplace.json     # Marketplace catalog for /plugin marketplace add
└── skills/
    └── linkedin-backend-ai-posting/
        ├── SKILL.md         # Skill entry point
        ├── agents/
        │   └── openai.yaml  # Optional interface metadata for OpenAI-compatible tools
        └── references/
            ├── profile-and-content-pillars.md
            ├── voice-and-structure.md
            ├── linkedin-growth-protocol.md
            └── quality-and-analytics.md
```

## Research basis

The voice protocol combines transferable mechanics from a 20-post public sample of Muhammad Zia and a public high-engagement comparison led by Addy Osmani. The growth protocol cites LinkedIn's own Help, Engineering, and editorial guidance. Benchmarks are dated snapshots, not reach guarantees.

This project is independent and is not affiliated with, endorsed by, or sponsored by LinkedIn or the referenced creators. LinkedIn is a trademark of LinkedIn Corporation.

## Privacy

This public release contains no private profile history, client information, domains, credentials, or personal project details. Add your context at use time; do not commit confidential source notes to a public repository.

## Licence

No open-source licence is included in this release. Before inviting modification or redistribution, add the licence that matches your intended permissions.
