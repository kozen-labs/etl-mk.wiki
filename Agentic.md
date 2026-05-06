# 🤖 Agentic Mode — AI-Assisted Development with Kozen

When working in an AI-powered editor such as **VS Code with Claude Code**, **Cursor**, or
any environment that supports an agentic coding assistant, you can load pre-built Kozen
skills and agents that give the assistant specialised knowledge about `@kozen/etl-mk` and
the rest of the Kozen ecosystem.

These resources are maintained in the public repository:

> **[github.com/kozen-labs/agentic](https://github.com/kozen-labs/agentic)**

---

## 🌟 What are Kozen agentic resources?

The `kozen-labs/agentic` repository contains two types of artefacts:

| Type | What it is | Effect |
|---|---|---|
| **Skills** | Markdown reference files loaded into the assistant's context | The assistant instantly knows every env var, delegate pattern, CLI flag, and best practice for each Kozen module — no manual documentation lookup required |
| **Agents** | Specialised agent definitions wired to Kozen tasks | Automate repetitive tasks: scaffold a delegate, generate a `.env` file, validate a docker-compose, create a wiki page |

Skills and agents are designed to work with [Claude Code](https://claude.ai/code) but follow
open conventions that work with any assistant that supports a `.claude/` project configuration.

---

## 📦 Available skills

The following skills are published in `kozen-labs/agentic` and cover the modules in the
`@kozen/*` ecosystem:

| Skill | Module | Covers |
|---|---|---|
| `kozen-etl-mk` | `@kozen/etl-mk` | MK/KM pipelines, delegates, env vars, two-service Docker deployment, best practices |
| `kozen-secret` | `@kozen/secret` | Secret manager, AWS/MDB drivers, CLI and MCP tools |
| `kozen-trigger` | `@kozen/trigger` | Change stream triggers, delegate pattern, IoC integration |
| `kozen-engine` | `@kozen/engine` | Kozen runtime, IoC container, module loading, CLI |
| `kozen-iam-rectification` | `@kozen/iam-rectification` | IAM validation, role enforcement |
| `kozen-wiki-writer` | — | Generates and validates Kozen wiki pages from source code |

---

## 🚀 Installation

### Option 1 — Clone into your project (recommended)

```bash
# From your project root
git clone https://github.com/kozen-labs/agentic .claude/skills/kozen
```

This places all Kozen skills under `.claude/skills/kozen/` where Claude Code discovers them
automatically on startup.

### Option 2 — Copy only the skills you need

```bash
# Create the skills directory if it doesn't exist
mkdir -p .claude/skills

# Copy a single skill
curl -fsSL \
  https://raw.githubusercontent.com/kozen-labs/agentic/main/skills/kozen-etl-mk/SKILL.md \
  -o .claude/skills/kozen-etl-mk.md
```

### Option 3 — Reference from a shared location

If multiple projects share the same assistant profile, place the skills in the global Claude
configuration directory (`~/.claude/skills/`) so they are available across all projects:

```bash
git clone https://github.com/kozen-labs/agentic ~/.claude/skills/kozen
```

---

## 🧑‍💻 Using skills in Claude Code

Once installed, skills are available as slash commands in the Claude Code panel. The skill
name matches the directory name under `.claude/skills/`:

```
# Activate the etl-mk skill for the current session
/kozen-etl-mk

# Activate the Kozen secret manager skill
/kozen-secret
```

After activation, the assistant has full, accurate knowledge of the module — including
every environment variable, delegate pattern, CLI command, and production best practice —
without requiring any manual documentation lookup.

### Example — scaffold a full MK demo in seconds

Open the Claude Code panel and type:

```
/kozen-etl-mk

Create a MongoDB → Kafka demo that:
- Watches the `payments` collection in database `finance`
- Publishes only insert and update events where `status === "approved"`
- Uses Kafka topic `payments.approved`
- Runs as two separate Docker services sharing a single Dockerfile
```

The assistant will generate:
- `delegates/payments-mk.mjs` — the MK delegate
- `.env.mk` — environment file for the MK container
- `Dockerfile` — shared image
- The `etl-mk` service block for `docker-compose.yml`

### Example — validate a configuration

```
/kozen-etl-mk

Review my .env.mk file for missing variables and likely misconfiguration:

KOZEN_ETL_MK_SOURCE_URI=mongodb://localhost:27017/finance
KOZEN_ETL_MK_SOURCE_DATABASE=finance
KOZEN_ETL_MK_SOURCE_COLLECTION=payments
KOZEN_ETL_MK_DESTINATION_BROKERS=localhost:9092
KOZEN_ETL_MK_DELEGATE_FILE=./delegates/payments-mk.mjs
```

The assistant will identify that the URI is missing `?replicaSet=rs0` (required for change
streams), that `DESTINATION_TOPIC` is absent, and that `localhost:9092` will fail inside a
Docker container.

---

## 🏭 Kozen agent tasks (automated)

Agents in `kozen-labs/agentic` go further than skills — they execute multi-step tasks
autonomously using the Claude Agent SDK. Available agent tasks include:

| Agent task | What it does |
|---|---|
| `scaffold-etl-demo` | Generates a complete MK or KM demo project (delegates, env files, Dockerfile, docker-compose) from a brief description |
| `validate-deployment` | Reads a docker-compose file and all env files, checks for common ETL misconfigurations, and outputs a fix list |
| `write-wiki-page` | Generates a wiki page for a Kozen module from its source code, following the style of this wiki |
| `review-delegate` | Reviews a delegate file for correctness, idempotency issues, missing null returns, and console.log usage |

To run an agent task from Claude Code:

```
/ks-ai-agent-development scaffold-etl-demo
```

---

## 🔗 References

- [kozen-labs/agentic](https://github.com/kozen-labs/agentic) — skills and agents repository
- [Claude Code](https://claude.ai/code) — Anthropic's AI coding assistant (CLI + VS Code extension)
- [Kozen Engine Wiki](https://github.com/kozen-labs/engine/wiki) — framework documentation
- [Get Started](https://github.com/kozen-labs/etl-mk/wiki/Get-Started) — first-run walkthrough
- [Deployment](https://github.com/kozen-labs/etl-mk/wiki/Deployment) — Docker Compose step-by-step

---

← Previous: [Deployment](https://github.com/kozen-labs/etl-mk/wiki/Deployment) | Next: [Contributing Policy](https://github.com/kozen-labs/etl-mk/wiki/POLICY) →
