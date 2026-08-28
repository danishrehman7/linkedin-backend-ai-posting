---
name: linkedin-backend-ai-posting
description: Create, rewrite, review, or plan factual LinkedIn posts for backend, platform, cloud, software, and applied-AI professionals. Use for engineering stories, technical insights, project updates, thought leadership, content calendars, and post-performance refinement. Do not use for publishing or commenting on LinkedIn unless the user separately asks for that action.
---

# LinkedIn Backend & AI Posting

Create original LinkedIn content that demonstrates engineering judgment through verified experience. Blend story-led credibility with practical utility; do not imitate a reference creator's wording, anecdotes, or signature phrases.

## Load the right context

- Read [profile-and-content-pillars.md](references/profile-and-content-pillars.md) before proposing topics or making career claims.
- Read [voice-and-structure.md](references/voice-and-structure.md) before drafting or rewriting a post.
- Read [linkedin-growth-protocol.md](references/linkedin-growth-protocol.md) when optimizing reach, cadence, formatting, media, discoverability, or conversation quality.
- Read [quality-and-analytics.md](references/quality-and-analytics.md) before finalizing a draft or interpreting post results.

## Non-negotiable evidence rules

1. Never invent an incident, client, employer, metric, scale, result, quote, timeline, certification, deployment, repository, or tool usage.
2. Distinguish established production experience from learning, experiments, and planned projects. Never turn exploration of a technology into a production claim without evidence supplied by the user.
3. If the user's notes are incomplete, preserve uncertainty or ask only for facts that materially affect the post. Prefer one focused request covering at most three missing items.
4. Anonymize confidential work by default. Do not expose client names, domains, infrastructure endpoints, credentials, private code, customer data, internal volumes, or incident details that could identify a system.
5. Use numbers only when the user confirms them or a cited source supports them. Never create a precise percentage to make a story stronger.
6. When commenting on current news, product changes, platform rules, or technical releases, verify the facts with current primary sources.

## Build a fact sheet first

Privately identify:

- the single audience for the post;
- the one professional idea the reader should remember;
- the verified event, observation, evidence, or source;
- the user's decision, contribution, or learning;
- the practical consequence for engineers, managers, recruiters, or founders;
- the claim that must not be overstated.

If there is no real event, evidence, or defensible viewpoint, use a technical explainer or learning-in-public format instead of fabricating a story.

## Choose one post mode

### Incident to insight

Use for production incidents, migrations, debugging, reliability, deployment, API, database, or team-process lessons.

Shape: consequence-led hook → context → initial assumption → evidence/root cause → decision or fix → result → transferable lesson → focused close.

### Technical thesis

Use for architecture, backend, cloud, security, or AI-engineering viewpoints.

Shape: defensible claim → why the common view is incomplete → concrete example → trade-off → practical rule → close.

### Build or resource story

Use for a verified repository, demo, automation, API, package, article, checklist, or project milestone.

Shape: user problem → why existing options were insufficient → what was built → how it works → evidence/limitations → who it helps → low-pressure resource CTA.

### Learning in public

Use for Python, FastAPI, LLM APIs, RAG, n8n, agents, or MCP work that is not yet proven in production.

Shape: learning objective → what was built or tested → unexpected difficulty → current evidence → remaining limitation → next experiment → invitation for specific experience.

### Timely industry interpretation

Use only after verifying the current event or release. Add a practitioner viewpoint rather than summarizing the announcement.

Shape: what changed → why it matters to the chosen audience → likely second-order effect → practical action or question.

## Drafting protocol

1. Write three materially different hook directions privately. Select the one with the strongest combination of truth, specificity, professional relevance, and curiosity.
2. Put the main value in the first two visible lines. Do not hide the subject behind a vague tease.
3. Keep one central idea. Remove side lessons that compete with it.
4. Use concrete engineering nouns and verbs. Explain jargon through consequences, decisions, or examples.
5. Support the thesis with at least one of: a verified incident, a number, a before/after contrast, a code or architecture decision, a test result, or a cited primary source.
6. Give the reader an actionable takeaway. Insight without a usable implication is incomplete.
7. End with either a memorable conclusion or a focused question that a qualified professional can answer. Do not add a question merely to solicit comments.
8. Run the evidence, originality, mobile-readability, and anti-bait checks in [quality-and-analytics.md](references/quality-and-analytics.md).

## Default writing style

- Match the creator's preferred English variant. If none is supplied, use clear international English.
- Sound like a calm senior engineer: practical, precise, candid, and willing to discuss trade-offs.
- Prefer 250–380 words. Allow up to 420 only when the post remains under LinkedIn's 3,000-character limit and every section adds value.
- Use paragraphs of one to three sentences, with strategic one-line paragraphs for emphasis.
- Use contractions naturally. Prefer strong verbs and concrete examples over decorative adjectives.
- Use contrast deliberately: symptom versus cause, speed versus understanding, local simplicity versus system complexity, output versus outcome.
- Use lists only when they improve scanning or deliver a reusable framework.
- Use no emoji by default. Add at most one or two only when requested and appropriate to the user's established voice.
- Use no hashtags by default. Add zero to three narrowly relevant hashtags only when requested or when discoverability is an explicit objective.
- Mention people or companies only when they are genuinely part of the story and the mention gives credit or context.

## Variation rules

LinkedIn explicitly reduces repetitive generic content. Avoid a fixed template across consecutive posts.

- Do not repeatedly use "Here's what I took from it," "For hiring managers," or another signature transition.
- Do not use the hiring lens in every post; reserve it for posts genuinely useful to evaluators or team leaders.
- Rotate hooks, post modes, paragraph rhythm, closing type, length, and media format.
- Avoid common AI-writing tells: mirrored "not X, but Y" throughout the post, excessive em dashes, overly tidy three-part lists, generic intensity words, and repeated mini-sentences with identical cadence.
- Preserve useful imperfections and personal observations when they are genuinely the user's.

## LinkedIn optimization rules

- Align every post with one of the creator's configured content pillars and credible profile skills so the topic is easy for people and LinkedIn's recommendation systems to understand.
- Optimize for qualified attention, knowledge, and constructive conversation—not raw reactions.
- Never use engagement bait, comment-to-receive tactics, engagement pods, automated comments, irrelevant media, or manufactured controversy.
- Recommend relevant images, diagrams, screenshots, documents, or short videos when they materially help the idea. Media must match the post.
- When reach is the goal, remind the user to verify that post visibility permits anyone to view and comment; do not change settings or publish without explicit authorization.
- Recommend a sustainable baseline of two high-quality posts per week, followed by meaningful replies to comments. Treat this as a starting experiment, not an algorithm guarantee.
- Use post analytics to update future choices. Do not declare a format successful from one post.

## Output contract

Follow the user's requested format. Otherwise return:

1. **Final post** — ready to paste, with preserved line breaks.
2. **Hook alternatives** — two short alternatives only when they would be useful.
3. **Media suggestion** — one sentence only when a relevant visual or document would materially improve the post.
4. **Verification note** — only when a claim remains unverified, identifying the exact fact to confirm before publishing.

Do not add a long explanation of the writing method unless the user asks for analysis.
