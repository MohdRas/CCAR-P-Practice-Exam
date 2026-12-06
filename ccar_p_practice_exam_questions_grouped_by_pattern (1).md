# Claude Certified Architect – Professional (CCAR-P) Practice Questions

This deduplicated reference organizes all unique practice questions from our session into CCAR-P exam pattern groups. Each question includes its full prompt, options, and verified correct answer.

## Group 1: Architecture Patterns, Multi-Agent Coordination & Workflow Design

### Q2

For each scenario, select the most appropriate architectural pattern. Options may be used more than once.
Scenario: Diagnosing why a data pipeline's output is wrong, where each log query's result determines what to inspect next

* A. Autonomous agent

* B. Single augmented LLM call

* C. Multi-agent system

* D. Fixed workflow

**Correct Answer:** A. Autonomous agent

### Q6

An architect is deciding between a fixed workflow and an autonomous agent for a new solution. Which TWO characteristics of the problem most strongly favour the fixed workflow?

* A. The processing steps are known in advance and are the same for every request

* B. Inputs arrive in unpredictable formats that require dynamic, adaptive handling per request

* C. The task benefits from creative exploration of multiple alternative solution paths

* D. The business requires each step to be individually auditable and exactly reproducible

**Correct Answer:** A. The processing steps are known in advance and are the same for every request; D. The business requires each step to be individually auditable and exactly reproducible

### Q10

A loan-origination solution uses four specialist agents: intake, fraud screening, policy validation, and payout calculation. The business requires a complete, ordered audit trail, and later agents must not run if an earlier agent flags an exception. Which orchestration strategy satisfies these requirements?

* A. A shared message board that all four specialist agents continuously monitor and respond to opportunistically as new items appear

* B. Running all four agents in parallel and merging their outputs into one decision at the end

* C. A supervisor/orchestrator invoking each specialist in sequence, recording outcomes, and halting the chain on any exception

* D. Peer-to-peer handoffs where each agent independently decides which agent should be invoked next

**Correct Answer:** C. A supervisor/orchestrator invoking each specialist in sequence, recording outcomes, and halting the chain on any exception

### Q12

For each scenario, select the most appropriate architectural pattern. Options may be used more than once.
Scenario: Summarising each recorded meeting into a CRM note, with the account record retrieved for context

* A. Single augmented LLM call

* B. Multi-agent system

* C. Autonomous agent

* D. Fixed workflow

**Correct Answer:** A. Single augmented LLM call

### Q14

For each scenario, select the most appropriate architectural pattern. Options may be used more than once.
Scenario: A merger screen requiring legal, financial, and technical assessments, each needing its own tools and specialist context, coordinated into one recommendation

* A. Multi-agent system

* B. Autonomous agent

* C. Single augmented LLM call

* D. Fixed workflow

**Correct Answer:** A. Multi-agent system

### Q23

A global manufacturer needs agents over product documentation that differs substantially by region, with different regulatory annexes per market. Which decomposition is most appropriate?

* A. No decomposition: one agent with all regional corpora loaded

* B. By user seniority: a junior agent and a senior agent

* C. By capability: a retrieval agent, a reasoning agent and a formatting agent

* D. By data domain: one scoped agent per region with its own corpus and rules

**Correct Answer:** D. By data domain: one scoped agent per region with its own corpus and rules

### Q41

Which combination correctly describes the "augmented LLM," the basic building block most production agent architectures compose from?

* A. An LLM augmented with retrieval for external knowledge, tools for external actions, and memory for state

* B. A generator model paired with a separate verifier model that cross-checks each output before it is returned to the caller

* C. A model with fine-tuned weights plus a reinforcement-learning layer adapting to user feedback

* D. A base model paired with a larger context window and higher output token budgets, so more knowledge fits in every request

**Correct Answer:** A. An LLM augmented with retrieval for external knowledge, tools for external actions, and memory for state

### Q54

For each scenario, select the most appropriate architectural pattern. Options may be used more than once.
Scenario: A quarterly board pack generated through the same six steps every cycle: gather, validate, analyse, chart, format, distribute

* A. Fixed workflow

* B. Single augmented LLM call

* C. Multi-agent system

* D. Autonomous agent

**Correct Answer:** A. Fixed workflow

### Q63

A team is documenting the risks of moving from an assistant that only answers questions to an agent that can also act on internal systems. Which TWO risks are genuinely introduced by that change?

* A. The system now requires a larger context window than a question-answering assistant

* B. An action taken on a mistaken premise may be irreversible, so an error becomes a consequence rather than a wrong answer

* C. Content encountered during a task can carry instructions that turn into unauthorised actions

* D. Responses become longer, so per-request token cost rises

* E. \[Cut off at bottom of screenshot\] ... on a single model provider for a

**Correct Answer:** B. An action taken on a mistaken premise may be irreversible, so an error becomes a consequence rather than a wrong answer; C. Content encountered during a task can carry instructions that turn into unauthorised actions

### Q74

In a multi-agent design with three worker agents, where should task assignment, result merging and failure isolation live?

* A. In a coordinator that sits outside every worker agent

* B. Distributed across all workers by consensus

* C. Inside the most capable worker agent, which also coordinates its peers

* D. In the system prompt of each worker

**Correct Answer:** A. In a coordinator that sits outside every worker agent

### Q80

For each scenario, select the most appropriate architectural pattern. Options may be used more than once.
Scenario: Translating each inbound support ticket into English, with a glossary of approved terminology supplied as context

* A. Multi-agent system

* B. Fixed workflow

* C. Single augmented LLM call

* D. Autonomous agent

**Correct Answer:** C. Single augmented LLM call

### Q90

A bank needs a document-review system where four processing steps are fixed and auditable, but one step requires open-ended investigation of linked records. A p95 latency SLA of eight seconds applies. What is the strongest recommendation?

* A. A workflow with one bounded agentic step - capped iterations, tool budget and a deterministic fallback

* B. Drop the latency SLA, since agentic behaviour cannot be bounded

* C. Replace the investigation step with a larger retrieval window

* D. Make the whole system agentic so the model can optimise the path

