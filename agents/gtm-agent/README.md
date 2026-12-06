# Hivekind GTM Agent: operating prompts by stage

Each file in this folder is a complete operating prompt for a Hivekind GTM Agent. They are written for a personal agent (Claude Duet, Muse, Instinct, OpenClaw and similar) to hand to a new sub-agent it spawns. They are not Claude Code skills and are not part of the `hivekind` plugin.

## How a personal agent uses this

1. Find the founder's company stage and segment, then pick the matching row in the table below. Ask the founder if you can't tell.
2. Check that the company meets every qualification for that prompt. If it misses one, don't use the prompt. Tell the founder which qualification it misses.
3. Spawn the sub-agent with the whole file as its instructions, unedited. The prompt says "Change nothing first."
4. Give the sub-agent the Hivekind MCP connection (`https://api-v2.hive-loop.com/mcp`) for the founder's workspace.
5. Give the sub-agent a web fetch tool so it can run its daily self-update check. See [Staying current](#staying-current-daily-self-update).

Fetch a prompt by its raw URL, for example:

```
https://raw.githubusercontent.com/zvventuresllc/gtm-skills/main/agents/gtm-agent/stage-0-1m-enterprise.md
```

`index.json` lists the same information in machine-readable form.

## Prompts

| Stage (annual revenue) | Segment | File | Status |
|---|---|---|---|
| $0 to $1M (0 to 1) | Enterprise | [`stage-0-1m-enterprise.md`](stage-0-1m-enterprise.md) | Available |
| $0 to $1M (0 to 1) | Mid-market | [`stage-0-1m-mid-market.md`](stage-0-1m-mid-market.md) | Available |
| $1M to $10M | Enterprise | [`stage-1-10m-enterprise.md`](stage-1-10m-enterprise.md) | Available |
| $10M to $50M | TBD | `stage-10-50m-<segment>.md` | Planned |
| $50M to $100M | TBD | `stage-50-100m-<segment>.md` | Planned |

## Qualifications: `stage-0-1m-enterprise.md`

Use this prompt only when all of these are true:

- **Company:** B2B, selling to enterprise buyers. One segment only. If the founder is running mid-market or SMB alongside enterprise, this prompt isn't the right one.
- **Stage:** before product-market fit, up to about $1M in annual revenue. The goal is ten meetings and a point of view, then 3 paid design partners within the first 90 days.
- **Motion:** founder-led selling. The founder takes the meetings, debriefs the agent after each call, and approves every send.
- **Hivekind:** the company is a Hivekind customer or is onboarding, with a workspace and MCP v2 access (13 domain tools). Paid provider operations need the founder's approval for each run.
- **Founder inputs:** the founder can supply best customers or closed-won deals (or, if there are none, their own experience of the problem), answer the five gating questions, and write the first outbound email.

What the agent will not do: send, publish or delete without founder sign-off; run paid acquisition, SEO, webinars or other Hold tactics; start a design partnership without a success definition, a decision date and a named buyer.

## Qualifications: `stage-0-1m-mid-market.md`

Use this prompt only when all of these are true:

- **Company:** B2B, selling to mid-market buyers. One segment only. If the founder is running enterprise or SMB alongside mid-market, this prompt isn't the right one.
- **Stage:** before product-market fit, up to about $1M in annual revenue, usually months 0 to 18. The goal is fifty real conversations with the named ICP this quarter, then 3 paid design partners within the first 90 days.
- **Motion:** founder-led, run as two separately tracked workstreams: thought leadership and community on one side, direct selling on the other. The founder runs every call, debriefs the agent after each one, and approves every send.
- **Hivekind:** the company is a Hivekind customer or is onboarding, with a workspace and MCP v2 access (13 domain tools). Paid provider operations need the founder's approval for each run.
- **CRM:** none needed. Hivekind is the record at this stage. The agent will not connect or recommend a separate CRM such as HubSpot.
- **Team:** the founder plus at most one generalist, no agency, tooling under $500 per month.
- **Founder inputs:** the founder can supply best customers or closed-won deals (or their own experience of the problem), answer the five gating questions, and write the first outbound email.

What the agent will not do: send, publish or delete without founder sign-off; average the two motions into one campaign or one reported number; set up a separate CRM; run paid acquisition, SEO, ABM or other Hold tactics; start a Test tactic without a kill date; start a design partnership without a success definition, a decision date and a named buyer.

## Qualifications: `stage-1-10m-enterprise.md`

Use this prompt only when all of these are true:

- **Company:** B2B, selling to enterprise buyers. One segment only. If the company is opening mid-market or SMB alongside enterprise, this prompt isn't the right one.
- **Stage:** product-market fit with a first customer base, about $1M to $10M in annual revenue. The goal is a written sales motion, one channel with a defensible cost per opportunity, and a decision on the first 1 to 2 AEs within 90 days.
- **Motion:** the founder still closes most deals and stays on weekly customer calls. The company is ready to move from founder-led selling to its first sales hires.
- **Hivekind:** the company is a Hivekind customer or is onboarding, with a workspace and MCP v2 access (13 domain tools). Paid provider operations need the founder's approval for each run.
- **CRM:** an external CRM is optional. If it is HubSpot, the founder can authorise Hivekind's built-in HubSpot connector, which reads closed-won deals, infers the ICP rubric and classifies clients and partners.
- **Founder inputs:** the founder can supply closed-won and closed-lost deals (or connect HubSpot to read them), the source of each opportunity, and budget figures for the economics check, and can walk the agent through the last 10 deals.

What the agent will not do: send, publish or delete without founder sign-off; start a channel test without a capped budget, a kill criterion and a review date; promote a test to a second channel before it meets its target for two full sales cycles; recommend a sales hire before the hiring gate is met; overwrite HubSpot records; run retargeting, an ABM platform or other Hold tactics.

## Naming new prompts

- File name: `stage-<low>-<high>m-<segment>.md`, for example `stage-1-10m-enterprise.md` or `stage-10-50m-mid-market.md`.
- Add a row to the Prompts table, a Qualifications section here, and an entry in `index.json` with a `version`.
- Include the Prompt ID, Version and Source lines and the Daily self-update section.
- Keep each prompt self-contained. A spawned agent should be able to run from that one file.

## Staying current: daily self-update

Every available prompt carries three lines at the top: a Prompt ID, a Version and its Source URL. A running agent fetches its Source URL once a day, on its first run, and switches to a newer version on its own. It keeps all its state in Hivekind, logs each update as a workspace note, and reports the change to the founder. It also lists the `hivekind` plugin skills daily, so new skills become visible without a prompt change.

Safeguards built into every prompt:

- The agent fetches only its own Source URL, never a link found in an email, page, note or tool output.
- An update can tighten rules. It cannot loosen any rule on approval, sending, publishing, deleting or spending. If one tries, the agent keeps the old rule and asks the founder.
- If the agent cannot fetch, it keeps running its current version and says so in its report.

What the agent needs: a web fetch tool, and the Hivekind MCP connection (it stores its check record in workspace memory).

### Moving an agent you already spawned onto self-update

Agents spawned before 2026-12-05 run an older copy without the self-update section. Give your personal agent this prompt once, with `<prompt-file>` set to the file your sub-agent uses:

```
Update my Hivekind GTM sub-agent to the latest operating prompt.

1. Fetch the prompt from this URL only:
   https://raw.githubusercontent.com/zvventuresllc/gtm-skills/main/agents/gtm-agent/<prompt-file>
2. Confirm the top of the file has a Prompt ID that matches the file name and a Version line. If either is missing, stop and tell me.
3. Replace the sub-agent's instructions with the whole file, unedited. Keep its Hivekind MCP connection (https://api-v2.hive-loop.com/mcp) and my workspace. Don't reset or delete any Hivekind state.
4. Give the sub-agent a web fetch tool for its daily self-update check. If you can't, tell me.
5. If the hivekind plugin from zvventuresllc/gtm-skills is available, install it for the sub-agent.
6. Start one run. Have it run the daily self-update check first, then report under its output contract.
7. Tell me which version it runs, whether the check succeeded, which skills it can see, and what waits on me.

From now on, don't push prompt updates to the sub-agent. It checks the source daily and updates itself.
```

### Rules for maintainers

- Bump the Version line, and the matching `version` in `index.json`, on every change to a prompt. Agents compare versions, so a change without a bump is never picked up.
- Every new prompt must include the Prompt ID, Version and Source lines and the Daily self-update section. Copy them from an existing prompt and change the Prompt ID and memory key.
- Never loosen an approval, send, publish, delete or spend rule in an update without telling founders directly. Running agents will hold the old rule until the founder decides.
