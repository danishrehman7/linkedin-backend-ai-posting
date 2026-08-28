# LinkedIn Backend & AI Posting Skill

An installable AI writing skill for credible LinkedIn content by backend, platform, cloud, software, and applied-AI professionals.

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

## Install

Download or clone the repository and keep the full `linkedin-backend-ai-posting` folder intact. The entry point is `SKILL.md`; the files under `references/` provide the supporting protocols.

Import or place the folder in the skills location supported by your AI tool. If the tool accepts a ZIP upload, upload the release ZIP without removing the internal folder structure.

## Use

Invoke the skill as `$linkedin-backend-ai-posting` when explicit skill invocation is supported.

Example prompts:

```text
Use $linkedin-backend-ai-posting to turn these verified incident notes into a LinkedIn post for engineering managers.
```

```text
Use $linkedin-backend-ai-posting to review this draft for factual integrity, clarity, mobile readability, and engagement bait.
```

```text
Use $linkedin-backend-ai-posting to plan eight posts across my established backend skills and the AI topics I am currently learning.
```

For the best result, provide the audience, verified facts, your contribution, the outcome, any confidentiality limits, and the claim you do not want overstated.

## Files

```text
linkedin-backend-ai-posting/
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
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