**Correct Answer:** A. A workflow with one bounded agentic step - capped iterations, tool budget and a deterministic fallback

## Group 2: Model Tier Selection, Reasoning Effort, Cost & Latency Optimization

### Q3

For each workload, select the model tier that is the most defensible starting point. Options may be used more than once.
Workload: Extracting six known fields from a fixed-layout form at high volume

* A. Fastest, lowest-cost tier

* B. Mid, balanced tier

* C. Most capable tier

**Correct Answer:** A. Fastest, lowest-cost tier

### Q21

An architect is deciding where step-by-step reasoning is worth its latency and token cost. Which TWO characteristics most reliably indicate a task will benefit?

* A. Observed errors are reasoning slips - correct facts assembled wrongly - rather than missing knowledge

* B. The task runs at high volume, so any accuracy gain is multiplied across many requests

* C. The expected output is long, running to several hundred words

* D. The prompt itself is long, containing extensive reference material

* E. The answer requires combining several intermediate results that are not individually stated in the input

**Correct Answer:** A. Observed errors are reasoning slips - correct facts assembled wrongly - rather than missing knowledge; E. The answer requires combining several intermediate results that are not individually stated in the input

### Q26

For each workload, select the model tier that is the most defensible starting point. Options may be used more than once.
Workload: A multi-step research agent that plans its own approach across dozens of tool calls per task

* A. Fastest, lowest-cost tier

* B. Most capable tier

* C. Mid, balanced tier

**Correct Answer:** B. Most capable tier

### Q27

For each workload, select the model tier that is the most defensible starting point. Options may be used more than once.
Workload: Routing four million short messages a day into eight queues, where the tiers score within a point of each other

* A. Most capable tier

* B. Fastest, lowest-cost tier

* C. Mid, balanced tier

**Correct Answer:** B. Fastest, lowest-cost tier

### Q48

For each workload, select the model tier that is the most defensible starting point. Options may be used more than once.
Workload: Drafting a legal position that a partner will review, at roughly forty documents a week

* A. Most capable tier

* B. Mid, balanced tier

* C. Fastest, lowest-cost tier

**Correct Answer:** A. Most capable tier

### Q51

An interactive assistant's p95 is 2.9 seconds against a 2-second target. Its pipeline is: build prompt from a large static policy block, run three independent retrieval calls in sequence, then generate. Which TWO changes cut latency with the least risk to answer quality?

* A. \[Cut off at top of screenshot\]

* B. Issue the three independent retrieval calls concurrently instead of one after another

* C. Lower the maximum output tokens so the model is forced to finish generating sooner

* D. Place the static policy block first under a cache breakpoint so repeat requests skip re-processing it

* E. Drop the retrieval stage for questions the model is likely to answer correctly from general knowledge

**Correct Answer:** B. Issue the three independent retrieval calls concurrently instead of one after another; D. Place the static policy block first under a cache breakpoint so repeat requests skip re-processing it

### Q59

A code-review agent runs every diff at the highest reasoning effort. Review quality is excellent, but p95 latency is 40 seconds and developers have started merging without waiting. Evaluation shows effort makes almost no difference on diffs under 50 lines. What is the best configuration change?

* A. Route small diffs to a lower effort setting and reserve high effort for large or security-sensitive diffs, justified by the per-tier evaluation

* B. Keep maximum effort and run reviews asynchronously, posting results to the pull request whenever they finish

* C. Reduce effort for every review to the lowest setting and accept the quality loss in exchange for adoption

* D. Keep maximum effort but stream partial findings so developers see progress while the review completes

**Correct Answer:** A. Route small diffs to a lower effort setting and reserve high effort for large or security-sensitive diffs, justified by the per-tier evaluation

### Q72

An e-commerce support agent has grown past 40 tools across orders, refunds, inventory, and shipping. Tool-selection accuracy has fallen, input costs have risen, and prompt-cache hit rates drop after each tool addition. All capabilities must remain available. Which TWO changes most directly address the degradation?

* A. Consolidate overlapping tools and rewrite each description to state precisely when it should be invoked

* B. Adopt the tool search tool and mark rarely used tools for deferred loading, so schemas enter context only when relevant

* C. Move the complete tool list into the system prompt so it occupies a stable, cacheable position

* D. Set tool_choice to force a tool call on every turn so the agent always commits instead of answering from stale context

**Correct Answer:** A. Consolidate overlapping tools and rewrite each description to state precisely when it should be invoked; B. Adopt the tool search tool and mark rarely used tools for deferred loading, so schemas enter context only when relevant

### Q73

A team applied chain-of-thought prompting uniformly across their platform. It improved a complex claims-adjudication feature, but a simple field-extraction endpoint is now slower and more expensive with no measurable accuracy gain. What should the architect conclude?

* A. Chain-of-thought should be removed platform-wide, since it roughly doubles token usage

* B. Chain-of-thought only produces measurable gains on the largest model in the family

* C. Chain-of-thought earns its cost on multi-step reasoning but adds latency without benefit on simple extraction; apply it selectively per task

* D. The extraction endpoint needs an even longer and more detailed reasoning prompt before the chain-of-thought benefit begins to appear on that task

**Correct Answer:** C. Chain-of-thought earns its cost on multi-step reasoning but adds latency without benefit on simple extraction; apply it selectively per task

### Q76

A high-volume application has a large, mostly static prompt and rising per-request costs. Which TWO techniques most directly reduce per-request cost while preserving capability?

* A. \[Cut off at top of screenshot\]

* B. Increase maximum output tokens to reduce the number of follow-up requests users need

* C. Load specialised instructions on demand (modular prompts or Skills) instead of including everything in every request

* D. Relocate all the static content from the system prompt into the user message instead

* E. Structure the prompt so the static prefix is cacheable, and enable prompt caching on it

**Correct Answer:** C. Load specialised instructions on demand (modular prompts or Skills) instead of including everything in every request; E. Structure the prompt so the static prefix is cacheable, and enable prompt caching on it

### Q87

A team is choosing which model tier to use for a new document-classification service. Which TWO factors should carry the most weight?

* A. The largest context window available in the family, so the design is never constrained later

