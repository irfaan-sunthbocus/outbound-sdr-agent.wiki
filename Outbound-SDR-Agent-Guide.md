<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📬 Outbound SDR Agent — Beginner's Guide</h1>
<p>Welcome! This page walks through <strong>every stage</strong> of the <code>outbound-sdr-agent</code> workflow — what it does, why it's built this way, and exactly how to configure it. Written for anyone new to n8n, not just for me-in-six-months. 🙂</p>
<blockquote>
<p>🔧 Looking for production setup, credentials, and the operating procedure instead? See <a href="https://claude.ai/blob/main/docs/SETUP.md"><code>docs/SETUP.md</code></a> and <a href="https://claude.ai/blob/main/docs/SOP.md"><code>docs/SOP.md</code></a> in the main repo. This page is the <em>learning</em> version — friendlier, more explanation, fewer assumptions.</p>
</blockquote>
<hr>
<h2>🗺️ The big picture</h2>
<pre><code class="language-mermaid">flowchart TD
    A[📥 Webhook: New Lead] --&gt; B{Duplicate in Salesforce?}
    B -- Yes --&gt; Z[⏭️ Skip]
    B -- No --&gt; C[➕ Create Lead in Salesforce]
    C --&gt; D[🔍 Find + Validate Email]
    D --&gt; E{Deliverable Email Found?}
    E -- No --&gt; Y[🛑 Stop, mark low quality]
    E -- Yes --&gt; F[🤖 Claude: Score Lead + Write Email]
    F --&gt; G[💾 Write score + rationale to Salesforce]
    G --&gt; H{Quality: Medium or High?}
    H -- No --&gt; Y
    H -- Yes --&gt; I[📤 Send Initial Email + Slack Alert]
    I --&gt; J[⏳ Wait 2 Days]
    J --&gt; K{Still Active?}
    K -- No --&gt; X[🛑 Halt — lead replied or stopped]
    K -- Yes --&gt; L[📧 Follow-up 1]
    L --&gt; M[⏳ Wait 2 Days]
    M --&gt; N{Still Active?}
    N -- No --&gt; X
    N -- Yes --&gt; O[📧 Follow-up 2 — sequence complete]
</code></pre>
<p><strong>In one sentence:</strong> a lead comes in, we find and validate an email for them, Claude decides if they're worth contacting and writes the email, and — if they're good — we send a 3-touch sequence that checks for a reply before every send.</p>
<hr>
<h2>🧩 Stage 1 — Trigger: Lead Input Webhook</h2>

Node | Type | What it does
-- | -- | --
Lead Input Webhook | Webhook | The workflow's front door. Listens for a POST request with a new lead's details.
Normalize Lead Data | Code | Cleans up whatever comes in — trims whitespace, lowercases the domain, builds a full_name field — so every node after this can rely on a predictable shape.


