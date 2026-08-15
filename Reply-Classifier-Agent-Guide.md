# 💬 Reply Classifier Agent — Beginner's Guide

This is the companion workflow to [Outbound SDR Agent](Outbound-SDR-Agent-Guide) — it watches for replies, figures out what they mean, and updates Salesforce so the sending workflow knows to stop, pause, or hand off to a human.

> 🔧 Looking for production setup and the operating procedure instead? See [`docs/SETUP.md`](../blob/main/docs/SETUP.md) and [`docs/SOP.md`](../blob/main/docs/SOP.md) in the main repo.

---

## 🗺️ The big picture

```mermaid
flowchart TD
    A[📨 Gmail Trigger: New Reply] --> B[🤖 Claude: Classify Intent]
    B --> C{What kind of reply?}
    C -- Interested --> D[🎉 Slack Alert to Team]
    D --> E[💾 Salesforce: Replied - Interested]
    C -- Not Interested --> F[💾 Salesforce: Replied - Not Interested]
    C -- Not Now --> G[💾 Salesforce: Snoozed]
```

**In one sentence:** every reply gets read by Claude, sorted into one of three buckets, and the Lead's status in Salesforce is updated accordingly — a positive reply also pings the team on Slack so a human takes over.

---

## 🧩 Stage 1 — Trigger: Monitor Gmail Replies

| Node | Type | What it does |
|---|---|---|
| `Monitor Gmail Replies` | Gmail Trigger | Polls the inbox every minute for unread messages matching the reply filter. |

**⚙️ How to configure:** Attach your Gmail OAuth2 credential (the same one used in the sending workflow works fine here too).

**💡 Why it's built this way:** This is a completely separate n8n workflow from `outbound-sdr-agent` — it runs on its own schedule, watching the inbox independently. It doesn't need to know anything about the sending workflow directly.

---

## 🧩 Stage 2 — Classify the Reply

| Node | Type | What it does |
|---|---|---|
| `Claude - Classify Reply` | HTTP Request | Sends the reply's subject + body to Claude with a constrained prompt: is this person `interested`, `not_interested`, or is it just bad timing (`not_now`)? |
| `Parse Classification` | Code | Reads Claude's JSON response. If parsing fails for any reason, it **defaults to `not_now`** rather than guessing wrong in either direction. |

**💡 Why it defaults to `not_now` on failure, specifically:** Think about the two ways this could go wrong. Defaulting to `interested` on a parse error could ping the team about nothing. Defaulting to `not_interested` could wrongly kill a sequence with someone who was actually engaging. `not_now` is the safe middle ground — it just snoozes and re-checks later, so a parsing glitch can't cause real harm in either direction.

---

## 🧩 Stage 3 — Route by Reply Type

| Node | Type | What it does |
|---|---|---|
| `Route by Reply Type` | Switch | A 3-way branch based on the classified category. |

**💡 Why a Switch instead of three separate IF nodes:** One node, one place to see all three outcomes at a glance — easier to maintain than three nested conditionals.

---

## 🧩 Stage 4 — The Three Outcomes

### 🎉 Interested
| Node | Type | What it does |
|---|---|---|
| `Notify Team - Interested` | Slack | Posts the lead's details, the reply snippet, and Claude's reasoning to your team channel. |
| `SF - Find Lead (Interested)` → `SF - Mark Interested` | Salesforce | Looks up the Lead by email, sets status to `Replied - Interested`. |

### 🚫 Not Interested
| Node | Type | What it does |
|---|---|---|
| `SF - Find Lead (Not Interested)` → `SF - Mark Not Interested (Stop)` | Salesforce | Sets status to `Replied - Not Interested`. This is what makes the sending workflow's status-check gate halt any remaining follow-ups. |

### 😴 Not Now
| Node | Type | What it does |
|---|---|---|
| `SF - Find Lead (Not Now)` → `SF - Mark Snoozed` | Salesforce | Sets status to `Snoozed` — same effect on the cadence (it halts), but framed as "circle back later" rather than a hard no. |

**💡 Why look up the Lead by email in each branch, rather than passing an ID through?** This workflow starts from a Gmail reply, not from the original webhook — it has no idea which Lead this is until it reads the sender's email address and searches Salesforce for it. Email is the one reliable link between "a reply arrived" and "which CRM record this belongs to."

---

## 🔗 How this connects to the sending workflow

This is the part worth really understanding, because it's the single most important design decision across *both* workflows:

> The two workflows never talk to each other directly. They're linked **only** through the Lead's `Outreach_Sequence_Status__c` field in Salesforce.

- `outbound-sdr-agent` **reads** this field before every follow-up send.
- `reply-classifier-agent` is the **only thing that writes** a non-`Active` value to it (aside from the initial quality-gate stop).

This is a deliberate architecture choice, not an accident: it means either workflow can be changed, redeployed, or even temporarily paused without breaking the other, because they don't depend on each other being "awake" at the same time — they only depend on Salesforce being up to date. If you ever want to add a third workflow (say, a LinkedIn-reply handler), it just needs to follow the same rule: read the status before acting, write the status when something changes.

---

## 🔐 Credentials you'll need

| Credential | Used for |
|---|---|
| Gmail OAuth2 | Watching for replies |
| Anthropic (Header Auth, `x-api-key`) | Classifying reply intent |
| Salesforce OAuth2 | Looking up and updating the Lead |
| Slack API | Alerting the team on a positive reply |

Same credentials as the sending workflow — reuse them rather than creating duplicates.

---

## 🧪 How to test it yourself

1. Import the workflow and attach credentials.
2. Manually reply to a test email sent by the `outbound-sdr-agent` workflow (or just send yourself a matching subject line).
3. Wait up to a minute for the Gmail Trigger to poll, or manually execute the workflow once from the n8n canvas to test immediately.
4. Check: did the classification look right? Did the correct Salesforce field update? If it was "interested," did Slack fire?

---

## ❓ Common questions

**"What if the same person replies twice?"**
Each reply runs the workflow again independently — a second "interested" reply just re-confirms the same status; it doesn't cause a problem, but it's worth knowing this isn't deduplicated.

**"Why poll every minute instead of using a proper push notification?"**
Simpler to set up and completely sufficient for typical reply volume — a proper Gmail push subscription is a fair upgrade if you're ever handling very high volume.

**"What happens to Sequence_Step__c when a reply comes in?"**
It's untouched here — only `Outreach_Sequence_Status__c` changes. `Sequence_Step__c` stays as a record of how far the cadence got before it was halted, which is genuinely useful history.

---

## 🔗 Related

- 📬 [Outbound SDR Agent Guide](Outbound-SDR-Agent-Guide) — the workflow this one is watching over
- 📄 Main repo [README](../blob/main/README.md) — the technical/production overview
