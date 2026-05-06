# 🤖 Agentic Mode: AI-Assisted Development with Kozen

When working in an AI-powered editor such as **VS Code with Claude Code**, **Cursor**, or any
environment that supports an agentic coding assistant, you can load pre-built Kozen skills and
agents that give the assistant specialised knowledge about `@kozen/etl-mk` and the wider Kozen
ecosystem. The result is faster, more accurate scaffolding without manual documentation lookup.

All resources are published in the public repository:

> **[github.com/kozen-labs/agentic](https://github.com/kozen-labs/agentic)**

---

## 🌟 Repository structure

The `kozen-labs/agentic` repository contains two types of artefact, each in its own directory:

| Directory | Contents | Purpose |
|---|---|---|
| `.agents/skills/` | Markdown reference files, one directory per skill | Load into a Claude Code project to give the assistant accurate knowledge of a specific Kozen module |
| `.agents/agents/` | Specialised agent definitions for Kozen tasks | Automate multi-step Kozen tasks: scaffold a pipeline, validate a deployment, generate a wiki page |

---

## 📦 Available skills

Each skill in `.agents/skills/` covers one Kozen module. Skills are independent and can be
loaded individually or together depending on the task.

| Skill name | Module | What it covers |
|---|---|---|
| `kozen-etl-mk` | `@kozen/etl-mk` | MK/KM pipelines, delegates, env vars, two-service Docker deployment, best practices |
| `kozen-engine` | `@kozen/engine` | Kozen runtime fundamentals, IoC container, module loading, developing new modules |
| `kozen-wiki-writer` | — | Generates and validates Kozen wiki pages and GitHub Issues from source code |
| `kozen-secret` | `@kozen/secret` | Unified secret management via AWS Secrets Manager and MongoDB CSFLE |
| `kozen-trigger` | `@kozen/trigger` | Self-hosted MongoDB change stream triggers and the delegate pattern |
| `kozen-iam-rectification` | `@kozen/iam-rectification` | MongoDB IAM role validation and permission enforcement |

For `@kozen/etl-mk` work, load **`kozen-etl-mk`** as the primary skill. Load `kozen-engine`
alongside it when you need to understand IoC internals, develop a new module, or compose
multiple modules.

---

## 🚀 Installation: add skills to a Claude Code project

Claude Code discovers skills placed under `.claude/skills/` in the project root. Skills from
`kozen-labs/agentic` live under `.agents/skills/` in that repository, so you need to copy the
relevant skill directory into your project.

### Install a single skill

```bash
# Clone the agentic repo to a temporary location
git clone https://github.com/kozen-labs/agentic /tmp/kozen-agentic

# Copy the ETL skill into your project
cp -r /tmp/kozen-agentic/.agents/skills/kozen-etl-mk .claude/skills/
```

### Install all Kozen skills at once

```bash
git clone https://github.com/kozen-labs/agentic /tmp/kozen-agentic
mkdir -p .claude/skills
cp -r /tmp/kozen-agentic/.agents/skills/* .claude/skills/
```

### Keep skills up to date

```bash
git -C /tmp/kozen-agentic pull
cp -r /tmp/kozen-agentic/.agents/skills/kozen-etl-mk .claude/skills/
```

**Note:** Skills are plain Markdown files. You can inspect and edit them in your editor.
If a skill contains outdated information for your version of the module, edit it directly
in `.claude/skills/` without modifying the upstream repository.

---

## 🧑‍💻 Using skills in Claude Code

Once the skill directory is in `.claude/skills/`, activate it with a slash command in the
Claude Code panel. The command name matches the directory name:

```
/kozen-etl-mk
```

The assistant then has accurate, structured knowledge of the module: every environment
variable, delegate export, CLI action, deployment pattern, and production best practice.

### Example: scaffold a two-service demo from a description

```
/kozen-etl-mk

Generate a demo that:
- Watches the `payments` collection in database `finance`
- Publishes only inserts and updates where status equals "approved"
- Uses Kafka topic `payments.approved`
- Runs as two separate Docker services sharing a single Dockerfile
```

The assistant generates the MK delegate, `.env.mk`, `.env.km`, `Dockerfile`, and the
`etl-mk` / `etl-km` service blocks for `docker-compose.yml`.

### Example: review a configuration before deployment

```
/kozen-etl-mk

Review this .env.mk file and list any problems before I deploy:

KOZEN_ETL_MK_SOURCE_URI=mongodb://localhost:27017/finance
KOZEN_ETL_MK_SOURCE_DATABASE=finance
KOZEN_ETL_MK_SOURCE_COLLECTION=payments
KOZEN_ETL_MK_DESTINATION_BROKERS=localhost:9092
KOZEN_ETL_MK_DELEGATE_FILE=./delegates/payments-mk.mjs
```

The assistant identifies that the URI is missing `?replicaSet=rs0` (required for change
streams), that `KOZEN_ETL_MK_DESTINATION_TOPIC` is absent, and that `localhost:9092` will
fail inside a Docker container because it resolves to the container itself.

### Example: load multiple skills for cross-module work

```
/kozen-etl-mk
/kozen-secret

Create a KM delegate that reads a decryption key from @kozen/secret before writing to MongoDB.
```

---

## 🏭 Kozen agent: automated multi-step tasks

The specialised Kozen agent in `.agents/agents/` goes beyond skills by executing multi-step
tasks autonomously using the Claude Agent SDK. It is particularly useful in Claude Code-based
systems where you want to automate repeated Kozen development workflows without writing the
steps yourself each time.

Typical tasks the agent handles:

| Task | What it does |
|---|---|
| Scaffold ETL demo | Generates a complete MK or KM demo project from a brief description |
| Validate deployment | Reads a `docker-compose.yml` and all `.env` files, checks for common ETL misconfigurations, outputs a fix list |
| Write wiki page | Generates a wiki page for a Kozen module from its source code, following the conventions of this wiki |
| Review delegate | Checks a delegate file for correctness, missing null returns, idempotency issues, and console.log usage |

To use the agent from Claude Code, load its definition file from `.agents/agents/` in the
`kozen-labs/agentic` repository and follow the invocation pattern described in the agent file.

---

## 📚 References

- [kozen-labs/agentic](https://github.com/kozen-labs/agentic): skills and agents repository
- [Claude Code documentation](https://docs.anthropic.com/en/docs/claude-code): setup and skill loading
- [Get Started](https://github.com/kozen-labs/etl-mk/wiki/Get-Started): first-run walkthrough without agentic tools
- [Deployment](https://github.com/kozen-labs/etl-mk/wiki/Deployment): Docker Compose two-service tutorial
- [Kozen Engine Wiki](https://github.com/kozen-labs/engine/wiki): core framework documentation
- [Disclaimer and Usage Policy](https://github.com/kozen-labs/etl-mk/wiki/POLICY): usage terms and licence

---

← Previous: [Deployment](https://github.com/kozen-labs/etl-mk/wiki/Deployment) | Next: [Disclaimer and Usage Policy](https://github.com/kozen-labs/etl-mk/wiki/POLICY) →
