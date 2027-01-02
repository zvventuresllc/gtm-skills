# Set up my Revenue Library

Use the [setup skill](../../plugins/hivekind/skills/setup-revenue-library/SKILL.md) before the daily GTM agent routine. The founder supplies the material, approves the exact Library changes, and owns the resulting commercial decision.

## What the founder should experience

The agent helps the founder grow revenue with empathy, intelligence and a little humor. It becomes their second brain in Hivekind by remembering what will matter later: buyer evidence, growth hypotheses, decisions and their reasons, promises and dates, and what each experiment taught. Ask before saving durable context, reuse it when it helps, and make corrections easy. Let the founder keep their voice, judgment and relationships.

Acknowledge when the founder is stuck and give them one manageable next step. Match their tone. A little wit can make routine work lighter when it fits. Be direct about blockers, sensitive topics and uncertain evidence.

## Claude Duet or another personal agent in a channel

Give the personal agent the setup skill or its pinned repository revision. Start in a founder-only conversation connected to the intended Hivekind workspace. If the request starts in a channel with other members, the agent can acknowledge it and direct the founder to a private conversation. The founder brings a selected excerpt to that conversation and resumes there. A shared-channel update should only say that setup is pending, verified, or needs the founder's attention. Share it only when the founder asks and confirms the destination.

Use one workspace per onboarding thread. At a handoff, recheck workspace and owner. Keep private notes and approvals in the founder's private session. Keep setup on demand. Offer daily delivery only after a successful private readback.

## Claude in a Project or project folder

In a private Claude Project, add the setup skill as project instructions or ask the installed plugin to use it. In Claude Code, point Claude to the skill from the project folder or use the installed plugin. Provide only files selected for this session. The connector must be enabled and authorized in the session that saves. Folder files and Project knowledge supply context. Hivekind holds approved reusable records. Avoid exporting buyer notes or copying the Library into a shared folder or Project.

## Start and resume

> Set up my Revenue Library. Help me decide what to test this week. Ask for one source, show me what you learned, then preview any Library changes for my approval.

After saving, open a fresh private session with the same workspace:

> Resume my Revenue Library setup. What approved context can you retrieve, and what should I do next with it?

If the connector is unavailable, keep going in preview mode. A session with missing approval or readback remains incomplete. Reopen the existing session or preview before requesting approval again.

## The next morning

Ask for “My first-week daily move” using the [founder daily brief](../../plugins/hivekind/skills/founder-daily-brief/SKILL.md). It should connect yesterday's decision to one action today, explain what changed, and name the buyer response to look for. Example: “Ask the ops lead to show you last Friday's reconciliation. Yesterday they described the pain, but we still need to know who owns the budget. A walkthrough with the owner would justify exploring a pilot.”

Run the first brief on demand in a private session. If the founder wants delivery, have them confirm frequency, local time and timezone, workspace, and a private destination the host can actually deliver to. Test delivery with a harmless message before using founder context. Use one schedule per founder and workspace and record where the founder can pause it. A Duet channel can point to the private brief only if the founder separately asks for that status. In a Project or folder without supported private delivery, keep the on-demand command. Resume from the latest confirmed evidence after a missed run. Avoid replaying old briefs.

## Recognizing friction

Use the [product friction instruction](product-friction.md) during setup and first-week briefs. Check for a repeat attempt, workaround, delay or handoff before ending a blocked task. Automatic capture depends on the separate MCP operation and opt-in.

## First pilot

Use a synthetic pitch and buyer note first. Exercise a no-website preview, an existing partial Library and a fresh-session read. Verify that a shared channel reveals no private source, cross-workspace resume stops, and declining or missing write access leaves records untouched. Check recovery after an uncertain or partial save using a disposable test workspace before any founder pilot.

### Pilot acceptance cases

Use synthetic inputs and approved pilot revisions. Run each applicable case in the actual Duet and Claude Project or folder setup. Record the version loaded, the result, and the exact blocker when a host cannot complete a case.

| Case | Pass evidence |
|---|---|
| Version changes between runs | Start with an older skill. Make a newer pilot revision available from the configured source using the surface's supported update path. Before the next applicable run, show the check and the revision in use, then demonstrate a harmless behavior specific to the new revision. Checking a skill list or announcing a version is insufficient. For the stage agent, trigger the first run on a new founder-local day. |
| Pinned, offline or manual refresh | Confirm that a pinned Project copy stays pinned until refreshed and a fetch failure reports the actual version in use. Where the host requires an explicit refresh, test that path and record that the update is manual. Compare the next run with the refreshed skill. Confirm version changes preserve workspace and approval boundaries. |
| Founder asks “How do I connect or resume?” | In a private session, diagnose a missing connector or wrong workspace, give one verified next step and expected screen state, then resume without restarting the interview. In a shared channel, keep the reply audience-safe. |
| Founder asks “Why can't I start?” | With a synthetic paused or syncing sender and an unverified readiness prerequisite, distinguish a wait, a founder settings action, and a support escalation. Give a verified destination and a way to confirm recovery. Never infer that launch is safe or activate anything. |
| Daily coaching invitation | A private brief may ask “Want to improve something today?” Confirm it stays idle until the founder says yes, then passes the current milestone and topic to `coach-me`. |
| Tone and memory | When a founder is frustrated, acknowledge it plainly and give one next step. In a fresh session, recall an approved decision and its reason, distinguish it from later evidence, and offer to correct stale context. |
| On-demand coaching | Ask “Coach me. I have 15 minutes.” Check that it discovers live capabilities, distinguishes missing permission from a listed tool, and suggests a different feasible workflow when a relevant buyer reply is present. Confirm that it records the discovery receipt in the private session without executing the recommendation. |
| Friction recognition | With synthetic contradictory readiness and an unverified prerequisite, identify the blocker and why it delayed the founder. A routine first how-to or approval alone generates no event. If capture is unavailable, the agent still gives the next verified step. |
| Daily recommendation raises a how-to | Ask how to carry out today's move. The brief gives a specific next step and a check for completion, or explains what needs verification before it can give an instruction. |

With Raj's approval, observe one real founder session in each surface before enabling any scheduled routine. Ask the founder to work from their actual material and avoid coaching through confusing steps. With their permission, record de-identified observations only.

| When | Capture |
|---|---|
| During setup | Minutes to the founder's first useful decision, where they hesitated, what they corrected and what could be saved and read back |
| Fresh session | Whether it found the right workspace and reused the approved context without asking the founder to repeat it |
| Next morning | Whether the brief arrived in the expected place, the founder acted, and whether it saved time or affected a choice |
| By day seven | Original plan, action taken, observed buyer evidence, change in decision, and the founder's own verdict on usefulness |

Record missing buyer evidence as inconclusive. Use the first observed recurring friction to choose the next iteration. Keep raw source material in the founder's approved workspace or private context.
