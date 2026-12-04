# Claude Skills

Custom [Agent Skills](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) I've built for Claude. A skill is a folder of instructions, plus optional reference files and scripts, that Claude loads when a task calls for it. Claude always sees the skill's short description. It reads the full instructions only when the skill triggers, and it opens the reference files only when it needs them. This loading pattern is called progressive disclosure, and it keeps Claude's context small.

## Skills

### [interview-answer-coach](./interview-answer-coach)

Turns real engineering experience into clear, spoken interview answers.

Many engineers have done the work but describe it in task-level language ("I fixed the timeout check"). Interviewers listen for different terms ("root-cause analysis, client/server session state"). This skill closes that gap:

- **Translates** the candidate's own wording into the terms an interviewer is listening for, and shows the mapping so the candidate learns the pattern
- **Separates ownership** into what the candidate decided, what they executed, and what was set above them, so the answer holds up under follow-up questions
- **Drafts a spoken answer of 60 to 120 seconds** that opens with a direct headline and ends on a measurable result
- **Predicts follow-up questions** and offers role-play practice
- **Scores a draft answer** on headline, specificity, ownership, vocabulary, and result, then revises it without inflating any claims

**Structure**
```
interview-answer-coach/
├── SKILL.md                  # trigger description + coaching workflow
└── references/
    └── story-bank.md         # the candidate's project stories (template here)
```

Claude reads `story-bank.md` only when it needs to pick a story.

## Using a skill

- **Claude apps:** zip the skill folder and upload it under Settings → Capabilities → Skills.
- **Claude Code:** copy the folder into `~/.claude/skills/` for all your projects, or into `.claude/skills/` inside a single project.

Fill in `references/story-bank.md` with your own stories before you use the interview coach.