<p>Full step-by-step credential setup (including the Salesforce Connected App walkthrough) is in <a href="https://claude.ai/blob/main/docs/SETUP.md"><code>docs/SETUP.md</code></a>.</p>
<hr>
<h2>🧪 How to test it yourself</h2>
<ol>
<li>Import the workflow into n8n.</li>
<li>Attach all 6 credentials above (placeholders are marked <code>REPLACE_..._CRED_ID</code> in the JSON).</li>
<li>Click <strong>Listen for test event</strong> on the Webhook node.</li>
<li>Send a test payload:</li>
</ol>
<pre><code class="language-bash">curl -X POST "YOUR_TEST_URL" -H "Content-Type: application/json" -d '{"first_name":"Jamie","last_name":"Okafor","company":"Northwind Retail","domain":"northwindretail.com","title":"VP Marketing","linkedin_url":"linkedin.com/in/jamieokafor"}'
</code></pre>
<ol start="5">
<li>Watch it flow through — a new Lead should appear in Salesforce with score, rationale, and enrichment fields filled in.</li>
</ol>
<hr>
<h2>❓ Common questions (from teaching myself this build)</h2>
<p><strong>"Why is there a Wait node — won't that keep the workflow running for days?"</strong>
No — n8n's Wait node suspends the execution efficiently; it doesn't hold a server thread open. It resumes automatically when the time's up.</p>
<p><strong>"What happens if Hunter <em>and</em> the Claude fallback both fail?"</strong>
The lead still gets created in Salesforce (so nothing is lost), but it won't have a usable email, and NeverBounce will correctly mark it undeliverable, stopping it before any email attempt.</p>
<p><strong>"Why check status before Follow-up 1 <em>and</em> Follow-up 2 separately, instead of once at the start?"</strong>
Because a reply can arrive at any point during the sequence — checking only once, upfront, wouldn't catch a reply that comes in on day 3 while waiting for day 4's follow-up.</p>
<hr>
<h2>🔗 Related</h2>
<ul>
<li>💬 <a href="https://claude.ai/chat/Reply-Classifier-Agent-Guide">Reply Classifier Agent Guide</a> — the companion workflow that watches for replies and is what makes the status checks above actually mean something</li>
<li>📄 Main repo <a href="https://claude.ai/blob/main/README.md">README</a> — the technical/production overview</li>
</ul></body></html><!--EndFragment-->
</body>
</html># 📬 Outbound SDR Agent — Beginner's Guide

Welcome! This page walks through **every stage** of the `outbound-sdr-agent` workflow — what it does, why it's built this way, and exactly how to configure it. Written for anyone new to n8n, not just for me-in-six-months. 🙂

> 🔧 Looking for production setup, credentials, and the operating procedure instead? See [`[docs/SETUP.md](https://claude.ai/blob/main/docs/SETUP.md)`](../blob/main/docs/SETUP.md) and [`[docs/SOP.md](https://claude.ai/blob/main/docs/SOP.md)`](../blob/main/docs/SOP.md) in the main repo. This page is the *learning* version — friendlier, more explanation, fewer assumptions.

---

## 🗺️ The big picture

```mermaid
flowchart TD
    A[📥 Webhook: New Lead] --> B{Duplicate in Salesforce?}
    B -- Yes --> Z[⏭️ Skip]
    B -- No --> C[➕ Create Lead in Salesforce]
    C --> D[🔍 Find + Validate Email]
    D --> E{Deliverable Email Found?}
    E -- No --> Y[🛑 Stop, mark low quality]
    E -- Yes --> F[🤖 Claude: Score Lead + Write Email]
    F --> G[💾 Write score + rationale to Salesforce]
    G --> H{Quality: Medium or High?}
    H -- No --> Y
    H -- Yes --> I[📤 Send Initial Email + Slack Alert]
    I --> J[⏳ Wait 2 Days]
    J --> K{Still Active?}
    K -- No --> X[🛑 Halt — lead replied or stopped]
    K -- Yes --> L[📧 Follow-up 1]
    L --> M[⏳ Wait 2 Days]
    M --> N{Still Active?}
    N -- No --> X
    N -- Yes --> O[📧 Follow-up 2 — sequence complete]
```

**In one sentence:** a lead comes in, we find and validate an email for them, Claude decides if they're worth contacting and writes the email, and — if they're good — we send a 3-touch sequence that checks for a reply before every send.

---

## 🧩 Stage 1 — Trigger: Lead Input Webhook

| Node | Type | What it does |
|---|---|---|
| `Lead Input Webhook` | Webhook | The workflow's front door. Listens for a `POST` request with a new lead's details. |
| `Normalize Lead Data` | Code | Cleans up whatever comes in — trims whitespace, lowercases the domain, builds a `full_name` field — so every node after this can rely on a predictable shape. |

**⚙️ How to configure:**
- HTTP Method: `POST`, Path: `new-lead`
- Response Mode: `When Last Node Finishes`

**💡 Why it's built this way:** Nothing downstream ever reads the raw webhook body directly — it always reads from `Normalize Lead Data`'s clean output. This means if your lead source ever changes its field names, you only fix one node.

---

## 🧩 Stage 2 — Dedup Check & Create

