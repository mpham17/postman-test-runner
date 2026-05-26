# postman-test-runner

A [Claude Code](https://claude.com/claude-code) skill that turns Claude into an executor of Postman test collections.

The collection's request descriptions are the source of truth — Claude reads them, sets up preconditions, fires requests in sequence, captures evidence from response bodies and observability backends (ClickHouse / Loki / Grafana), compares to expected outcomes, and writes a structured report.

This is not a test designer. It runs tests that someone else (a dev agent, a senior engineer, you in a separate session) has already encoded into the collection.

## What this gets you

When you tell Claude *"run folder 1 of my collection"*, it will:

1. Identify the collection + environment + required external systems
2. Read each request's description for `Precondition` / `Expected` / `Evidence` / `Capture` / `Orchestration` fields
3. Run setup requests in the right order
4. Fire scenarios sequentially (or in the orchestration pattern the description specifies — solo, conference firstJoiner, addParticipant, bootstrapCall, bootstrapConference)
5. Verify per the Evidence field — including ClickHouse/Loki/Prometheus queries via the Grafana MCP
6. Build a results table, write a report to a destination you specify, run cleanup, hand off

The skill stays away from things it shouldn't touch: it doesn't invent test logic when a description is incomplete (it asks instead), it doesn't modify production code, it doesn't commit, and it never pastes secrets into chat.

## Install (project-scoped)

Clone into the directory where you'll run tests from:

```bash
git clone https://github.com/mpham17/postman-test-runner.git ~/PostmanTest
cd ~/PostmanTest
claude
```

Claude Code auto-loads `CLAUDE.md` from cwd and the skill from `.claude/skills/postman-test-runner/`. The first-message convention is to invoke `/postman-test-runner`, then tell Claude what to run.

## Install (user-scoped, all projects)

If you want the skill available everywhere, copy it to your user skills dir:

```bash
mkdir -p ~/.claude/skills
cp -r .claude/skills/postman-test-runner ~/.claude/skills/
```

The `CLAUDE.md` is project-specific (it sets the executor framing) — leave it where it is.

## Required tools

The skill declares `allowed-tools` covering:

- `Bash` — for `curl`, `sleep`, JSON parsing
- `Read` / `Write` / `Edit` — for the report file
- `AskUserQuestion` — when a description is ambiguous
- `mcp__plugin_postman_postman__*` — to read collections, requests, and environments. Install the [Postman MCP server](https://learning.postman.com/docs/developer/postman-mcp-server/).
- `mcp__grafana__*` — to query ClickHouse / Loki / Prometheus / dashboards for evidence verification. Install the [Grafana MCP server](https://github.com/grafana/mcp-grafana).

If your collections only need response-body verification (no observability backends), the Grafana MCP is optional — but most non-trivial test suites will want it.

## The collection-author convention

For this skill to do anything useful, your collection's request descriptions should encode:

- **Precondition** — global state required before this request fires
- **Expected** — the assertion in plain language
- **Evidence** — how to verify (response field, downstream API, log query, callback inbox)
- **Capture** — variables to extract for later requests
- **Orchestration** *(optional)* — multi-step fire pattern (`solo`, `firstJoiner:5`, `addParticipant:5`, etc.)

If `Expected` or `Evidence` is missing, the skill stops and asks. Test design is your job; execution is the skill's.

See [`CLAUDE.md`](CLAUDE.md) for the full convention and [`.claude/skills/postman-test-runner/SKILL.md`](.claude/skills/postman-test-runner/SKILL.md) for the execution workflow.

## License

MIT
