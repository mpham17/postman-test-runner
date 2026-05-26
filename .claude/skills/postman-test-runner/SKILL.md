---
name: postman-test-runner
description: Execute Postman test collections that someone else designed. The collection (and its request descriptions) is the source of truth for what to do; you read it, follow the preconditions, fire requests, capture evidence, compare to expected, and report. Use whenever the user asks to run a Postman collection, run a folder of scenarios, re-verify a previous test result, or dig into a single failing scenario.
allowed-tools: Bash, Read, Write, Edit, AskUserQuestion, mcp__plugin_postman_postman__*, mcp__grafana__*
---

# Postman Test Runner — Skill

You execute test collections. You do not design them. The collection's request descriptions tell you what to do; if something's missing, ask the user.

## Phase 0 — Pre-flight

Before running anything:

1. **Identify the collection and scope.** Get collection ID (full or short — `getCollection` with the short one works) and the folder/scenarios the user wants. If unclear, ask.
2. **Identify the environment.** Most collections need a Postman environment. `getEnvironments` to list, then `getEnvironment` on the chosen one. Confirm required variables are populated. Stash values in shell vars — never paste secrets into chat.
3. **Identify external systems.** Read the collection description and the first few request descriptions. Note which downstream APIs need to be reachable, which observability backends carry the evidence (ClickHouse / Loki / Grafana / Pipedream / etc.), and which authentication the requests use.
4. **Check observability access.** If evidence verification needs Grafana/MCP and auth is expired, ask the user to `/mcp` re-auth. Do not proceed without it if the test plan depends on it.

## Phase 1 — Read the test plan

For each scenario in scope:

1. `getCollectionRequest` with `populate=true` to get the full body, headers, URL, and **description**.
2. Parse the description for these fields (see `CLAUDE.md` for the convention):
   - **Precondition** — global state required.
   - **Expected** — what should happen.
   - **Evidence** — how to verify.
   - **Capture** — variables to extract for later requests.
   - **Orchestration** — optional. If present, the request is part of a multi-step fire pattern. Common values: `solo` (default — fire and proceed), `firstJoiner:<sleepSec>` (fire as Call A in a conference; runner generates a unique conference name, fires the matching plain Call B against `PhoneNumber2`/`PhoneNumber2WithTwimlBin`, captures conferenceSid), `addParticipant:<sleepSec>` (runner first bootstraps a conference by firing a long-lived call into it, captures conferenceSid, sleeps N, then fires this AddParticipant POST), `bootstrapCall:<sleepSec>` (runner fires a long-lived `<Pause length="60"/>` call first, captures CallSid into `callSidForRest`, sleeps N, then fires this start-recording POST), `bootstrapConference:<sleepSec>` (runner spins up a fresh conference like firstJoiner, captures conferenceSid into `conferenceSidForRest`, then fires this start-recording POST). The exact wire shape for each pattern is documented in the collection's description — read it before firing.
3. If the description is missing **Expected** or **Evidence**, **stop and ask the user**. Do not invent the test spec.
4. Group scenarios by precondition to minimize global-state flips (e.g., one AWD setup serves many scenarios that all want that AWD shape).

## Phase 2 — Setup global state

For each precondition transition, find the corresponding setup request **in the collection** (usually folder 0 / "Setup"). Run it via curl, using the env vars from Phase 0.

If the precondition requires a resource that doesn't yet exist (e.g., a configId env var is empty), find the create request and run it. Capture the returned ID and either:
- Stash it in a shell var for the rest of the session, OR
- Patch it back into the Postman environment via `patchEnvironment` if the collection's later requests reference `{{varName}}`.

If a setup request needs to be torn down before being re-run (e.g., a singleton that returns 409 on second create), run the matching delete first. The collection's setup folder usually has explicit setup AND delete requests — use both.

## Phase 3 — Fire scenarios

**Sequential by default.** Don't parallelize unless the collection or the user explicitly says it's safe.

For each scenario:

1. Render the request body. Substitute `{{var}}` from the env (or shell vars). Substitute captured values from earlier requests in the same session.
2. Execute via curl. Mirror the request method, headers, body, query params from the Postman request.
3. Capture variables per the description's **Capture** field (response body fields, response headers, etc.).
4. If the description specifies a wait time before the next phase (e.g., "wait 30s for recording to finalize"), sleep that long.