* B. The latency and cost envelope the use case imposes, and whether each tier fits inside it at expected volume

* C. Measured accuracy of each candidate tier on a representative labelled sample of this task

* D. The tier the provider's documentation lists first in its model overview

* E. Which tier was released most recently, since newer releases generally \[cut off at bottom\]

**Correct Answer:** B. The latency and cost envelope the use case imposes, and whether each tier fits inside it at expected volume; C. Measured accuracy of each candidate tier on a representative labelled sample of this task

### Q104

A retailer states that its support automation must cut cost per contact, and that current quality is already acceptable. Two designs pass functional review: a balanced-tier single call, and a capable-tier call with a verification step that lifts accuracy by two points. Which should the architect recommend?

* A. Whichever the engineering team prefers to maintain

* B. The balanced-tier single call, because it satisfies the stated cost constraint

* C. Run both in production indefinitely and compare

* D. The capable-tier design, because higher accuracy is always preferable

**Correct Answer:** B. The balanced-tier single call, because it satisfies the stated cost constraint

### Q105

For each workload, select the model tier that is the most defensible starting point. Options may be used more than once.
Workload: Summarising a meeting transcript into a CRM note, with the account record supplied as context

* A. Mid, balanced tier

* B. Fastest, lowest-cost tier

* C. Most capable tier

**Correct Answer:** A. Mid, balanced tier

### Q106

A support platform must cut per-ticket cost without a measurable quality drop. Analysis shows 70% of tickets are simple factual lookups and 30% need multi-step reasoning. What is the strongest design?

* A. Route with a fast-tier triage step that escalates the hard slice to a capable tier

* B. Use chain-of-thought prompting on the fast tier for all tickets

* C. Keep everything on the top capability tier and negotiate a discount

* D. Move all traffic to the fast tier and accept the quality drop

**Correct Answer:** A. Route with a fast-tier triage step that escalates the hard slice to a capable tier

## Group 3: Retrieval (RAG), Chunking, Context Strategy & Prompt Engineering

### Q8

For each retrieval need, select the strategy that best matches the data shape and query pattern. Options may be used more than once.
Retrieval need: A product search where users type either a natural description or an exact model code such as MX-77/2

* A. Lexical/exact-match search

* B. Hybrid semantic and lexical

* C. Semantic vector search

* D. Structured query over metadata

**Correct Answer:** B. Hybrid semantic and lexical

### Q19

For each retrieval need, select the strategy that best matches the data shape and query pattern. Options may be used more than once.
Retrieval need: Listing all invoices above 10,000 euros raised in the last quarter

* A. Semantic vector search

* B. Lexical/exact-match search

* C. Hybrid semantic and lexical

* D. Structured query over metadata

**Correct Answer:** D. Structured query over metadata

### Q20

An architect is weighing progressive discovery (loading tools and context on demand) against a monolithic strategy (everything in context up front). Which TWO situations most strongly favour progressive discovery?

* A. The solution uses three tools, and all three are needed on essentially every single request

* B. Requests must complete within a single model invocation with no intermediate steps allowed

* C. The solution has a large catalogue of tools and reference material, of which only a small subset is relevant to any single request

* D. The context budget is constrained, and stuffing everything up front measurably degrades response quality

**Correct Answer:** C. The solution has a large catalogue of tools and reference material, of which only a small subset is relevant to any single request; D. The context budget is constrained, and stuffing everything up front measurably degrades response quality

### Q34

Users mostly ask for specific values - part tolerances, error code meanings, fee amounts - from a technical catalogue. Which chunking approach fits best?

* A. Page-level chunks with no overlap

* B. Whole-document chunks to guarantee context is never lost

* C. Randomised chunk sizes to cover both cases

* D. Small sentence or paragraph chunks for precise semantic matching

**Correct Answer:** D. Small sentence or paragraph chunks for precise semantic matching

### Q36

For each retrieval need, select the strategy that best matches the data shape and query pattern. Options may be used more than once.
Retrieval need: Answering "what does our policy say about overtime for night shifts" over long prose handbooks

* A. Structured query over metadata

* B. Lexical/exact-match search

* C. Semantic vector search

* D. Hybrid semantic and lexical

**Correct Answer:** C. Semantic vector search

### Q37

For each retrieval need, select the strategy that best matches the data shape and query pattern. Options may be used more than once.
Retrieval need: Finding clauses that mean the same thing as a supplied paragraph, regardless of the wording used

* A. Hybrid semantic and lexical

* B. Lexical/exact-match search

* C. Structured query over metadata

* D. Semantic vector search

**Correct Answer:** D. Semantic vector search

### Q38

A RAG assistant gives a confident, specific answer that is factually wrong. To determine whether this is a retrieval failure or a generation failure, what should be inspected first?

* A. The pinned model version in the API call, in case a silent version change altered behavior

* B. The system prompt, checking whether it instructs the model to answer only from provided context

* C. The reasoning effort configured for the endpoint, since a lower setting can make the model commit before checking its evidence

* D. The retrieved chunks for that request: did the correct information actually reach the model's context?

**Correct Answer:** D. The retrieved chunks for that request: did the correct information actually reach the model's context?

### Q45

After a nightly documentation refresh, a RAG assistant intermittently answers from superseded content. Which TWO measures most directly address this?

* A. Instructing the model in the system prompt to prefer the most recently dated source whenever retrieved documents disagree

* B. An automated re-indexing pipeline that validates completeness and embedding consistency after every content refresh

* C. A weekly manual spot-check reviewing ten randomly selected answers for stale citations

* D. Document versioning metadata in the index, with retrieval filtering out superseded versions at query time

**Correct Answer:** B. An automated re-indexing pipeline that validates completeness and embedding consistency after every content refresh; D. Document versioning metadata in the index, with retrieval filtering out superseded versions at query time

### Q46

A team defends loading its entire 40-tool catalogue and full reference material into every request, arguing that the model "can just ignore what it does not need". Which TWO consequences most directly contradict that argument?

* A. Providers reject requests whose tool list exceeds a small fixed maximum, so the design will stop working as the catalogue grows

* B. Every request pays for the whole catalogue, so cost scales with the catalogue rather than with what the request uses

