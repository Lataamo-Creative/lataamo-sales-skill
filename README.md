# Lataamo Sales skill

An [Agent Skill](https://agentskills.io) for **Lataamo Sales**, the app where Lataamo Creative keeps its
private client spaces, presentations made from templates, events, the shared slide library and viewing
analytics.

The app's own connector (`https://sales.lataamoapp.com/mcp`) tells an AI assistant what each tool does.
This skill adds how Lataamo works: which client and space to work in, that the assistant prepares drafts
and a person publishes them, Finnish and English for everything a client reads, checking a deck in the
browser, never naming the tool on the client's side, using the library's slides for Lataamo's own facts,
and where those facts come from.

It is for members of the Lataamo team. It holds no client data, no passwords and no tokens, and runs no
code: it is instructions only.

For Lataamo Creative's internal use. No licence is granted to reuse it.

## What is in it

```
lataamo-sales/
├── SKILL.md                    the working habits, and which reference to open when
├── references/
│   ├── presentations.md        making, changing, translating and checking a deck
│   ├── events.md               events in a space, and the event playbook meeting
│   ├── slide-library.md        library slides in decks, writing them, and locks
│   ├── analytics.md            reading and reporting who looked at what
│   └── writing-fi-en.md        writing Finnish and English for Lataamo's clients
└── evals/                      test cases (not needed to use the skill)
```

## Before you install: connect the app

The skill helps only when your assistant is connected to Lataamo Sales. In the workspace, open your
picture, then **Account, Connectors**: it has the steps for each assistant, with the address filled in.
In short, add `https://sales.lataamoapp.com/mcp` as a connector in your assistant, sign in with your
Lataamo account and press **Allow**. Never paste a token into a chat.

## Install

Pick the part for your assistant. Steps marked **(checked)** were compared with the product's own
documentation on 16.12.2026; steps marked **(not checked)** could not be confirmed there.

### Claude Code (and other coding assistants that read a skills folder)

For yourself, on every project **(checked)**:

```sh
git clone https://github.com/Lataamo-Creative/lataamo-sales-skill.git
mkdir -p ~/.claude/skills
cp -R lataamo-sales-skill/lataamo-sales ~/.claude/skills/
```

To get updates later, `git pull` in the clone and copy the folder again, or link it once instead of
copying: `ln -s "$PWD/lataamo-sales-skill/lataamo-sales" ~/.claude/skills/lataamo-sales`.

Claude Code notices a new skill in `~/.claude/skills/` in a running session; if it does not show up,
run `/reload-skills` **(checked)**. For one project only, put the folder in that project's
`.claude/skills/` instead **(checked)**.

### Claude app (claude.ai on the web, Claude Desktop)

The app takes a skill as one zip file whose top folder is the skill folder **(checked)**. Make it from
the clone (the tests are left out, as the app does not need them):

```sh
cd lataamo-sales-skill
zip -r lataamo-sales.zip lataamo-sales -x 'lataamo-sales/evals/*'
```

Do not use GitHub's "Download ZIP" button for this: that zip has the repository's folder on top, and
the app needs `lataamo-sales/` on top. **(not checked: a ready zip or `.skill` file on the repository's
Releases page, so that nobody needs to build it; none is published yet.)**

For yourself **(checked)**:

1. Turn on code execution: **Settings, Capabilities, "Code execution and file creation"** (called
   "Create and edit files" in newer settings). Skills need it.
2. Click **Plugins** in the sidebar (or go to claude.ai/plugins), then **Add, Upload plugin**, and choose
   `lataamo-sales.zip`. If your sidebar still shows **Customize**, go to **Customize, Skills, +,
   Create skill, Upload a skill**.
3. Make sure the skill is switched on in your list of skills.

For the whole team, by an owner of a Team or Enterprise organization **(checked)**:

1. **Organization settings, Plugins & skills**, tab **Policy**: turn on code execution and file
   creation, and Skills.
2. In **Plugins & skills**, click **Add, Upload a skill** and choose `lataamo-sales.zip`. It appears for
   everyone in the organization at once; each member can switch it off for themself.

**(not checked)** One help article says a skill's description may be at most 200 characters in the
app, while the Agent Skills format and Anthropic's API allow 1,024. This skill's description is longer
than 200. If the upload is refused for that reason, tell the maintainers.

### Codex

Codex reads skills from `~/.agents/skills` for you, and `.agents/skills` in a repository
**(checked)**:

```sh
mkdir -p ~/.agents/skills
cp -R lataamo-sales-skill/lataamo-sales ~/.agents/skills/
```

Restart Codex if the skill does not appear **(checked)**.

### Gemini CLI

**(checked)**:

```sh
gemini skills install https://github.com/Lataamo-Creative/lataamo-sales-skill.git --path lataamo-sales
```

It installs for you (`--scope user`, the default); `--scope workspace` installs for one project.

### Other assistants

Any assistant that reads the open [Agent Skills format](https://agentskills.io/specification) takes the
`lataamo-sales` folder as it is: copy it into the folder where that assistant looks for skills. Many
also read `~/.agents/skills/`. **(not checked: Antigravity, ChatGPT and Cursor, whose skill folders or
upload steps were not confirmed in their documentation.)**

## Keeping it right

The app's connector is the contract: its instructions and tool descriptions say what the tools do, and
they change with the app. This skill holds only Lataamo's way of working on top of them. When the app
changes what an assistant does, update both in the same round, and run the tests in `lataamo-sales/evals/`
with and without the skill before publishing a new version.
