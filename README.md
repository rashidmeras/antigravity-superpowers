# Superpowers for Google Antigravity

An installable **Google Antigravity** plugin bundling the **19 core Superpowers workflow skills**, adapted for native Antigravity tools (`lookup_skill`, `get_skill_resources`, `update_steps`, `invoke_subagent`, and `define_subagent`).

## Installation

### Local Machines (Antigravity CLI, Desktop App & IDE)

Install as a plugin in one command from any machine with the Antigravity CLI (`agy`):

```bash
agy plugin install https://github.com/rashidmeras/antigravity-superpowers
```

Verify installation:

```bash
agy plugin list
```

#### Alternative: Manual Global Skills Setup

If you prefer loading skills directly without the plugin wrapper, clone the repo and copy `skills/*` into your personal Antigravity skills folder:

```bash
git clone https://github.com/rashidmeras/antigravity-superpowers.git /tmp/antigravity-superpowers
mkdir -p ~/.gemini/config/skills
cp -R /tmp/antigravity-superpowers/skills/* ~/.gemini/config/skills/
```

### Remote Agents (Web, Mobile, App on Remote)

Personal skills in Remote Agents are synced to your Google Account (managed under **Plugins > Skills**), or you can attach any GitHub repository that commits skills under `.agents/skills/`.

## Included Skills (19)

### Testing (3)
- **`test-driven-development`** — Strict RED-GREEN-REFACTOR cycle before implementation code
- **`condition-based-waiting`** — Replace arbitrary sleep/timeouts with condition polling (includes `example.ts`)
- **`testing-anti-patterns`** — Avoid testing mocks, test-only production pollution, and blind mocking

### Debugging (4)
- **`systematic-debugging`** — Four-phase root cause investigation before proposing fixes
- **`root-cause-tracing`** — Trace errors backward through the call stack (includes `find-polluter.sh`)
- **`verification-before-completion`** — Require fresh verification evidence before claiming completion
- **`defense-in-depth`** — Multi-layer data validation so invalid states become structurally impossible

### Collaboration & Workflow (9)
- **`brainstorming`** — Refine rough ideas into validated designs before writing code
- **`writing-plans`** — Break designs into bite-sized, exact implementation tasks
- **`executing-plans`** — Execute plans in controlled batches with review checkpoints
- **`dispatching-parallel-agents`** — Dispatch concurrent subagents for 3+ independent failures
- **`requesting-code-review`** — Dispatch a code-reviewer subagent between tasks/before merge (includes `code-reviewer.md`)
- **`receiving-code-review`** — Evaluate review feedback with technical rigor before implementing
- **`using-git-worktrees`** — Create isolated git worktrees with safety verification
- **`finishing-a-development-branch`** — Verify tests and guide merge, PR, or cleanup decisions
- **`subagent-driven-development`** — Execute plan tasks via fresh subagents with review gates

### Meta (3)
- **`using-superpowers`** — Mandatory skill-checking and `update_steps` checklist discipline
- **`writing-skills`** — TDD approach to authoring and refining agent skills (includes reference docs)
- **`testing-skills-with-subagents`** — Pressure-test skills with subagents to close rationalization loopholes

## Updating

To update on a local machine:

```bash
agy plugin uninstall superpowers
agy plugin install https://github.com/rashidmeras/antigravity-superpowers
```

## Attribution & License

Adapted from [olsonbd/superpowers-antigravity](https://github.com/olsonbd/superpowers-antigravity) and [obra/superpowers](https://github.com/obra/superpowers) by Jesse Vincent. Licensed under the [MIT License](./LICENSE).