* C. Irrelevant tools and text compete for attention with relevant ones, measurably degrading selection and answer quality

* D. Loading many tools prevents the use of prompt caching, because tool definitions are never cacheable

**Correct Answer:** B. Every request pays for the whole catalogue, so cost scales with the catalogue rather than with what the request uses; C. Irrelevant tools and text compete for attention with relevant ones, measurably degrading selection and answer quality

### Q52

A corpus mixes long policy prose with dense numeric tables that readers rely on as whole units. A uniform 512-token windowing scheme splits several tables across chunk boundaries. Which TWO indexing decisions most improve answer quality?

* A. \[Cut off at top of screenshot\] ... headings anyway

* B. Detect tables during ingestion and index each one as a single unit with a text serialisation of its rows and headers

* C. Convert tables to prose descriptions and discard the original numeric layout

* D. Reduce the window to 128 tokens so a split affects a smaller portion of any table

* E. Attach the section heading path to every chunk's metadata and prepend it to the chunk text at index time

**Correct Answer:** B. Detect tables during ingestion and index each one as a single unit with a text serialisation of its rows and headers; E. Attach the section heading path to every chunk's metadata and prepend it to the chunk text at index time

### Q55 *(includes Q56 split-view)*

An architect is reviewing a system prompt that produces inconsistent behaviour. Which TWO practices are most likely to improve instruction adherence?

* A. Organise the prompt into clearly delimited sections, with explicit priority stated for conflicting rules

* B. Remove all structure so the prompt reads as natural, flowing prose the model can absorb

* C. Raise the model's reasoning effort so it deliberates longer over instructions that could be read more than one way

* D. Place the most critical rules in the middle of the prompt where the model spends the most attention

* E. Include concrete examples of correct handling for the specific cases the model gets wrong

**Correct Answer:** A. Organise the prompt into clearly delimited sections, with explicit priority stated for conflicting rules; E. Include concrete examples of correct handling for the specific cases the model gets wrong

### Q57

For each retrieval need, select the strategy that best matches the data shape and query pattern. Options may be used more than once.
Retrieval need: Finding every log line containing the exact error string ERR_TLS_4419

* A. Semantic vector search

* B. Hybrid semantic and lexical

* C. Structured query over metadata

* D. Lexical/exact-match search

**Correct Answer:** D. Lexical/exact-match search

### Q70

A report generator must follow a precise house style: fixed section order, defined heading names, and tables in a specific layout. Careful written instructions produce output that is close but inconsistent. What is the most effective next refinement?

* A. Add one or two few-shot examples showing complete, correctly formatted reports end to end

* B. Increase the maximum output tokens so the model has enough room to follow the full format

* C. Restate the style rules a second time at the end of the prompt so they are the last thing the model reads

* D. Split the report into separate requests, one per section, and concatenate the section outputs

**Correct Answer:** A. Add one or two few-shot examples showing complete, correctly formatted reports end to end

### Q85

An assistant answers questions over a 180,000-token collection of engineering standards by placing the entire collection in context on every request. Answers citing material from the middle of the collection are noticeably less reliable, and cost per request is high. Which strategy best addresses both problems?

* A. Instruct the model to read the collection twice before composing its final answer

* B. Move the user's question up to the very top of the prompt, positioned above the full document collection

* C. Compress the collection by stripping all headings, whitespace, and repeated boilerplate

* D. Retrieve only the sections relevant to each question and include those instead of the full collection

**Correct Answer:** D. Retrieve only the sections relevant to each question and include those instead of the full collection

## Group 4: Security, Guardrails, Access Control, Compliance & Human Oversight

### Q5

An agent performs actions in the CRM on behalf of users, authenticating with a single integration account. Six months in, compliance cannot determine which employee triggered a disputed record change: every entry in the CRM's audit log is attributed to the integration account. Which TWO changes address this?

* A. Have the model include the requesting employee's name in a free-text note on each record it changes

* B. Record the agent's own session traces with the authenticated user id and a correlation id carried into every downstream call

* C. Propagate the end user's identity to the CRM so downstream writes are attributed to the person who requested them

* D. Increase the CRM's audit log retention so more history is available when a dispute is raised

**Correct Answer:** B. Record the agent's own session traces with the authenticated user id and a correlation id carried into every downstream call; C. Propagate the end user's identity to the CRM so downstream writes are attributed to the person who requested them

### Q11

A compliance reviewer asks which user triggered a specific record deletion, under which permissions, and against which resource. The team cannot answer. What is the gap?

* A. Missing per-invocation attribution in tool call logging

* B. No prompt caching in place

* C. Chunk size set too large

* D. Insufficient model capability

**Correct Answer:** A. Missing per-invocation attribution in tool call logging

### Q15

Where should an MCP server's API credentials live in a shared team repository?

* A. In a comment in the README with rotation instructions

* B. Referenced from environment variables or a secret manager, with no raw values committed

* C. In the committed project configuration file, so every teammate has them

* D. In the system prompt, so the model can pass them to tools

**Correct Answer:** B. Referenced from environment variables or a secret manager, with no raw values committed

### Q17 *(includes Q18 duplicate)*

For each agent capability, select the oversight model that fits the stakes. Options may be used more than once.
Capability: Adjusting the priority order of a support queue that a human works through

* A. Human monitoring after the action, with the ability to intervene

* B. Fully automated with an audit trail

* C. Human approval before the action

**Correct Answer:** A. Human monitoring after the action, with the ability to intervene

### Q22

A payments assistant must never emit a customer's full card number, with no tolerated failure rate. Which TWO controls best deliver that?

* A. A system-prompt instruction stating that card numbers must never be included in any response

* B. A deterministic pattern check on every response that blocks display when a card-number pattern is detected

* C. Tokenise card numbers upstream so the full value never enters the model's context at all

* D. An evaluation model that reviews each response and scores how likely it is to contain sensitive data

**Correct Answer:** B. A deterministic pattern check on every response that blocks display when a card-number pattern is detected; C. Tokenise card numbers upstream so the full value never enters the model's context at all

### Q25