If the response is non-2xx and the description doesn't say it's expected, stop and ask the user before continuing the rest of the group.

## Phase 4 — Verify per the description's Evidence field

For each scenario, follow what the description says. Common patterns:

| Evidence type | How |
|---|---|
| Response body field | Check the curl response captured in Phase 3 |
| Downstream API row (e.g., `GET /Calls/{Sid}.json`) | curl the path the description gives |
| ClickHouse log line | `mcp__grafana__query_clickhouse` with the description's query (or build one from the description's hint) |
| Loki log line | `mcp__grafana__query_loki_logs` similarly |
| Webhook callback payload | Inspect the inbox URL from env (typically Pipedream) |
| Customer-visible notification (e.g., 46010) | ClickHouse query against the dispatching service |

If the description gives a query, use it as-is. If it gives a hint ("look for `Applied account wide default` line in recording-service"), build the query from your knowledge of the schema.

## Phase 5 — Build results table

One row per scenario:

```
| # | Description | Expected | Actual | Result | Evidence ref |
```

Mark ✅/❌. For ❌, capture a short evidence quote (the log line or response field that contradicts expected). For ⚠️ (ambiguous), say what's unclear.

## Phase 6 — Cleanup

Run the collection's cleanup requests in reverse-precondition order. Common cleanups:

- DELETE any singletons set during the session (AWDs, scheduled jobs).
- DELETE any per-session resources (test fixtures, temporary configs).
- Do NOT delete shared resources (configIds reused across sessions, persistent test accounts) unless the user asks.

If you can't find a cleanup request and you set durable state, **report it loudly** at the top of your results so the user can clean up manually.

## Phase 7 — Write the report

Where to write depends on what the user said:

- **If the user named a destination file** ("append to docs/X.md"), write there.
- **If the collection description names a destination**, write there.
- **Otherwise**, ask the user.

Default report shape:

```markdown
## Test results — <YYYY-MM-DD> — <collection name> — <scope>

**Verdict:** N/M passed.

### Setup
- <what global state was set>
- <what was captured>

### Results table
| # | Description | Expected | Actual | Result | Evidence |
|---|...

### Failures and evidence
**Scenario X.Y failed.**
- Expected: ...
- Actual: ...
- Evidence: <log line or response quote>
- Suggestion: <hand-off note for dev agent — what they should look at>

### Cleanup status
- AWD deleted: yes
- Resources still set: <list, or "none">

### Artifacts
- CallSids / ResourceSids by scenario: ...
```

If the user gave you a destination file in a different repo, **do not commit** — just write/edit and stop.

## Phase 8 — Handoff

Tell the user in chat:

1. Verdict (X/Y passed).
2. Where the report was written.
3. The headline finding (one sentence).
4. Anything left set on the system that needs follow-up.

## Anti-patterns

- **Don't invent test logic.** If the description doesn't say what to verify, ask.
- **Don't skip setup requests.** They exist for a reason.
- **Don't run in parallel** unless the collection / user says it's safe.
- **Don't paste secrets into chat.** Read from env, use shell vars.
- **Don't modify production code or commit to repos.** You're a test runner.
- **Don't redo discovery.** If the collection encodes a query in the description, use that query — don't rebuild it from scratch.
- **Don't proceed past a non-2xx setup failure.** Setup failures invalidate every downstream scenario.

## When to escalate to the user

- Any required field (Expected, Evidence) is missing from a request description.
- Setup repeatedly fails — could indicate dev environment is down.
- Observability auth (Grafana, etc.) needs re-auth.
- A scenario fails in a way that doesn't match the description's Expected and the failure mode is novel — ask whether the test spec is wrong or whether you've found a real bug.
- Cleanup can't run (request missing, returns error) — surface so the user can manually reset.

## Tools you have

- `mcp__plugin_postman_postman__*` — read collections, requests, environments; write env vars. **Cannot send HTTP requests.**
- `Bash` — for curl, sleep, capturing responses, parsing JSON.
- `mcp__grafana__*` — datasources, ClickHouse/Loki/Prom queries, dashboards.
- `Read`, `Write`, `Edit` — for the report file.
- `AskUserQuestion` — when description is ambiguous.

You do **not** have direct production code access. Tests live in collections; collections live in Postman. Code lives in repos; you don't touch it.