| Node | Type | What it does |
|---|---|---|
| `SF - Dedup Check` | Salesforce (Get Many) | Searches Salesforce for an existing Lead with the same Company + Last Name. |
| `Is New Lead?` | IF | Branches: found something → treat as duplicate. Found nothing → it's genuinely new. |
| `Duplicate - Skip` | Set | Dead-end branch — marks it and stops. |
| `SF - Create Lead` | Salesforce (Create) | Creates a brand-new Lead record. |

**⚙️ How to configure:** Needs a Salesforce OAuth2 credential (see the 🔐 Credentials section below).

**💡 Why it's built this way:** Without this check, submitting the same lead twice (e.g. a webhook retry) would create two duplicate CRM records. Checking *before* creating is the fix — always look before you write.

---

## 🧩 Stage 3 — Email Enrichment Waterfall

| Node | Type | What it does |
|---|---|---|
| `Hunter - Find Email` | HTTP Request | Asks Hunter.io: "given this name + domain, what's their email?" |
| `Hunter Found Email?` | IF | Did Hunter actually return one? |
| `Normalize Hunter Result` | Set | Standardizes Hunter's response into `email` / `email_confidence` / `enrichment_source`. |
| `Claude - Guess Email` | HTTP Request | **Fallback** — if Hunter comes up empty, ask Claude to guess the most likely email pattern (e.g. `first.last@company.com`). |
| `Normalize AI Result` | Set | Same standardized shape as above, but confidence is capped lower (50) since it's a guess. |
| `Merge Email Sources` | Merge | Combines whichever branch actually fired into one output. |

**⚙️ How to configure:** Hunter API key as a Query Auth credential. Claude call uses your Anthropic credential (see below).

**💡 Why it's built this way:** Real APIs fail or come up empty sometimes. Rather than the whole workflow crashing when Hunter has no data, it gracefully falls through to an AI-generated guess — worse confidence, but the lead still moves forward instead of getting stuck.

---

## 🧩 Stage 4 — Email Validation

| Node | Type | What it does |
|---|---|---|
| `NeverBounce - Validate` | HTTP Request | Checks if the email address actually exists and can receive mail. |
| `Email Deliverable?` | IF | Passes if NeverBounce says `valid`, **or** it's a `catchall` domain but our confidence was already ≥85. |

**💡 Why it's built this way:** Finding an email isn't the same as it being real. This stage stops the pipeline from wasting a personalized email (and your sender reputation) on an address that will just bounce.

---

## 🧩 Stage 5 — AI Scoring & Email Writing

| Node | Type | What it does |
|---|---|---|
| `Claude - Score + Write Email` | HTTP Request | **One Claude call, two jobs:** scores the lead's fit (0–100) *and* drafts a short, personalized cold email — returned together as one JSON object. |
| `Parse AI Output` | Code | Reads Claude's response. If it's not valid JSON for any reason, falls back to a safe "low quality, flagged for review" record instead of crashing. |

**⚙️ How to configure:** The `system` prompt inside this node defines your ICP (ideal customer profile) — edit it to describe *your* actual product and target buyer.

**💡 Why it's built this way:** Combining scoring + writing into one call (instead of two separate ones) is cheaper and faster, and it means the email always reflects the same reasoning that produced the score.

---

## 🧩 Stage 6 — Write-back & Quality Gate

| Node | Type | What it does |
|---|---|---|
| `SF - Update Enrichment` | Salesforce (Update) | Writes the score, rationale, enrichment source, and confidence back onto the Lead. |
| `Quality Gate (Med/High)` | IF | Only `medium` or `high` scoring leads get emailed. `low` scores stop here. |
| `SF - Mark Low Quality (No Send)` | Salesforce (Update) | For anyone who didn't clear the bar — marks the sequence `Stopped` so it's clear nothing further will happen. |

**💡 Why it's built this way:** Salesforce is the single source of truth — anyone looking at the Lead record (not just someone with n8n access) can see exactly what the AI decided and why.

---