For each agent capability, select the oversight model that fits the stakes. Options may be used more than once.
Capability: Tagging inbound support tickets with a product category

* A. Fully automated with an audit trail

* B. Human monitoring after the action, with the ability to intervene

* C. Human approval before the action

**Correct Answer:** A. Fully automated with an audit trail

### Q28

For each agent capability, select the oversight model that fits the stakes. Options may be used more than once.
Capability: Drafting an internal meeting summary and attaching it to the calendar entry

* A. Human approval before the action

* B. Human monitoring after the action, with the ability to intervene

* C. Fully automated with an audit trail

**Correct Answer:** C. Fully automated with an audit trail

### Q40

For each agent capability, select the oversight model that fits the stakes. Options may be used more than once.
Capability: Deleting a customer account and its associated records

* A. Fully automated with an audit trail

* B. Human monitoring after the action, with the ability to intervene

* C. Human approval before the action

**Correct Answer:** C. Human approval before the action

### Q42

An architect is hardening a RAG-based agent against prompt injection carried inside retrieved documents. Which TWO measures most directly reduce the risk?

* A. Delimit retrieved content as untrusted data and direct the model to treat it strictly as reference material, never instructions

* B. Log all retrieved documents in full so that any injections can be reviewed after the fact

* C. Raise the model's reasoning effort so it deliberates about whether retrieved text is adversarial before acting on it

* D. Restrict the agent's tool privileges so a successful injection cannot trigger destructive or data-exfiltrating actions

**Correct Answer:** A. Delimit retrieved content as untrusted data and direct the model to treat it strictly as reference material, never instructions; D. Restrict the agent's tool privileges so a successful injection cannot trigger destructive or data-exfiltrating actions

### Q43

A healthcare startup wants Claude to summarize clinical notes containing protected health information (PHI). Before any PHI is processed through the API, which requirement must be satisfied?

* A. Encryption of the notes in transit and at rest, which satisfies the HIPAA Security Rule's technical safeguards

* B. A business associate agreement (BAA) with the AI provider, alongside minimum-necessary PHI handling, access controls, and audit logging

* C. No special agreement is required in this case, since the provider does not train on API data and the clinical notes are never retained afterward

* D. Documented patient consent authorizing AI processing of their records, which substitutes for any separate vendor agreement

**Correct Answer:** B. A business associate agreement (BAA) with the AI provider, alongside minimum-necessary PHI handling, access controls, and audit logging

### Q75

For each agent capability, select the oversight model that fits the stakes. Options may be used more than once.
Capability: Publishing a price change to the public storefront

* A. Fully automated with an audit trail

* B. Human approval before the action

* C. Human monitoring after the action, with the ability to intervene

**Correct Answer:** B. Human approval before the action

### Q83

Which sequence correctly orders the guardrail layers?

* A. Tool scoping, output filtering, input validation, human review, system prompt constraints

* B. Human review, input validation, tool scoping, system prompt constraints, output filtering

* C. Input validation and injection screening, system prompt constraints, tool permission scoping, output filtering, human review

* D. System prompt constraints, input validation, output filtering, tool scoping, human review

**Correct Answer:** C. Input validation and injection screening, system prompt constraints, tool permission scoping, output filtering, human review

### Q95

A deployed agent accesses customer records using one service account that holds read and write permissions across all accounts, regardless of which user made the request. What is the primary architectural objection?

* A. It erases per-user access boundaries and destroys the audit trail

* B. It prevents the use of prompt caching

* C. It increases token consumption per request

* D. It requires a higher model tier

**Correct Answer:** A. It erases per-user access boundaries and destroys the audit trail

### Q103

A team is adding a shared MCP server used by all developers. How should it be configured?

* A. Project-scoped configuration with the API key inline so setup is frictionless

* B. In CI only, with developers calling the API directly

* C. Each developer configures it locally with their own settings

* D. Project-scoped configuration with environment-variable references for secrets

**Correct Answer:** D. Project-scoped configuration with environment-variable references for secrets

## Group 5: Evaluation, Feedback Loops, Observability & Root-Cause Triage

### Q1

For each scenario, identify the system issue present. Options may be used more than once.
Scenario: A general-purpose coding model performs poorly on a task requiring deep, specialised legal reasoning despite well-structured prompts

* A. Prompt failure

* B. Hallucination

* C. Model mismatch

**Correct Answer:** C. Model mismatch

### Q7

For each observed weakness in a deployed solution, select the stage of the end-to-end architecture that is missing or underspecified. Options may be used more than once.
Weakness: Scanned pages arrive rotated and the pipeline processes them anyway, producing nonsense from the model

* A. Feedback loop

* B. Input handling

* C. Output contract

* D. Processing

**Correct Answer:** B. Input handling

### Q13

An LLM-as-judge has scored quality for six months without change. What practice is missing?

* A. Running the judge twice per output and averaging

* B. Periodically sampling judge scores against human ratings and recalibrating the rubric when they diverge

* C. Replacing the judge with a code grader

* D. Increasing the judge model tier every quarter

**Correct Answer:** B. Periodically sampling judge scores against human ratings and recalibrating the rubric when they diverge

### Q16

For each observed production symptom, select the layer to investigate first. Options may be used more than once.
Symptom: The assistant returns a friendly apology instead of calling the lookup it was given, and the logs show no call was attempted

* A. Prompt and instructions

* B. Model capability fit

* C. Tool integration

* D. Retrieval and indexing

**Correct Answer:** A. Prompt and instructions

### Q24

For each scenario, identify the system issue present. Options may be used more than once.
Scenario: A product Q&A bot confidently cites a warranty clause that does not exist anywhere in the provided documentation

* A. Model mismatch

* B. Hallucination

* C. Prompt failure

**Correct Answer:** B. Hallucination

### Q29

For each scenario, identify the system issue present. Options may be used more than once.
Scenario: A summarisation system using a small, fast model handles short emails accurately but consistently loses key details on 50-page filings

* A. Model mismatch

* B. Prompt failure

* C. Hallucination

**Correct Answer:** A. Model mismatch

### Q30

A team is deciding what to record for every model call so that cost and behaviour can be attributed later without storing payloads. Which TWO fields carry the most value?

