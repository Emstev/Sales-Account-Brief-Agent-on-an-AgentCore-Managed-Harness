# Sales Account Brief Agent With a Managed Harness

A salesperson types a public company name. An AI agent reads the company's website and recent news, then writes a one-page brief where **every fact points to a source**. A small checker then opens each source link to show which ones are real.

Built as a Cloudboosta lab on **Amazon Bedrock AgentCore** (managed harness and AgentCore Browser) with **Amazon Nova Lite** in London (`eu-west-2`).

![Architecture](architecture.png)

![Architecture](checker.png)

![Architecture](briefpage.png)

![Architecture](sources.png)

![Architecture](traces.png)

---

## The story 

**Brightlane**, a UK software company, has a small sales team. Before each first meeting, a salesperson spends about an hour reading a prospect's website and news, then writes a brief.

The sales lead wants an assistant that does the reading, with one condition: **no fact without a source**, so nobody quotes something untrue in a meeting.

I did not write the agent loop. A **managed harness** runs it from two files: `harness.json` (model, tool, limits) and `system-prompt.md` (the agent's instructions). Changing the agent means editing a file, not writing code.

| Idea | How the project does it |
|---|---|
| No agent code | AgentCore's managed harness runs the loop from `harness.json` |
| Reads the live web | One tool: the AgentCore Browser, a cloud browser run by AWS |
| Every fact cited | The instructions require a `[n]` source on every fact, dated news and "Likely" on guesses |
| Honest about unknowns | If the company can't be confirmed, no brief is written |
| Trust, but check | `check_brief.py` opens every source link and reports 200, 404 or blocked |
| Safe by design | The page accepts public company names only, no person's name and no email address |
| Visible | CloudWatch traces show every model call and every page the agent opened |

> **Tip:** a `[1]` next to a fact shows the agent *claims* a source. It does not prove the link is real. That is why the checker exists.

---

## Architecture

| # | Part | Job |
|---|---|---|
| 1 | AWS CloudShell | A terminal in the browser. Every step runs from `~/AccountBrief` |
| 2 | Project files | `harness.json` (model, tool, limits) and `system-prompt.md` (instructions) |
| 3 | AWS CloudFormation | `agentcore deploy` builds the stack `AgentCore-AccountBrief-default`. Deleting the stack removes the agent |
| 4 | Managed harness `account_brief` | AgentCore runs the agent loop. Each session gets its own microVM that stops after 5 idle minutes |
| 5 | Execution role | The harness identity. Only what it needs: call the model, use the browser, write logs and traces |
| 6 | Amazon Nova Lite | Plans the research and writes the brief. Runs in London, so prompts and pages stay in the UK |
| 7 | AgentCore Browser | A cloud browser run by AWS. Opens public pages such as the company site and news |
| 8 | Brief and checker | Briefs are saved in `briefs/`. `check_brief.py` counts sections, words, sources and uncited facts |
| 9 | Amazon CloudWatch | Traces of each run: model calls, browser steps, timings, tokens |
| 10 | Brightlane Account Brief page | A passcode-protected page where salespeople type a company name and read the brief |

---

## Before you start

| Need | Detail |
|---|---|
| AWS account | Region **London (`eu-west-2`)** |
| Model access | Amazon Nova Lite enabled in Amazon Bedrock |
| Tools | AWS CloudShell (nothing to install on your computer) |
| Lab kit | Cloudboosta lab files: starter prompts (`prompts/v1.md`, `prompts/v2.md`), `check_brief.py`, the web page files |

---

## Step-by-step setup

> Follow the Cloudboosta lab kit for exact values. The steps below show the order and what to check at each stage.

### Task 1. Get CloudShell ready

1. Set the Region to **Europe (London)**.
2. Turn on tracing so CloudWatch can show agent runs.
3. Open **CloudShell** and check it works.
4. Install the **AgentCore CLI** as shown in the lab kit.

**Checkpoint:** `agentcore` runs in CloudShell, and your shell prompt is in `~/AccountBrief`.

### Task 2. Build and deploy the harness

1. Create the project (harness name `account_brief`, model Amazon Nova Lite, the AgentCore Browser tool).
2. Look at the two files that define the agent: `harness.json` and `system-prompt.md`.
3. Deploy:

```bash
agentcore deploy -y
```

**Checkpoint:** the CLI prints `Deployed to 'default' (stack: AgentCore-AccountBrief-default)` and the harness status is `READY`.

### Task 3. Brief two companies and check the briefs

Every session needs its own ID. The ID must be **at least 33 characters**, so use a UUID:

```bash
S1=$(cat /proc/sys/kernel/random/uuid)
agentcore invoke --harness account_brief --session-id "$S1" \
  "Company: Monzo Bank (monzo.com). Today is $(date +%F)." | tee briefs/monzo-v1.md
```

Repeat for a second company (for example Octopus Energy, `octopus.energy`) with a new session ID.

Then run the checker on each brief:

```bash
python3 check_brief.py briefs/monzo-v1.md
```

The checker reports:

| Line | Meaning |
|---|---|
| Brief found | Is there an `# Account brief` title? |
| Words | Target 450 or fewer |
| Sections missing | Snapshot, What they do, Recent news, Likely priorities, Three questions to ask, Sources |
| Fact lines without `[n]` | Facts with no citation |
| Source URLs | Target 3 or more. Each link is opened: `200 ok`, `404 DOES NOT EXIST`, or `401 exists, but the site blocks scripts` |

**Checkpoint (my run, first instructions):** the Monzo brief had a single source and a "Not found in public sources" news line. Weak, but honest.

### Task 4. Tighten the instructions

1. Copy the stricter instructions into place:

```bash
cp prompts/v2.md app/account_brief/system-prompt.md
grep -n "Every bullet" app/account_brief/system-prompt.md
```

The key rule: *every bullet that states a fact must end with a citation like `[1]` or `[2][3]`.*

2. Try the new instructions for one call, then make them permanent by redeploying:

```bash
agentcore deploy -y
```

3. Brief the companies again with new session IDs and save as `-v2`:

```bash
S4=$(cat /proc/sys/kernel/random/uuid)
agentcore invoke --harness account_brief --session-id "$S4" \
  "Company: Monzo Bank (monzo.com). Today is $(date +%F)." | tee briefs/monzo-v2.md
python3 check_brief.py briefs/monzo-v2.md
```

**Checkpoint (my run, stricter instructions):**

| Brief | Words | Fact lines without `[n]` | Sources | Links |
|---|---|---|---|---|
| Monzo v2 | 289 | 0 | 3 | 2 ok, 1 not found (404) |
| Octopus v2 | 517 (over the 450 target) | 0 | 8 | 5 ok, 2 not found (404), 1 blocked (401) |

The citation rule worked: every fact had a number. The checker then showed some **links were not real** (made-up news URLs). Counting citations is not enough. Checking them is.

> **Tip:** check a fake company too. I asked for "Zentrovia Widgets Ltd." The agent kept trying to browse and **no brief was produced** (`Brief found: NO`, 0 sources), which is better than an invented brief.

### Task 5. Look inside a run

Open **CloudWatch, GenAI Observability, Agent Observability** and open a trace.

**Checkpoint (my run):**

| Measure | Result |
|---|---|
| OTEL sessions / traces | 9 / 9 |
| Total tokens | about 324K |
| Total token cost | about $0.029 |
| AgentCore error rate / throttle rate | 0% / 0% |
| One trace | 84 spans, about 165K tokens, about $0.014, 0 system errors |

In the trace tree you can see each `chat` (model call) and each `execute_tool browser` step, so you can see exactly which pages the agent opened.

### Task 6. Give salespeople a "Brief me" page

Deploy the **Brightlane Account Brief** page from the lab kit (static page plus a small backend that calls the harness).

1. Open the page and enter the passcode.
2. Type a public company name such as `Monzo Bank`. Try an email address too: the page refuses it.
3. Click **Brief me** and wait a few minutes.

**Checkpoint:** the page shows the brief with numbered sources, a banner such as *Facts without a source: 0*, and the run time (my Monzo brief took 1:27). The page lets one brief run at a time because browsing costs more than a normal question.

---

## Troubleshooting (what I hit)

| Symptom | Cause | Fix |
|---|---|---|
| `runtimeSessionId ... length greater than or equal to 33` | Session ID too short, or the variable was not set (I typed `5=$(...)` instead of `S5=$(...)`) | Create the ID with `S5=$(cat /proc/sys/kernel/random/uuid)` and use `"$S5"` |
| `modelStreamErrorException: Model produced invalid sequence as part of ToolUse` | The model sometimes writes a malformed tool call | Run the same command again with a new session ID |
| `Brief found : NO` and a few `<thinking>` lines in the file | The run stopped before the brief was written | Re-run, then check again |
| `404 DOES NOT EXIST` in the checker | The agent cited a page that isn't there | Treat that fact as unverified. Tighten the instructions or check by hand |
| `401 exists, but the site blocks scripts` | The site blocks automated checks | Open the link yourself to confirm |

## What I learned

- Instructions are the agent. A stricter `system-prompt.md` changed behaviour without code.
- A citation number is a claim, not proof. Automate the check.
- It is safer for an agent to say "no brief" than to make one up.
- Traces make a web-browsing agent explainable.

## Clean up

Delete the CloudFormation stack `AgentCore-AccountBrief-default` (this removes the agent), then the web page resources you created in Task 6.

## Skills shown

Amazon Bedrock AgentCore (managed harness, Browser), Amazon Nova Lite, AgentCore CLI, CloudFormation, prompt design, source verification, CloudWatch GenAI Observability, least-privilege execution role, API Gateway, Lambda, CloudFront, S3.

---

*Built as part of Cloudboosta Academy AI on Cloud course.*