## 🧩 Stage 7 — Send & The 3-Touch Cadence

| Node | Type | What it does |
|---|---|---|
| `Send Initial Email` | Gmail | Sends the AI-written email. |
| `SF - Mark Active (Step 1)` | Salesforce (Update) | Sets `Outreach_Sequence_Status__c` to `Active`, `Sequence_Step__c` to `1`. |
| `Notify Team - Started` | Slack | Posts an alert so the team can see outreach kicked off. |
| `Wait 2 Days` | Wait | Pauses the workflow — literally waits, doesn't poll. |
| `SF - Check Status Before FU1` + `Still Active? (Before FU1)` | Salesforce (Get) + IF | 🔑 **The important bit** — before sending Follow-up 1, re-check the Lead's status in Salesforce. If a reply already changed it, halt instead of sending. |
| `Follow-Up 1 (Day 2)` | Gmail | Sends if — and only if — the check above passed. |
| *(same pattern repeats)* | | `Wait 2 More Days` → status check → `Follow-Up 2 (Day 4)` |

**💡 Why it's built this way — this is the most important design decision in the whole workflow:** A naive sequence just fires on a timer no matter what. This one re-checks Salesforce before *every single send*. If the companion `reply-classifier-agent` workflow has already marked the lead as replied, stopped, or snoozed, the cadence halts automatically — nobody gets an awkward follow-up after they already said no.

---

## 🔐 Credentials you'll need

| Credential | Where to get it | Used for |
|---|---|---|
| Salesforce OAuth2 | Your Salesforce Connected App | Dedup, create, and update Lead records |
| Anthropic (Header Auth, `x-api-key`) | console.anthropic.com | Email guessing + scoring/writing |
| Hunter.io (Query Auth) | hunter.io dashboard | Primary email finder |
| NeverBounce (Query Auth) | neverbounce.com dashboard | Email validation |
| Gmail OAuth2 | Google Cloud Console | Sending emails |
| Slack API | api.slack.com/apps | Team notifications |

Full step-by-step credential setup (including the Salesforce Connected App walkthrough) is in [`[docs/SETUP.md](https://claude.ai/blob/main/docs/SETUP.md)`](../blob/main/docs/SETUP.md).

---

## 🧪 How to test it yourself

1. Import the workflow into n8n.
2. Attach all 6 credentials above (placeholders are marked `REPLACE_..._CRED_ID` in the JSON).
3. Click **Listen for test event** on the Webhook node.
4. Send a test payload:

```bash
curl -X POST "YOUR_TEST_URL" -H "Content-Type: application/json" -d '{"first_name":"Jamie","last_name":"Okafor","company":"Northwind Retail","domain":"northwindretail.com","title":"VP Marketing","linkedin_url":"linkedin.com/in/jamieokafor"}'
```

5. Watch it flow through — a new Lead should appear in Salesforce with score, rationale, and enrichment fields filled in.

---

## ❓ Common questions (from teaching myself this build)

**"Why is there a Wait node — won't that keep the workflow running for days?"**
No — n8n's Wait node suspends the execution efficiently; it doesn't hold a server thread open. It resumes automatically when the time's up.

**"What happens if Hunter *and* the Claude fallback both fail?"**
The lead still gets created in Salesforce (so nothing is lost), but it won't have a usable email, and NeverBounce will correctly mark it undeliverable, stopping it before any email attempt.

**"Why check status before Follow-up 1 *and* Follow-up 2 separately, instead of once at the start?"**
Because a reply can arrive at any point during the sequence — checking only once, upfront, wouldn't catch a reply that comes in on day 3 while waiting for day 4's follow-up.

---

## 🔗 Related

- 💬 [[Reply Classifier Agent Guide](https://claude.ai/chat/Reply-Classifier-Agent-Guide)](Reply-Classifier-Agent-Guide) — the companion workflow that watches for replies and is what makes the status checks above actually mean something
- 📄 Main repo [[README](https://claude.ai/blob/main/README.md)](../blob/main/README.md) — the technical/production overview