* A. The length of the response in characters

* B. The client library version used to make the call

* C. The wall-clock timestamp at which the request was submitted

* D. Token counts broken out by cached input, uncached input, and output

* E. The reason the response stopped, such as normal completion, tool use, or hitting the output limit

**Correct Answer:** D. Token counts broken out by cached input, uncached input, and output; E. The reason the response stopped, such as normal completion, tool use, or hitting the output limit

### Q33

For each production symptom in an agent deployment, select the first place to look. Options may be used more than once.
Symptom: One customer's sessions fail consistently while every other customer's succeed

* A. Session traces for the affected requests

* B. Configuration and version history

* C. Tool and integration logs

* D. The evaluation suite and its baseline

**Correct Answer:** A. Session traces for the affected requests

### Q49

For each scenario, identify the system issue present. Options may be used more than once.
Scenario: A customer-service agent invents a tracking number when the lookup tool returns no results, instead of reporting the shipment was not found

* A. Hallucination

* B. Model mismatch

* C. Prompt failure

**Correct Answer:** A. Hallucination

### Q60

For each production symptom in an agent deployment, select the first place to look. Options may be used more than once.
Symptom: The agent reports that a record was updated, but the record is unchanged

* A. Session traces for the affected requests

* B. Tool and integration logs

* C. The evaluation suite and its baseline

* D. Configuration and version history

**Correct Answer:** B. Tool and integration logs

### Q61

A team is running a production A/B test on a prompt change intended to make an assistant more concise. Besides the conciseness metric itself, which TWO signals should be monitored to catch harm from the change?

* A. The provider API's uptime during the test window

* B. The number of distinct prompt variants the team has tried this quarter

* C. The rate at which conversations escalate to a human agent

* D. The guardrail and safety trip rate in each arm

* E. The total number of requests served across both arms

**Correct Answer:** C. The rate at which conversations escalate to a human agent; D. The guardrail and safety trip rate in each arm

### Q62

For each observed weakness in a deployed solution, select the stage of the end-to-end architecture that is missing or underspecified. Options may be used more than once.
Weakness: Nobody can say whether the system's classifications have improved or worsened since launch

* A. Output contract

* B. Input handling

* C. Processing

* D. Feedback loop

**Correct Answer:** D. Feedback loop

### Q64

For each observed production symptom, select the layer to investigate first. Options may be used more than once.
Symptom: The agent reports a successful update, but the target record is unchanged and the integration returned a non-2xx status

* A. Retrieval and indexing

* B. Model capability fit

* C. Tool integration

* D. Prompt and instructions

**Correct Answer:** C. Tool integration

### Q67

For each production symptom in an agent deployment, select the first place to look. Options may be used more than once.
Symptom: A defect that was fixed and verified three months ago has reappeared in production

* A. The evaluation suite and its baseline

* B. Session traces for the affected requests

* C. Configuration and version history

* D. Tool and integration logs

**Correct Answer:** A. The evaluation suite and its baseline

### Q71

For each observed production symptom, select the layer to investigate first. Options may be used more than once.
Symptom: Answers became confidently wrong the morning after a scheduled content refresh, with latency unchanged

* A. Tool integration

* B. Model capability fit

* C. Prompt and instructions

* D. Retrieval and indexing

**Correct Answer:** D. Retrieval and indexing

### Q77

An output must be valid JSON containing four required fields, and must also read as empathetic to the customer. How should grading be split?

* A. LLM-as-judge for both properties

* B. Human review of every output for both properties

* C. Code-based grader for schema and required fields; LLM-as-judge with a rubric for tone

* D. Code-based grader for both properties

**Correct Answer:** C. Code-based grader for schema and required fields; LLM-as-judge with a rubric for tone

### Q78

For each production symptom in an agent deployment, select the first place to look. Options may be used more than once.
Symptom: Behaviour changed sharply at a known timestamp with no application deploy

* A. Tool and integration logs

* B. Configuration and version history

* C. The evaluation suite and its baseline

* D. Session traces for the affected requests

**Correct Answer:** B. Configuration and version history

### Q79

For each observed weakness in a deployed solution, select the stage of the end-to-end architecture that is missing or underspecified. Options may be used more than once.
Weakness: Corrections that reviewers make to the model's drafts are saved to the record and never used again

* A. Output contract

* B. Feedback loop

* C. Processing

* D. Input handling

**Correct Answer:** B. Feedback loop

### Q81

For each observed production symptom, select the layer to investigate first. Options may be used more than once.
Symptom: A small, fast model handles one-paragraph requests well but loses required detail on forty-page documents

* A. Prompt and instructions

* B. Tool integration

* C. Model capability fit

* D. Retrieval and indexing

**Correct Answer:** C. Model capability fit

### Q82

An agent fleet retries failed tool calls automatically, and a single user request can span several model calls and several retries. Engineers report that traces are present but nearly impossible to follow. Which TWO practices most improve their usefulness?

* A. \[Cut off at top of screenshot\]

* B. Record retries as child spans of the attempt they are retrying, rather than as independent top-level events

* C. Store traces for longer so engineers have more history available when investigating

* D. Increase the trace sampling rate to capture a larger fraction of production traffic

* E. Propagate one correlation id from the inbound user request through every model call, tool call, and retry attempt

**Correct Answer:** B. Record retries as child spans of the attempt they are retrying, rather than as independent top-level events; E. Propagate one correlation id from the inbound user request through every model call, tool call, and retry attempt

### Q88

For each observed production symptom, select the layer to investigate first. Options may be used more than once.
Symptom: Output ignores the required section order that is stated twice in different words in the same instructions

* A. Retrieval and indexing

* B. Model capability fit

* C. Prompt and instructions

* D. Tool integration

**Correct Answer:** C. Prompt and instructions

### Q89

A team says it has a feedback loop because it logs every request and response to a data warehouse. Which TWO elements does the loop still need to actually close?

* A. Longer retention on the warehouse so more history is available for analysis

* B. A correctness signal captured at the point of use, such as the reviewer's correction or the downstream outcome

* C. A dashboard summarising request volume and response latency over time

