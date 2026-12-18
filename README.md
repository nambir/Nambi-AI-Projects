# Nambi · AI projects

Four small, working AI applications. Each one shows a pattern that matters when you put AI in front of real users: **the model answers, but code and people stay in control.**

All data is synthetic. Nothing here has had production traffic.

| # | Project | Business problem | Main pieces | Where it runs | Source (private) |
|---|---|---|---|---|---|
| 1 | [P1-OpsAssistant](#p1-opsassistant) | Staff need answers from internal documents, but not every role may see every document. | Azure AI Search, Azure OpenAI, Content Understanding, Prompt Shields | Hosted on Azure (sign-in required) | [P1-OpsAssistant](https://github.com/nambir/P1-OpsAssistant) |
| 2 | [P2-InsuranceAssistant](#p2-insuranceassistant) | On an insurance call, the agent must give correct answers and say the required disclosures. | Azure AI Search, Azure OpenAI, Azure AI Speech, Prompt Shields | Hosted on Azure (sign-in required) | [P2-InsuranceAssistant](https://github.com/nambir/P2-InsuranceAssistant) |
| 3 | [P3-OrderSupportAssistant](#p3-ordersupportassistant) | Customers ask for refunds, but the assistant must not approve money itself. | LangChain, Azure OpenAI, SQLite | Runs locally | [P3-OrderSupportAssistant](https://github.com/nambir/P3-OrderSupportAssistant) |
| 4 | [P4-TeamHelpdeskAssistant](#p4-teamhelpdeskassistant) | Teams ask questions across company pages and want tickets drafted, without leaking restricted pages. | RAG, LangGraph, MCP, Azure OpenAI | Runs locally | [P4-TeamHelpdeskAssistant](https://github.com/nambir/P4-TeamHelpdeskAssistant) |

The source repositories are **private**, so those links open a "not found" page unless you have been given access. See [How to request access](#how-to-request-access).

**Common design:**

- **Permissions are enforced in code or in the search filter**, before the model sees anything. The model is never trusted to decide who may see what.
- **Actions that change something are drafts.** A person approves them.
- **Every project has an evaluation gate**: a fixed set of cases that must pass before a change is accepted.
- **Each screen shows a trace** of what the backend did, so the behaviour can be inspected.

## Live demos

P1 and P2 are hosted on Azure App Service behind Microsoft sign-in, so the links open a login page. Ask me for a guest invite and you can use them with your own account.

- P1: https://nambi-portfolio-demo.azurewebsites.net
- P2: https://nambi-insurance-demo.azurewebsites.net

P3 and P4 run locally. The screenshots below come from real runs against Azure OpenAI.

---

## P1-OpsAssistant

**What it does.** A governed assistant for operations work, in four parts:

1. **Governed Q&A.** Hybrid search (keyword plus vector) over policy documents. The user's role decides which documents are searched at all, so an employee cannot retrieve HR-only salary bands.
2. **Document intake.** Invoices are read with Azure Content Understanding and checked by rules (missing fields, totals that do not add up).
3. **Ops agent.** A model-driven agent that looks up orders. Reading runs immediately. A refund changes state, so it pauses for human approval. Prompt Shields screens the user's message and the text inside the order note for hidden instructions.
4. **Evaluation gate.** A fixed set of cases scored before changes are accepted.

A fifth tab de-identifies clinical-style notes. It works on synthetic notes only and is never meant for real patient data.

![P1 governed Q&A: the HR role sees salary bands](screenshots/p1-governed-qa.png)

*Governed Q&A. The role filter is applied inside the search query. The right side shows the steps the backend took.*

![P1 ops agent: a refund waits for approval](screenshots/p1-ops-agent.png)

*Ops agent. The model asked to refund order 1002. Nothing changes until a person selects Approve.*

**Source code:** https://github.com/nambir/P1-OpsAssistant (private repository; request access below)

**Stack:** Python, FastAPI, Azure AI Search, Azure OpenAI (chat and embeddings), Azure Content Understanding, Azure AI Content Safety (Prompt Shields), Azure Cosmos DB for the review queue, Azure App Service with Entra sign-in.

---

## P2-InsuranceAssistant

**What it does.** A copilot for an insurance call-centre agent. It plays a call turn by turn (from a script, pasted text or an audio file transcribed with Azure AI Speech). For each customer question it suggests an answer **only from approved content and shows the source**, or says it cannot find one. At the end it checks four required disclosures, writes a summary, and sends calls with missing disclosures to a review queue.

![P2 live call: suggestions with sources, disclosure check and summary](screenshots/p2-live-call.png)

*A call with missing disclosures. Each suggestion cites its source. The call was sent to the review queue.*

![P2 evaluation gate: all cases pass](screenshots/p2-evaluation.png)

*Evaluation gate. Eight fixed cases, including an injected instruction that must not be obeyed. In a pipeline this result would pass or fail a pull request.*

**Source code:** https://github.com/nambir/P2-InsuranceAssistant (private repository; request access below)

**Stack:** Python, FastAPI, Azure AI Search, Azure OpenAI, Azure AI Speech, Prompt Shields, Azure Cosmos DB, Azure App Service with Entra sign-in. Internal-only content is hidden from the agent role and visible to the reviewer role. The role switch in the demo is a dropdown, not real access control.

---

## P3-OrderSupportAssistant

**What it does.** A customer-support chat built with LangChain. Who the customer is gets decided **in code**, not by the model: the customer is verified before any order can be discussed. The model can call four tools. When a customer asks for a refund it creates a **draft**, and a staff member approves or rejects it on a separate screen. Return rules (return window, eligible items) live in code, not in the prompt.

![P3 customer chat: a refund draft is created, not a refund](screenshots/p3-chat.png)

*The customer confirms, and the assistant creates a draft. The right side lists the tool calls in order.*

![P3 staff desk: a person approves the draft](screenshots/p3-staff.png)

*The staff desk. The draft stays pending until a person approves it, and approving twice changes nothing.*

**Source code:** https://github.com/nambir/P3-OrderSupportAssistant (private repository; request access below)

**Stack:** Python, FastAPI, LangChain, Azure OpenAI, SQLite. Includes unit tests and a ten-case evaluation. It does **not** use LangGraph.

---

## P4-TeamHelpdeskAssistant

**What it does.** A work assistant over stand-ins for Confluence and Jira (my own small services, not the real Atlassian products).

- **Ask the docs.** Retrieval-augmented answers with citations. Retrieval checks the user's permissions first, so a user is told "not found" for a page they may not see. The screen shows where the time went (permissions, embedding, search, generation).
- **Assistant.** An agent searches for similar issues and drafts a ticket. A support lead must approve the draft before it becomes a ticket.
- **Reliability.** Retry with backoff on model errors, limits on prompt size, and a cap on agent steps.
- **Two agent versions.** A hand-written loop, and the same agent built as a LangGraph graph.
- **MCP server.** Three of the tools (search, find similar issues, draft a ticket) are also offered over the Model Context Protocol. The server's identity is fixed by whoever starts it, and it has no approve tool.

![P4 ask the docs: cited answer and a latency breakdown](screenshots/p4-ask.png)

*Ask the docs. The answer cites page P-101. The bar shows time per step, and the list shows which pages this user may see.*

![P4 assistant: the agent drafts a ticket for approval](screenshots/p4-assistant.png)

*Assistant. The agent checked for a similar issue, found none, and drafted a ticket. A person approves it.*

**Source code:** https://github.com/nambir/P4-TeamHelpdeskAssistant (private repository; request access below)

**Stack:** Python, FastAPI, Azure OpenAI (chat and embeddings), SQLite, LangChain core, LangGraph, MCP. Includes a test suite and an evaluation gate.

---

## What is not here

I would rather say it up front:

- No production traffic, load testing or real users.
- No Docker image or CI pipeline yet.
- Retrieval and permission checks are demo-sized: a handful of documents, not millions.
- The role and user switches in the demos are shortcuts, not real sign-in. (P1 and P2's hosted sites do use real Entra sign-in.)
- No evaluation library such as Ragas or DeepEval. The gates are my own fixed-case checks.
- P3 and P4 are not hosted.

## How to request access

The four source repositories are private:

- https://github.com/nambir/P1-OpsAssistant
- https://github.com/nambir/P2-InsuranceAssistant
- https://github.com/nambir/P3-OrderSupportAssistant
- https://github.com/nambir/P4-TeamHelpdeskAssistant

To ask for access (to the code or to the hosted demos), [open an issue on this repository](https://github.com/nambir/Nambi-AI-Projects/issues/new) with your GitHub username and which project you want to see. I will add you as a read-only collaborator, or invite you as a guest for the live demos. I am also glad to walk through the code in an interview.
