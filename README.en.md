# Personal brand plan with AI

[Español](README.md) | **English**

A system of Markdown files to build or improve your online presence as a professional with an AI agent (Claude Code, Codex, Gemini CLI or any other that can read and write files), without losing track across sessions or tools.

It works for any professional or creator: software development, data analysis, cybersecurity, design, 3D modeling, law, remote assistance, content creation or any other work you want people to know about.

**About the language:** the system files are written in Spanish, but that is not a barrier. The AI reads them in Spanish and talks to you, and writes your texts, in whatever language you choose during the first interview.

## Why it exists

Most professionals have more work done than anyone can see: university projects that were never published, pieces sitting in a folder, half-finished profiles. An AI agent can do much of that pending work, but improving an online presence takes weeks of separate sessions.

Each AI tool keeps its memory in its own way: you don't always know what it remembers, you can't review it and you can't take it to another tool. This system keeps the context in files that belong to you and that you can read: who you are, what you want to achieve, what was done, what is left and what you decided. Any agent reads them at the start and continues where the previous one left off, even if you change model, account or tool.

## What you can ask

- "Analyze my online presence and tell me what to improve."
- "I haven't published anything yet: where do I start?"
- "Review my CV and rewrite it for the role I'm aiming for."
- "What should my next project be so I'm taken seriously as a data analyst?"
- "I have a university project in this folder: get it ready to publish alongside my other projects."
- "These are my YouTube channel stats for the last quarter: what should I change?"
- "Is my Upwork profile set up well to win clients?"
- "Write the writeup for this challenge I finished, without exposing anything confidential."
- "What do you think of this person's portfolio? I want to use it as a reference."
- "Should I open an ArtStation account? What would I post?"

The AI analyzes, recommends and, with your approval, does the work. The decisions are always yours.

## How it works

What you ask fits one of four modes:

| Mode | When | What the AI does |
|---|---|---|
| **Onboarding** | The first time | Interviews you, reviews your channels and creates your profile |
| **Audit** | "Analyze my online presence" | Evaluates you against [fixed criteria](sistema/criterios.md) and proposes changes, new projects and new channels. You choose which ones go ahead |
| **Quick change** | Something small and clear | Explains how it will do it, waits for your approval and does it |
| **Phase** | Something that needs planning | Creates a phase with tasks, presents a plan, waits for your approval and executes it |

The same rule applies in all of them: **before implementing any improvement, the AI explains how it will tackle it and waits for your approval**, whether you proposed it or the AI did.

Other rules from the [protocol](sistema/protocolo.md):

- **You close each phase.** The AI leaves it "in review" and you decide.
- **Nothing goes out without your permission:** no new accounts, no posts, no commits. Before publishing anything, it shows you exactly what and where.
- **Confidentiality:** it won't propose publishing work from clients, employers or under a non-disclosure agreement.
- **Evidence before claims:** it invents nothing about you. If a skill you show has no work to back it up, it tells you and proposes how to get one.
- **Only what you asked for.** New ideas go to an inbox.

## What you get depends on your AI

This system gives the AI context, criteria and rules, but it doesn't add capabilities. The result depends on the tool you use:

- **The model.** A more capable one analyzes better, writes better and makes fewer mistakes. With a weak one the system still works, but the results will be poorer.
- **Its tools.** To review your profiles online it needs a browser or screenshots from you. To edit your CV, the CV must be in a format it can modify, such as Word or Markdown. To create images or video, your tool and your plan must include it.
- **Your data.** If it can't access your stats, it works with the screenshots or exports you give it. Without data, its recommendations are only a guide.

When something is beyond what your AI can do, it should tell you and propose another way, not pretend it did it.

## Structure

```
plan-marca-personal/
├── README.md · README.en.md
├── AGENTS.md · CLAUDE.md · GEMINI.md  ← the agent reads the protocol when it opens the folder
├── sistema/                ← the same for everyone; never holds personal data
│   ├── protocolo.md            ← how the AI works
│   ├── modos.md                ← onboarding, audit, quick change and phase
│   ├── criterios.md            ← what an online presence is evaluated on
│   ├── reglas-de-diseno.md     ← how any visual change is handled
│   └── plantillas.md           ← templates for your personal files
│
├── ejemplo/                ← a complete case with a fictional person (in Spanish)
│
│   ── what follows is created by the AI and is yours alone ──
├── perfil/                 ← who you are, preferences, channels, your audits and, in archivos/, your CV, stats and texts
├── fases/                  ← your board and your phases
└── BUZON.md · DECISIONES.md · BITACORA.md  ← inbox, decisions and session log
```

Your personal files are not published: `.gitignore` excludes them if you upload the folder with git. If you upload it another way, for example by dragging the files to a website, `.gitignore` won't protect you. Your AI does read them, like any file you give it.

Back up the folder so you don't lose them. If you'd rather keep them in a private git repository, remove those lines from `.gitignore` in that repository.

To see how it all looks in practice, check the [example](ejemplo/).

## Getting started

1. Download this repo (on GitHub, **Code → Download ZIP**) and unzip it into a folder of your own. If you use git, you can also clone it.
2. Open an AI agent in that folder, that is, an AI you allow to read and write the files in that folder: Claude Code, Codex, Gemini CLI, Cursor or another. Some, like the Claude desktop app, work without a terminal.
3. Tell it what you want. The first time, the agent will see you have no profile and will start with the interview.

If your agent doesn't read the instructions when it opens the folder, start with: "Read `AGENTS.md` and follow the protocol."

You can also use it in a chat such as Claude or ChatGPT by uploading these files to a project, but the chat can't modify the files in your folder. At the start of each conversation, also upload your personal files; at the end, the AI will give you the ones that changed so you can save them.

To update the system to a new version, replace `sistema/`, `ejemplo/`, the READMEs, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` and, if you haven't changed it, `.gitignore`. Your personal files are not touched.

## Limits

- The AI doesn't create accounts or publish for you: it proposes, and you create or approve.
- Some platforms forbid automating their use in their terms. On those, the AI prepares the changes and you apply them.
- Whatever the agent reads is sent to its provider under that tool's terms.
- The criteria are a guide, not a guarantee. The AI should check anything that depends on current data.

## License

[MIT](LICENSE)