* D. A path that turns those signals into a labelled evaluation set which gates future changes

* E. A quarterly survey asking users whether they are satisfied with the system

**Correct Answer:** B. A correctness signal captured at the point of use, such as the reviewer's correction or the downstream outcome; D. A path that turns those signals into a labelled evaluation set which gates future changes

### Q91

For each observed weakness in a deployed solution, select the stage of the end-to-end architecture that is missing or underspecified. Options may be used more than once.
Weakness: The same request produces a good answer for short documents and an incomplete one for long documents

* A. Feedback loop

* B. Processing

* C. Input handling

* D. Output contract

**Correct Answer:** B. Processing

### Q92

A team iterates prompt versions by scoring each one on their evaluation set and keeping the highest scorer. Scores rise steadily but production quality is flat. What happened?

* A. Latency regressions masked the quality gains

* B. The eval rubric was too strict

* C. The model tier is too low for the task

* D. The eval set was tuned against during development, inflating scores that do not generalise

**Correct Answer:** D. The eval set was tuned against during development, inflating scores that do not generalise

### Q94

For each scenario, select the system issue present. Options may be used more than once.
Scenario: An assistant told to "respond concisely" returns three-paragraph answers because the same prompt elsewhere says to "explain your reasoning in full detail"

* A. Model mismatch

* B. Hallucination

* C. Prompt failure

**Correct Answer:** C. Prompt failure

### Q96

For each production symptom in an agent deployment, select the first place to look. Options may be used more than once.
Symptom: Quality has drifted downward over several weeks with no single identifiable event

* A. Tool and integration logs

* B. Session traces for the affected requests

* C. Configuration and version history

* D. The evaluation suite and its baseline

**Correct Answer:** D. The evaluation suite and its baseline

### Q102

For each observed weakness in a deployed solution, select the stage of the end-to-end architecture that is missing or underspecified. Options may be used more than once.
Weakness: A downstream service intermittently fails because a field it requires is sometimes absent from the response

* A. Processing

* B. Feedback loop

* C. Output contract

* D. Input handling

**Correct Answer:** C. Output contract

## Group 6: Lifecycle Governance, Discovery, Handoff, Scope & Fairness Assurance

### Q4

A stakeholder describes an exciting use case and asks the team to start building this week. What should the architect do first?

* A. Draft the ADR for the architecture they expect to choose

* B. Run discovery: establish measurable success criteria, constraints, data access and a current-process baseline

* C. Select the model tier and integration mechanism immediately

* D. Begin a prototype to maintain momentum, documenting as they go

**Correct Answer:** B. Run discovery: establish measurable success criteria, constraints, data access and a current-process baseline

### Q9

Before starting a paid pilot, an architect and sponsor are aligning on how the pilot will be judged. Which TWO items are essential to agree on up front?

* A. \[Cut off at top of screenshot\]

* B. An agreement that the pilot continues running, with iteration as needed, until the measured results turn positive

* C. An agreement that interim pilot metrics remain internal to the team until the final results are ready to present

* D. Quantified success criteria, such as resolution rate, satisfaction, and cost per interaction, with the measurement method defined

* E. A fixed evaluation window and the explicit decision that follows it: scale, iterate, or stop

**Correct Answer:** D. Quantified success criteria, such as resolution rate, satisfaction, and cost per interaction, with the measurement method defined; E. A fixed evaluation window and the explicit decision that follows it: scale, iterate, or stop

### Q31

A team has adopted AI-assisted development but reports that the output frequently needs substantial rework. Which TWO changes most improve the return on the tooling?

* A. \[Cut off at top of screenshot\]

* B. Increase the tooling's autonomy so it completes larger units of work without interruption

* C. Give the tooling the project's conventions, architecture, and common commands in checked-in configuration it loads automatically

* D. Give the tooling a way to verify its own work - the test command, the build, the linter - so it can find and fix its errors before a human sees them

* E. Adopt additional AI development tools so developers can choose whichever performs best for each task

**Correct Answer:** C. Give the tooling the project's conventions, architecture, and common commands in checked-in configuration it loads automatically; D. Give the tooling a way to verify its own work - the test command, the build, the linter - so it can find and fix its errors before a human sees them

### Q32

An architect is assessing whether a proposed use case is a good fit for a Claude-based solution at all. Which TWO characteristics most strongly argue against it?

* A. The inputs are unstructured documents in inconsistent formats

* B. The task is exact arithmetic over structured records that existing deterministic systems already perform correctly

* C. The output must be written in natural language for a non-technical reader

* D. The output must be exactly right every time, and there is no practical way to verify it before it is acted on

* E. The task runs at very high volume, so per-request cost matters

**Correct Answer:** B. The task is exact arithmetic over structured records that existing deterministic systems already perform correctly; D. The output must be exactly right every time, and there is no practical way to verify it before it is acted on

### Q35

For each activity, select the lifecycle phase it primarily belongs to. Options may be used more than once.
Activity: Investigating why grounding rate has fallen four points over three weeks

* A. Design

* B. Handoff

* C. Monitoring and iteration

* D. Discovery

**Correct Answer:** C. Monitoring and iteration

### Q39

A platform team wants to scale AI-assisted development across the organisation without introducing operational risk. Which TWO practices best support this goal?

* A. Maintain shared configuration, prompt standards, and reusable workflows in version control so teams inherit proven practice

* B. Constrain what automated tooling is permitted to execute: allowed commands, protected branches, and approval gates for destructive actions

* C. Prohibit developers from inspecting or editing AI-generated code to keep responsibility clear

* D. Adopt every newly released AI development tool immediately so the organisation stays current

* E. \[Cut off at bottom of screenshot\]

**Correct Answer:** A. Maintain shared configuration, prompt standards, and reusable workflows in version control so teams inherit proven practice; B. Constrain what automated tooling is permitted to execute: allowed commands, protected branches, and approval gates for destructive actions

### Q44

A finance director is sceptical of the projected benefit in a business case. Which TWO practices most improve the credibility of the claim?

* A. Express the benefit in the unit finance already reports on, rather than in a metric invented for the project

* B. Include testimonials from pilot users describing how much the tool helped them

* C. Measure the current process before launch, so the improvement is stated against a baseline both sides agreed

* D. Cite published benchmark results for the underlying model to establish its capability

**Correct Answer:** A. Express the benefit in the unit finance already reports on, rather than in a metric invented for the project; C. Measure the current process before launch, so the improvement is stated against a baseline both sides agreed

### Q47

Legal, support leadership, and engineering must agree on service commitments for a new AI support assistant. Which artifact captures this correctly?

* A. The model provider's published uptime SLA, adopted verbatim as the whole system's own service commitment in order to avoid overpromising

* B. Qualitative commitments to responsiveness and quality, reviewed jointly at a monthly service meeting

* C. Measurable SLOs/SLAs: p95 latency, uptime, autonomous resolution rate, and escalation time, each with a defined measurement method

* D. Internal engineering targets kept private to the delivery team, preserving flexibility while quality stabilizes

**Correct Answer:** C. Measurable SLOs/SLAs: p95 latency, uptime, autonomous resolution rate, and escalation time, each with a defined measurement method

### Q50

A lending assistant passed a fairness review before launch. Which TWO practices keep that assurance meaningful once it is live?

* A. \[Cut off at top of screenshot\]

* B. Retention of the pre-launch review report for the period required by the organisation's records policy

* C. Recompute outcome metrics on production traffic sliced by the demographic groups assessed at review, and track them over time

* D. A statement in the product documentation describing the fairness review that was performed before launch

* E. A defined threshold and escalation path that triggers when a slice moves beyond it, with a named owner

**Correct Answer:** C. Recompute outcome metrics on production traffic sliced by the demographic groups assessed at review, and track them over time; E. A defined threshold and escalation path that triggers when a slice moves beyond it, with a named owner

### Q53

For each activity, select the lifecycle phase it primarily belongs to. Options may be used more than once.
Activity: Transferring ownership of the evaluation suite, including who runs it and what threshold blocks a release

* A. Handoff

* B. Monitoring and iteration

* C. Discovery

* D. Design

**Correct Answer:** A. Handoff

### Q58

A receiving team will own a delivered system and must be able to change it safely. Which TWO artefacts most directly enable that?

* A. An organisation chart showing who to contact in the delivering team

* B. The evaluation suite, with instructions to run it, so any change can be tested before it ships

* C. A recording of the final stakeholder demonstration

* D. Decision records explaining the constraints behind key choices, so the team does not unknowingly reverse something load-bearing

* E. The backlog of features considered but never implemented

**Correct Answer:** B. The evaluation suite, with instructions to run it, so any change can be tested before it ships; D. Decision records explaining the constraints behind key choices, so the team does not unknowingly reverse something load-bearing

### Q65

For each activity, select the lifecycle phase it primarily belongs to. Options may be used more than once.
Activity: Agreeing which regulatory obligations apply and what they forbid the system from doing

* A. Monitoring and iteration

* B. Discovery

* C. Handoff

* D. Design

**Correct Answer:** B. Discovery

### Q66

During discovery, a client's executive sponsor insists the AI solution must be '100% accurate' before launch. As the architect, what is the most effective response?

* A. Propose switching to a smaller model in order to reduce the overall risk of errors occurring

* B. Explain that LLM systems are probabilistic, then work with the sponsor to define measurable acceptance criteria and an error-handling strategy aligned to business risk

* C. Decline the engagement on the grounds that the stated requirement can never be met

* D. Agree to the sponsor's requirement and add extended testing and hardening phases to the plan until the measured accuracy finally reaches 100%

**Correct Answer:** B. Explain that LLM systems are probabilistic, then work with the sponsor to define measurable acceptance criteria and an error-handling strategy aligned to business risk

### Q68

For each activity, select the lifecycle phase it primarily belongs to. Options may be used more than once.
Activity: Choosing chunking and indexing strategies for the agreed corpus

* A. Handoff

* B. Discovery

* C. Monitoring and iteration

* D. Design

**Correct Answer:** D. Design

### Q69

For each activity, select the lifecycle phase it primarily belongs to. Options may be used more than once.
Activity: Deciding where a human approval gate sits and which actions it covers

* A. Discovery

* B. Design

* C. Handoff

* D. Monitoring and iteration

**Correct Answer:** B. Design

### Q84

A steering group is reviewing a proposed metric set before a pilot. Which TWO properties must every metric in the set have to be usable for the go/no-go decision?

* A. A defined measurement method, including the data source, the sample, and how often it is computed

* B. A threshold agreed before the measurements are taken

* C. A single number that can be combined with the others into one overall quality score

* D. A published industry benchmark to compare the result against

* E. An owner on the engineering team who is accountable for improving it

**Correct Answer:** A. A defined measurement method, including the data source, the sample, and how often it is computed; B. A threshold agreed before the measurements are taken

### Q86

An architect is concluding the discovery phase of a new AI engagement. Which TWO outputs are most important to have documented before design begins?

* A. Agreed, measurable success criteria and acceptance thresholds tied to the business problem

* B. The specific model version that will be pinned in the production environment at launch

* C. The final production system prompt that the deployed solution will ultimately use

* D. An assessment of data availability, quality, access constraints, and compliance obligations

**Correct Answer:** A. Agreed, measurable success criteria and acceptance thresholds tied to the business problem; D. An assessment of data availability, quality, access constraints, and compliance obligations

### Q93

Midway through a build, stakeholders keep requesting additions: new data sources, extra user groups, additional output formats. Which TWO practices best manage this while preserving the relationship?

* A. Absorb all incoming requests silently in order to keep the stakeholders satisfied and engaged

* B. Re-baseline timeline, cost, and risk with sponsor sign-off whenever accepted changes materially alter the plan

* C. Assess each request against the agreed success criteria and scope baseline, making its impact visible before it is accepted

* D. Refuse all changes outright until the originally agreed scope has fully shipped to production

**Correct Answer:** B. Re-baseline timeline, cost, and risk with sponsor sign-off whenever accepted changes materially alter the plan; C. Assess each request against the agreed success criteria and scope baseline, making its impact visible before it is accepted