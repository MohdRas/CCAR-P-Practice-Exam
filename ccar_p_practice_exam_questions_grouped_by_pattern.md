# Claude Certified Architect - Professional (CCAR-P) Practice Exam Questions (Grouped by Pattern)

---

## Category 1: Architectural Patterns & Workload Fit (Single Call, Fixed Workflow, Autonomous Agent, Multi-Agent)

## Question 1

Which architectural pattern is best suited when a task requires dynamic, multi-step planning, tool selection across multiple domains, and iterative refinement based on intermediate outputs?

* **A.** Single augmented LLM call

* **B.** Fixed workflow

* **C.** Autonomous agent

* **D.** Deterministic rules engine

**Correct Answer:** C. Autonomous agent

## Question 2

During discovery with a client, which question is most critical for determining whether a Claude-powered solution is appropriate for a workflow?

* **A.** What is the client's preferred cloud billing currency?

* **B.** Can outputs be verified or tolerated with bounded risk, and what is the cost of an error?

* **C.** How many slides are required for the executive steering deck?

* **D.** Which frontend JavaScript framework is used by the portal?

**Correct Answer:** B. Can outputs be verified or tolerated with bounded risk, and what is the cost of an error?

## Question 5

When designing a multi-agent system where specialist agents collaborate on complex deliverables, why is giving each agent a scoped workspace or explicit handoff contract recommended over uncontrolled shared mutation?

* **A.** It prevents agents from ever generating text outputs

* **B.** It reduces state collisions, clarifies ownership, and makes intermediate outputs auditable

* **C.** It eliminates the need for evaluation or testing

* **D.** It forces all agents to use the smallest possible context window

**Correct Answer:** B. It reduces state collisions, clarifies ownership, and makes intermediate outputs auditable

## Question 8

When decomposing a complex multi-part task (such as analyzing long documents, checking rules, scoring, and drafting a summary), what is a key benefit of chaining structured subtasks?

* **A.** Each step can have focused instructions, bounded context, and verifiable intermediate outputs

* **B.** It guarantees zero latency for all inputs

* **C.** It removes the need to define schemas or acceptance criteria

* **D.** It prevents logging or tracing of intermediate steps

**Correct Answer:** A. Each step can have focused instructions, bounded context, and verifiable intermediate outputs

## Question 26

Which scenario is the best fit for a fixed workflow rather than an open-ended autonomous agent?

* **A.** A well-defined, repeatable sequence of steps with predictable branching and strict audit/reproducibility needs

* **B.** Open-ended scientific research with unknown tools and unbounded exploration

* **C.** A task with no inputs or outputs

* **D.** A scenario where steps are completely random

**Correct Answer:** A. A well-defined, repeatable sequence of steps with predictable branching and strict audit/reproducibility needs

## Question 31

Which factor strongly argues against using an LLM for a task?

* **A.** Exact deterministic calculation is already solved reliably, or zero-error action is required without a practical verification mechanism

* **B.** Inputs contain unstructured text needing summarization or extraction

* **C.** Natural-language synthesis over varied inputs is needed

* **D.** The system has logs

**Correct Answer:** A. Exact deterministic calculation is already solved reliably, or zero-error action is required without a practical verification mechanism

## Question 32

What is a key characteristic of a well-chosen subtask boundary in a multi-step pipeline?

* **A.** It has a clear input/output contract and can be evaluated or validated independently

* **B.** It depends on hidden side effects across unrelated steps

* **C.** It cannot be tested in isolation

* **D.** It mixes unrelated goals into one giant prompt

**Correct Answer:** A. It has a clear input/output contract and can be evaluated or validated independently

## Question 44

What is a key benefit of passing structured outputs (such as JSON matching a schema) between pipeline steps?

* **A.** Downstream steps can reliably parse fields, validate constraints, and route logic without brittle text scraping

* **B.** It makes outputs impossible for software to parse

* **C.** It removes all type checking

* **D.** It forces every step to return free-form prose

**Correct Answer:** A. Downstream steps can reliably parse fields, validate constraints, and route logic without brittle text scraping

## Question 45

**When a model skips requirements or gives shallow analysis in a massive all-in-one prompt**, what architectural adjustment often helps most?

* **A.** Decomposing the work into focused subtasks/stages with structured handoffs rather than cramming everything into one overloaded prompt

* **B.** Making the single prompt even longer and more ambiguous

* **C.** Removing evaluation checks

* **D.** Ignoring skipped requirements

**Correct Answer:** A. Decomposing the work into focused subtasks/stages with structured handoffs rather than cramming everything into one overloaded prompt

## Question 48

In a multi-agent system with specialized roles (e.g., distinct domain reviewers coordinated toward a unified recommendation), what is a main benefit?

* **A.** Each specialist can maintain focused context, domain tools, and tailored instructions before synthesis

* **B.** It always uses zero tokens

* **C.** It removes any need for coordination or aggregation

* **D.** It guarantees no two agents ever disagree

**Correct Answer:** A. Each specialist can maintain focused context, domain tools, and tailored instructions before synthesis

## Question 53

A single prompt asks Claude to read a 70-page tender, check compliance against 35 internal policies, score the opportunity, and draft a recommendation. Some policies get skipped and scoring rationale is shallow, even after two rounds of prompt refinement. What is the most effective next step?

* **A.** Decompose into sequenced subtasks (extract, assess per policy group, score, synthesize), passing structured output between steps

* **B.** Move to the largest available model and raise the maximum output token limit substantially

* **C.** Add more few-shot examples of well-written recommendations to the existing single prompt

* **D.** Raise the model's reasoning effort to its maximum so it works harder through the full instruction set in one pass

**Correct Answer:** A. Decompose into sequenced subtasks (extract, assess per policy group, score, synthesize), passing structured output between steps

## Question 58

An architect is assessing whether a proposed use case is a good fit for a Claude-based solution at all. Which TWO characteristics most strongly argue against it?

* **A.** The task is exact arithmetic over structured records that existing deterministic systems already perform correctly

* **B.** The output must be exactly right every time, and there is no practical way to verify it before it is acted on

* **C.** The task runs at very high volume, so per-request cost matters

* **D.** The output must be written in natural language for a non-technical reader

* **E.** The inputs are unstructured documents in inconsistent formats

**Correct Answer:** A. The task is exact arithmetic over structured records that existing deterministic systems already perform correctly; B. The output must be exactly right every time, and there is no practical way to verify it before it is acted on

## Question 59

For each scenario, select the most appropriate architectural pattern. Options may be used more than once. Scenario: A quarterly board pack generated through the same six steps every cycle: gather, validate, analyse, chart, format, distribute

* **A.** Single augmented LLM call

* **B.** Autonomous agent

* **C.** Multi-agent system

* **D.** Fixed workflow

**Correct Answer:** D. Fixed workflow

## Question 68

For each scenario, select the most appropriate architectural pattern. Options may be used more than once. Scenario: Summarising each recorded meeting into a CRM note, with the account record retrieved for context

* **A.** Fixed workflow

* **B.** Multi-agent system

* **C.** Single augmented LLM call

* **D.** Autonomous agent

**Correct Answer:** C. Single augmented LLM call

## Question 70

An architect is drawing subtask boundaries for a complex workflow. Which TWO properties indicate a boundary is well placed?

* **A.** The subtask produces an output that can be checked on its own, without waiting for the final result

* **B.** Each subtask consumes roughly the same number of tokens as the others

* **C.** The subtasks can all be executed in parallel with no ordering between them

* **D.** The subtask needs only a bounded, well-defined slice of the overall context to do its job

* **E.** Every subtask can run on the same model tier as the rest of the pipeline

**Correct Answer:** A. The subtask produces an output that can be checked on its own, without waiting for the final result; D. The subtask needs only a bounded, well-defined slice of the overall context to do its job

## Question 79

For each scenario, select the most appropriate architectural pattern. Options may be used more than once. Scenario: A merger screen requiring legal, financial, and technical assessments, each needing its own tools and specialist context, coordinated into one recommendation

* **A.** Single augmented LLM call

* **B.** Multi-agent system

* **C.** Autonomous agent

* **D.** Fixed workflow

**Correct Answer:** B. Multi-agent system

## Question 82

In a multi-agent build, three specialist agents share one workspace. Runs intermittently fail because two agents write to the same file and the later write silently discards the earlier agent's work. What is the strongest design change?

* **A.** Serialise the agents so no two ever run at the same time

* **B.** Instruct each agent in its system prompt to check whether a file exists before writing to it

* **C.** Have the supervisor retry the whole run whenever the output looks incomplete

* **D.** Give each agent its own scoped workspace and define explicit handoff artefacts, so shared state is exchanged deliberately rather than by collision

**Correct Answer:** D. Give each agent its own scoped workspace and define explicit handoff artefacts, so shared state is exchanged deliberately rather than by collision

## Question 83

A regulated insurer processes claims through five known steps: intake validation, policy lookup, coverage assessment, fraud screening, and adjudication summary. Auditors must be able to reproduce how any decision was reached. Which architecture pattern should the architect recommend?

* **A.** An agentic loop that selects its own tools per claim

* **B.** A single augmented LLM call with all five tools attached

* **C.** A fixed workflow chaining the five steps as discrete model calls

* **D.** A multi-agent system with one agent per business unit

**Correct Answer:** C. A fixed workflow chaining the five steps as discrete model calls

---

## Category 2: Context Engineering, Progressive Discovery & Prompt Optimization

## Question 4

An application sends 500,000 requests per day with a large, static system prompt, few-shot examples, and reference documentation at the start of each prompt, followed by a short user query. Which feature most directly reduces input token cost and latency on repeated prefixes?

* **A.** Prompt caching

* **B.** Increasing temperature to 1.0

* **C.** Disabling streaming

* **D.** Removing system instructions

**Correct Answer:** A. Prompt caching

## Question 14

What is a primary advantage of progressive discovery (loading tool definitions or reference context on demand) when an agent has a large catalog of tools or documents?

* **A.** It reduces upfront context bloat, lowers token costs, and helps the model focus on relevant capabilities

* **B.** It makes tool names invisible to the system forever

* **C.** It disables error handling in APIs

* **D.** It removes the need for clear tool descriptions

**Correct Answer:** A. It reduces upfront context bloat, lowers token costs, and helps the model focus on relevant capabilities

## Question 16

When conflicting instructions appear in a prompt (for example, "be brief and concise" alongside "provide an exhaustive step-by-step treatise on every detail"), what is the most likely result?

* **A.** Inconsistent or bloated outputs due to instruction conflict (a prompt design issue)

* **B.** Automatic hardware upgrade on the client machine

* **C.** Exact compilation into machine code

* **D.** Permanent deletion of the database

**Correct Answer:** A. Inconsistent or bloated outputs due to instruction conflict (a prompt design issue)

## Question 19

In a multi-turn conversation with growing history and reference records, what helps control context size while preserving relevant information?

* **A.** Summarizing/compacting older non-active state and retrieving only turn-relevant context rather than resending everything blindly

* **B.** Pasting the entire company wiki into every single turn regardless of relevance

* **C.** Truncating the user's current question

* **D.** Ignoring all prior context even when needed

**Correct Answer:** A. Summarizing/compacting older non-active state and retrieving only turn-relevant context rather than resending everything blindly

## Question 30

Why is stuffing an entire large tool catalog or reference library into every prompt problematic?

* **A.** It increases token cost on every call and can distract the model or degrade selection/response quality

* **B.** It makes prompts shorter

* **C.** It eliminates input token billing

* **D.** It guarantees 100% accuracy on every query

**Correct Answer:** A. It increases token cost on every call and can distract the model or degrade selection/response quality

## Question 41

When a prompt has a large static prefix and a small changing suffix, how should prompt structure support caching?

* **A.** Keep stable instructions, examples, and reference context at the beginning (prefix) and place variable per-request inputs at the end

* **B.** Randomize the order of static instructions on every single request

* **C.** Put timestamps at the very top of the static prefix on every call

* **D.** Change system instructions randomly every second

**Correct Answer:** A. Keep stable instructions, examples, and reference context at the beginning (prefix) and place variable per-request inputs at the end

## Question 51

For each scenario, identify the system issue present. Options may be used more than once. Scenario: An assistant told to "respond concisely" returns three-paragraph answers because the same prompt elsewhere says to "explain your reasoning in full detail"

* **A.** Hallucination

* **B.** Model mismatch

* **C.** Prompt failure

**Correct Answer:** C. Prompt failure

## Question 54

An insurer runs about 900,000 classification calls weekly. Each request carries roughly 6,000 tokens of stable guidelines, taxonomy, and worked examples, then a short variable claim description. Results feed a nightly job, not a live user, and accuracy must not regress. Which TWO changes cut cost the most while preserving accuracy?

* **A.** Reorder the prompt so the variable claim description comes first and the stable guidelines follow at the end

* **B.** Mark the stable guideline-and-example block with a cache breakpoint so repeats read it at the reduced cached-token rate

* **C.** Submit the classifications through the Message Batches API, which offers roughly half-price tokens for asynchronous workloads

* **D.** Split the taxonomy across several smaller sequential calls so each individual request carries a much lighter context load

**Correct Answer:** B. Mark the stable guideline-and-example block with a cache breakpoint so repeats read it at the reduced cached-token rate; C. Submit the classifications through the Message Batches API, which offers roughly half-price tokens for asynchronous workloads

## Question 64

A support agent resends the full case file - customer profile, order history, and every prior message - on every turn of a conversation. Which TWO changes cut input tokens without losing information the agent needs?

* **A.** Compact earlier turns into a running state summary once they are no longer referred to directly, keeping recent turns verbatim

* **B.** Send only the sections of the case file relevant to the current turn, retrieved per turn rather than included wholesale

* **C.** Reduce the maximum output tokens so each turn's response is shorter

* **D.** Switch to a tier with a larger context window so the full file continues to fit as the conversation grows

* **E.** Lower the model's reasoning effort so fewer tokens are spent deliberating

**Correct Answer:** A. Compact earlier turns into a running state summary once they are no longer referred to directly, keeping recent turns verbatim; B. Send only the sections of the case file relevant to the current turn, retrieved per turn rather than included wholesale

## Question 76

An agent platform has 300 tools across many domains, with new ones added weekly. Which context strategy should the architect choose and why?

* **A.** Progressive discovery, but only for tools added after launch

* **B.** Progressive discovery, because on-demand loading lowers token cost and improves tool-selection accuracy

* **C.** Monolithic context, because the model performs best with full visibility

* **D.** Monolithic context, because progressive discovery only suits small toolsets

**Correct Answer:** B. Progressive discovery, because on-demand loading lowers token cost and improves tool-selection accuracy

## Question 94

A high-volume application has a large, mostly static prompt and rising per-request costs. Which TWO techniques most directly reduce per-request cost while preserving capability?

* **A.** Add more few-shot examples so the model succeeds reliably on its first attempt

* **B.** Increase maximum output tokens to reduce the number of follow-up requests users need

* **C.** Structure the prompt so the static prefix is cacheable, and enable prompt caching on it

* **D.** Load specialised instructions on demand (modular prompts or Skills) instead of including everything in every request

**Correct Answer:** C. Structure the prompt so the static prefix is cacheable, and enable prompt caching on it; D. Load specialised instructions on demand (modular prompts or Skills) instead of including everything in every request

## Question 97

A team defends loading its entire 40-tool catalogue and full reference material into every request, arguing that the model "can just ignore what it does not need". Which TWO consequences most directly contradict that argument?

* **A.** Every request pays for the whole catalogue, so cost scales with the catalogue rather than with what the request uses

* **B.** Irrelevant tools and text compete for attention with relevant ones, measurably degrading selection and answer quality

* **C.** Large requests cannot be streamed, so users wait for the complete response before seeing anything

* **D.** Providers reject requests whose tool list exceeds a small fixed maximum, so the design will stop working as the catalogue grows

**Correct Answer:** A. Every request pays for the whole catalogue, so cost scales with the catalogue rather than with what the request uses; B. Irrelevant tools and text compete for attention with relevant ones, measurably degrading selection and answer quality

## Question 99

An architect is weighing progressive discovery (loading tools and context on demand) against a monolithic strategy (everything in context up front). Which TWO situations most strongly favour progressive discovery?

* **A.** \[Cut off at top of screenshot\]

* **B.** The reference material never changes and fits comfortably within the model's context window

* **C.** Requests must complete within a single model invocation with no intermediate steps allowed

* **D.** The solution has a large catalogue of tools and reference material, of which only a small subset is relevant to any single request

* **E.** The context budget is constrained, and stuffing everything up front measurably degrades response quality

**Correct Answer:** D. The solution has a large catalogue of tools and reference material, of which only a small subset is relevant to any single request; E. The context budget is constrained, and stuffing everything up front measurably degrades response quality

---

## Category 3: Retrieval, Chunking & Indexing Patterns

## Question 3

Which retrieval strategy is most effective when queries mix exact identifiers (such as error codes, SKUs, or policy IDs) with conceptual or natural-language intent?

* **A.** Pure lexical search only

* **B.** Hybrid search combining semantic vector retrieval and lexical/keyword search

* **C.** Unindexed full-scan text files loaded into every prompt

* **D.** Random sampling of documents

**Correct Answer:** B. Hybrid search combining semantic vector retrieval and lexical/keyword search

## Question 27

When chunking and indexing documents for retrieval, what is a key design consideration?

* **A.** Aligning chunk boundaries and metadata with document structure and query patterns so relevant passages stay coherent and filterable

* **B.** Splitting sentences randomly mid-word with zero metadata

* **C.** Indexing only blank pages

* **D.** Ignoring how users phrase queries

**Correct Answer:** A. Aligning chunk boundaries and metadata with document structure and query patterns so relevant passages stay coherent and filterable

## Question 38

When filtering records by structured attributes such as date ranges, numeric thresholds, or status fields, what retrieval approach is most appropriate?

* **A.** Structured metadata querying / filtering (e.g., database or metadata filter query)

* **B.** Guessing numbers from vector similarity alone without structured filters

* **C.** Manual copy-paste from screenshots

* **D.** Ignoring timestamps and numeric fields

**Correct Answer:** A. Structured metadata querying / filtering (e.g., database or metadata filter query)

## Question 46

Which retrieval approach is best suited for finding passages that match the conceptual meaning of a query even when exact keywords differ?

* **A.** Semantic vector search (embeddings)

* **B.** Case-sensitive exact string equality only

* **C.** Sorting files alphabetically by filename only

* **D.** Deleting embeddings

**Correct Answer:** A. Semantic vector search (embeddings)

## Question 56

For each retrieval need, select the strategy that best matches the data shape and query pattern. Options may be used more than once. Retrieval need: Finding clauses that mean the same thing as a supplied paragraph, regardless of the wording used

* **A.** Structured query over metadata

* **B.** Lexical/exact-match search

* **C.** Hybrid semantic and lexical

* **D.** Semantic vector search

**Correct Answer:** D. Semantic vector search

## Question 62

For each retrieval need, select the strategy that best matches the data shape and query pattern. Options may be used more than once. Retrieval need: A product search where users type either a natural description or an exact model code such as MX-77/2

* **A.** Hybrid semantic and lexical

* **B.** Semantic vector search

* **C.** Structured query over metadata

* **D.** Lexical/exact-match search

**Correct Answer:** A. Hybrid semantic and lexical

## Question 69

For each retrieval need, select the strategy that best matches the data shape and query pattern. Options may be used more than once. Retrieval need: Listing all invoices above 10,000 euros raised in the last quarter

* **A.** Structured query over metadata

* **B.** Lexical/exact-match search

* **C.** Hybrid semantic and lexical

* **D.** Semantic vector search

**Correct Answer:** A. Structured query over metadata

## Question 85

For each retrieval need, select the strategy that best matches the data shape and query pattern. Options may be used more than once. Retrieval need: Answering "what does our policy say about overtime for night shifts" over long prose handbooks

* **A.** Hybrid semantic and lexical

* **B.** Lexical/exact-match search

* **C.** Semantic vector search

* **D.** Structured query over metadata

**Correct Answer:** C. Semantic vector search

---

## Category 4: Tool Use, Integrations & Protocols (MCP, Direct API, Agent-to-Agent)

## Question 10

Which protocol or standard is designed to expose tools, data sources, and capabilities to AI applications in a standardized, reusable way?

* **A.** Model Context Protocol (MCP)

* **B.** FTP only

* **C.** Telnet

* **D.** SMTP

**Correct Answer:** A. Model Context Protocol (MCP)

## Question 33

When coordinating across separate organizational systems or autonomous agents with distinct boundaries, what pattern fits well?

* **A.** Explicit agent-to-agent delegation/messaging interfaces with clear contracts and fault isolation

* **B.** Hardcoding credentials inside prompts

* **C.** Sharing raw internal databases with zero access control

* **D.** Failing the entire enterprise if one non-critical peer is slow

**Correct Answer:** A. Explicit agent-to-agent delegation/messaging interfaces with clear contracts and fault isolation

## Question 39

When a single microservice needs a straightforward, tightly controlled model call within its own pipeline, what is typically most appropriate?

* **A.** Direct API integration with clear schemas and error handling

* **B.** Building an unnecessary multi-agent mesh for a single classification call

* **C.** Manual human re-typing of every request

* **D.** Storing prompts in public unauthenticated buckets

**Correct Answer:** A. Direct API integration with clear schemas and error handling

## Question 74

For each integration need, select the most suitable connection mechanism. Options may be used more than once. Integration need: An existing microservice needs to call the model once to classify a document inside its own tightly controlled pipeline

* **A.** Agent-to-agent protocol

* **B.** MCP server

* **C.** Direct API integration

**Correct Answer:** C. Direct API integration

## Question 80

For each integration need, select the most suitable connection mechanism. Options may be used more than once. Integration need: Two autonomous agents owned by different companies must coordinate logistics without exposing internal systems to each other

* **A.** Agent-to-agent protocol

* **B.** MCP server

* **C.** Direct API integration

**Correct Answer:** A. Agent-to-agent protocol

## Question 89

For each integration need, select the most suitable connection mechanism. Options may be used more than once. Integration need: Multiple AI applications across the company need standardised, reusable access to the internal ticketing system

* **A.** Direct API integration

* **B.** MCP server

* **C.** Agent-to-agent protocol

**Correct Answer:** B. MCP server

## Question 91

A logistics platform and a separate finance system each run their own agents with distinct tools, data and escalation paths. Logistics must ask finance to validate a settlement, and each side must continue operating if the other is unavailable. Which mechanism is correct?

* **A.** One MCP server holding every finance and logistics tool

* **B.** A direct API call embedded in the logistics prompt

* **C.** Merge both into a single agent holding all tools

* **D.** Agent-to-agent delegation between the two systems

**Correct Answer:** D. Agent-to-agent delegation between the two systems

---

## Category 5: Model Selection, Cost, Latency & Batch/Caching Optimization

## Question 13

For high-volume, latency-insensitive batch processing workloads (such as nightly classification or offline evaluation), which approach helps optimize cost?

* **A.** Asynchronous batch processing (such as Message Batches) combined with prompt caching where applicable

* **B.** Polling in a tight synchronous loop with full uncached context every millisecond

* **C.** Duplicating every request ten times

* **D.** Using oversized prompts with irrelevant reference manuals

**Correct Answer:** A. Asynchronous batch processing (such as Message Batches) combined with prompt caching where applicable

## Question 17

When selecting a model tier for a task, how should an architect balance capability, latency, and cost?

* **A.** Match model tier to task complexity and volume—using lighter/faster tiers for high-volume straightforward tasks and more capable tiers for complex reasoning or planning, validated with evals

* **B.** Always use the most expensive option for every trivial lookup without measuring

* **C.** Never benchmark accuracy on representative tasks

* **D.** Pick a model based solely on icon color

**Correct Answer:** A. Match model tier to task complexity and volume—using lighter/faster tiers for high-volume straightforward tasks and more capable tiers for complex reasoning or planning, validated with evals

## Question 23

When a multi-step retrieval and reasoning pipeline naturally takes a few seconds, how should an architect set stakeholder expectations?

* **A.** Communicate realistic latency envelopes based on measurement, negotiate practical SLAs, and use UX patterns like streaming or progress updates where helpful

* **B.** Promise sub-second full completion despite contrary engineering measurements

* **C.** Remove all retrieval and grounding steps just to hit an unrealistic timer

* **D.** Hide latency metrics from the team

**Correct Answer:** A. Communicate realistic latency envelopes based on measurement, negotiate practical SLAs, and use UX patterns like streaming or progress updates where helpful

## Question 42

Why is breaking out token counts into cached input, uncached input, and output tokens useful?

* **A.** Different token categories have different cost dynamics and reveal whether caching and concise outputs are working as intended

* **B.** It lets you ignore output tokens completely

* **C.** It changes model weights at runtime

* **D.** It prevents network timeouts

**Correct Answer:** A. Different token categories have different cost dynamics and reveal whether caching and concise outputs are working as intended

## Question 65

For each workload, select the model tier that is the most defensible starting point. Options may be used more than once. Workload: Routing four million short messages a day into eight queues, where the tiers score within a point of each other

* **A.** Fastest, lowest-cost tier

* **B.** Mid, balanced tier

* **C.** Most capable tier

**Correct Answer:** A. Fastest, lowest-cost tier

## Question 75

For each workload, select the model tier that is the most defensible starting point. Options may be used more than once. Workload: Extracting six known fields from a fixed-layout form at high volume

* **A.** Fastest, lowest-cost tier

* **B.** Mid, balanced tier

* **C.** Most capable tier

**Correct Answer:** A. Fastest, lowest-cost tier

## Question 78

A stakeholder demands sub-second complete responses from an assistant that performs multi-step retrieval and reasoning. Engineering analysis shows the pipeline cannot complete in under three seconds. Which approach best manages this expectation?

* **A.** Present the latency breakdown, negotiate an SLA reflecting the pipeline's realistic envelope, and propose experience improvements such as streaming and progress indicators

* **B.** Remove the multi-step retrieval and reasoning stages from the pipeline entirely so that the stakeholder's sub-second target can actually be met

* **C.** Accept the sub-second requirement now and hope that later optimisation work closes the gap

* **D.** Commit to sub-second responses for demonstrations only, using cached outputs where necessary

**Correct Answer:** A. Present the latency breakdown, negotiate an SLA reflecting the pipeline's realistic envelope, and propose experience improvements such as streaming and progress indicators

## Question 86

For each workload, select the model tier that is the most defensible starting point. Options may be used more than once. Workload: A multi-step research agent that plans its own approach across dozens of tool calls per task

* **A.** Mid, balanced tier

* **B.** Most capable tier

* **C.** Fastest, lowest-cost tier

**Correct Answer:** B. Most capable tier

## Question 96

For each workload, select the model tier that is the most defensible starting point. Options may be used more than once. Workload: Summarising a meeting transcript into a CRM note, with the account record supplied as context

* **A.** Mid, balanced tier

* **B.** Fastest, lowest-cost tier

* **C.** Most capable tier

**Correct Answer:** A. Mid, balanced tier

---

## Category 6: Evaluation, Grounding & Experimentation

## Question 7

Which evaluation approach is most appropriate for measuring whether responses stay grounded in provided source documents rather than fabricating facts?

* **A.** Groundedness / factuality evaluation against retrieved context and reference labels

* **B.** Measuring how fast the CSS loads

* **C.** Counting total exclamation marks in responses

* **D.** Tracking developer commit frequency

**Correct Answer:** A. Groundedness / factuality evaluation against retrieved context and reference labels

## Question 11

Why should an evaluation dataset include messy, ambiguous, and adversarial examples alongside clean engineer-written test cases?

* **A.** Clean test cases alone often overestimate real-world production reliability and miss edge failures

* **B.** Messy examples reduce the number of test runs needed to zero

* **C.** Production traffic only contains clean test cases

* **D.** Adversarial examples replace security controls

**Correct Answer:** A. Clean test cases alone often overestimate real-world production reliability and miss edge failures

## Question 20

When running a pilot or production experiment (such as an A/B test), what is essential for trustworthy decisions?

* **A.** Predefined success metrics, guardrail/harm metrics, a clear evaluation window, and explicit decision criteria (e.g., scale, iterate, or stop)

* **B.** Changing success definitions after seeing preferred numbers

* **C.** Ignoring safety or escalation regressions

* **D.** Running without any baseline or control comparison

**Correct Answer:** A. Predefined success metrics, guardrail/harm metrics, a clear evaluation window, and explicit decision criteria (e.g., scale, iterate, or stop)

## Question 43

When evaluating a change aimed at making responses more concise, what side effects should also be monitored?

* **A.** Task completion/resolution, escalation rates, safety/guardrail triggers, and omission of critical details

* **B.** Only character count reduction regardless of correctness

* **C.** Office thermostat readings

* **D.** Number of open browser tabs

**Correct Answer:** A. Task completion/resolution, escalation rates, safety/guardrail triggers, and omission of critical details

## Question 47

Why is defining a fixed evaluation window and explicit next-step rules (scale, iterate, or stop) before a pilot valuable?

* **A.** It prevents indefinite drift and ensures objective decisions based on agreed evidence

* **B.** It guarantees a pilot will never need metrics

* **C.** It avoids talking to stakeholders

* **D.** It replaces production security reviews

**Correct Answer:** A. It prevents indefinite drift and ensures objective decisions based on agreed evidence

## Question 57

A team wants to know whether an assistant is inventing details not present in its retrieved sources. Which metric applies most directly?

* **A.** Factuality against a labelled dataset with source grounding

* **B.** Cost per request

* **C.** Security test pass rate

* **D.** Safety violation rate on adversarial sets

**Correct Answer:** A. Factuality against a labelled dataset with source grounding

## Question 66

Before starting a paid pilot, an architect and sponsor are aligning on how the pilot will be judged. Which TWO items are essential to agree on up front?

* **A.** Quantified success criteria, such as resolution rate, satisfaction, and cost per interaction, with the measurement method defined

* **B.** An agreement that interim pilot metrics remain internal to the team until the final results are ready to present

* **C.** A fixed evaluation window and the explicit decision that follows it: scale, iterate, or stop

* **D.** The production architecture and scaling plan, settled now so a successful pilot can expand without delay

**Correct Answer:** A. Quantified success criteria, such as resolution rate, satisfaction, and cost per interaction, with the measurement method defined; C. A fixed evaluation window and the explicit decision that follows it: scale, iterate, or stop

## Question 92

A team is running a production A/B test on a prompt change intended to make an assistant more concise. Besides the conciseness metric itself, which TWO signals should be monitored to catch harm from the change?

* **A.** The provider API's uptime during the test window

* **B.** The rate at which conversations escalate to a human agent

* **C.** The number of distinct prompt variants the team has tried this quarter

* **D.** The guardrail and safety trip rate in each arm

* **E.** The total number of requests served across both arms

**Correct Answer:** B. The rate at which conversations escalate to a human agent; D. The guardrail and safety trip rate in each arm

## Question 98

An eval set was built from 200 clean, well-formed queries written by the engineering team. Scores are excellent, but production quality is poor. What is the core flaw?

* **A.** The eval set does not mirror the production distribution and omits edge and adversarial cases

* **B.** The evaluation was run on the wrong model tier

* **C.** The eval set is too small to be statistically valid

* **D.** LLM-as-judge should have been used instead of code graders

**Correct Answer:** A. The eval set does not mirror the production distribution and omits edge and adversarial cases

---

## Category 7: Observability, Telemetry & Incident Triage

## Question 6

A team notices that an assistant's accuracy dropped sharply after a non-code change. What should be inspected first?

* **A.** Configuration, prompt, model, or tool/version history and recent changes ======================= HISTORY (CPMT- Configuration, Prompt, Model, Tool) & RECENT CHANGES.

* **B.** Office monitor brightness settings

* **C.** Unrelated marketing campaign schedules

* **D.** Browser extension lists on developer laptops

**Correct Answer:** A. Configuration, prompt, model, or tool/version history and recent changes

## Question 15

In production observability for an LLM/agent system, which combination of telemetry is most valuable for diagnosing issues and tracking cost?

* **A.** Session/request traces, token usage (cached, input, output), stop reasons, latency, and tool/integration outcomes

* **B.** Only screen resolutions of end users

* **C.** Only total lines of comments in old repositories

* **D.** Disabling all logs in production

**Correct Answer:** A. Session/request traces, token usage (cached, input, output), stop reasons, latency, and tool/integration outcomes

## Question 22

Why is relying on dashboards alone without alerts/SLOs risky for detecting production degradations?

* **A.** Issues can go unnoticed for days if nobody happens to look at the specific dashboard panel

* **B.** Dashboards prevent servers from running

* **C.** Alerts make logs unreadable

* **D.** SLOs delete historical metrics

**Correct Answer:** A. Issues can go unnoticed for days if nobody happens to look at the specific dashboard panel

## Question 28

If a single customer consistently experiences failures while other customers succeed, where is a strong place to start investigating?

* **A.** Session traces, inputs, context, and state specific to the affected customer's requests

* **B.** Restarting unrelated billing batch jobs

* **C.** Deleting the evaluation suite

* **D.** Changing unrelated UI colors

**Correct Answer:** A. Session traces, inputs, context, and state specific to the affected customer's requests

## Question 29

When an agent reports a write/update succeeded but the underlying record did not change, what should be checked first?

* **A.** Tool/integration execution logs, responses, error codes, and downstream API/database behavior

* **B.** Printer toner levels

* **C.** Unused staging branches from last year

* **D.** Coffee machine status

**Correct Answer:** A. Tool/integration execution logs, responses, error codes, and downstream API/database behavior

## Question 34

Why should a team track stop reasons (such as end turn, tool use, or max tokens reached) in call telemetry?

* **A.** Hitting output limits or unexpected stop reasons can explain truncated outputs, loops, or incomplete tool calls

* **B.** Stop reasons determine the price of electricity in data centers

* **C.** Stop reasons replace all error handling

* **D.** Stop reasons are only useful during initial brainstorming

**Correct Answer:** A. Hitting output limits or unexpected stop reasons can explain truncated outputs, loops, or incomplete tool calls

## Question 61

For each production symptom in an agent deployment, select the first place to look. Options may be used more than once. Symptom: One customer's sessions fail consistently while every other customer's succeed

* **A.** Tool and integration logs

* **B.** Session traces for the affected requests

* **C.** The evaluation suite and its baseline

* **D.** Configuration and version history

**Correct Answer:** B. Session traces for the affected requests

## Question 63

For each production symptom in an agent deployment, select the first place to look. Options may be used more than once. Symptom: Behaviour changed sharply at a known timestamp with no application deploy

* **A.** The evaluation suite and its baseline

* **B.** Tool and integration logs

* **C.** Session traces for the affected requests

* **D.** Configuration and version history

**Correct Answer:** D. Configuration and version history

## Question 71

A team is deciding what to record for every model call so that cost and behaviour can be attributed later without storing payloads. Which TWO fields carry the most value?

* **A.** The client library version used to make the call

* **B.** Token counts broken out by cached input, uncached input, and output

* **C.** The reason the response stopped, such as normal completion, tool use, or hitting the output limit

* **D.** The length of the response in characters

* **E.** The wall-clock timestamp at which the request was submitted

**Correct Answer:** B. Token counts broken out by cached input, uncached input, and output; C. The reason the response stopped, such as normal completion, tool use, or hitting the output limit

## Question 72

For each production symptom in an agent deployment, select the first place to look. Options may be used more than once. Symptom: The agent reports that a record was updated, but the record is unchanged

* **A.** Session traces for the affected requests

* **B.** Configuration and version history

* **C.** Tool and integration logs

* **D.** The evaluation suite and its baseline

**Correct Answer:** C. Tool and integration logs

## Question 77

An assistant has eleven Grafana dashboards, and a post-incident review finds the degradation was visible on one of them for two days before anyone noticed. What is the most effective change?

* **A.** Add the dashboard link to the team's daily stand-up agenda so it is reviewed every morning

* **B.** Increase the resolution of the dashboard graphs so smaller movements are visible earlier

* **C.** Define service level objectives for the signals that matter and alert on them, keeping dashboards for diagnosis rather than detection

* **D.** Consolidate the eleven dashboards into a single overview so all signals are visible in one place

**Correct Answer:** C. Define service level objectives for the signals that matter and alert on them, keeping dashboards for diagnosis rather than detection

---

## Category 8: Governance, Identity, Auditability & Human-in-the-Loop Controls

## Question 12

When an AI assistant invokes external tools or APIs that modify state or carry financial/compliance impact, what is an essential architectural safeguard?

* **A.** Clear tool schemas, least-privilege permissions, audit logging, and human-in-the-loop approval for high-risk actions

* **B.** Granting unrestricted admin credentials with no logs

* **C.** Hiding all tool errors from logs and callers

* **D.** Skipping input validation on external parameters

**Correct Answer:** A. Clear tool schemas, least-privilege permissions, audit logging, and human-in-the-loop approval for high-risk actions

## Question 21

When an agent acts on behalf of an authenticated user against downstream enterprise systems, what is important for auditability and access control?

* **A.** Propagating user identity/context and correlation IDs along with least-privilege authorization so actions can be traced accurately

* **B.** Sharing one overly privileged credential with no correlation IDs

* **C.** Logging fake user IDs

* **D.** Bypassing downstream permissions

**Correct Answer:** A. Propagating user identity/context and correlation IDs along with least-privilege authorization so actions can be traced accurately

## Question 40

What is a primary reason to require human approval before executing certain agent actions?

* **A.** The action is irreversible or high-impact, or regulatory/policy rules require human sign-off

* **B.** The action is a read-only formatting helper with no side effects

* **C.** Human approval always speeds up every automated task

* **D.** It eliminates the need for permissions

**Correct Answer:** A. The action is irreversible or high-impact, or regulatory/policy rules require human sign-off

## Question 87

An architect is writing the rule that decides which agent actions require a human decision before they execute. Which TWO conditions should make the gate mandatory?

* **A.** The capability was added to the agent within the last quarter

* **B.** The action produces output longer than a defined number of tokens

* **C.** A regulation or contract requires that a person make or approve this class of decision

* **D.** The action cannot be undone, or undoing it costs materially more than making it

* **E.** The team currently has spare capacity in the review queue

**Correct Answer:** C. A regulation or contract requires that a person make or approve this class of decision; D. The action cannot be undone, or undoing it costs materially more than making it

## Question 90

An agent performs actions in the CRM on behalf of users, authenticating with a single integration account. Six months in, compliance cannot determine which employee triggered a disputed record change: every entry in the CRM's audit log is attributed to the integration account. Which TWO changes address this?

* **A.** \[Cut off at top of screenshot\]

* **B.** Propagate the end user's identity to the CRM so downstream writes are attributed to the person who requested them

* **C.** Record the agent's own session traces with the authenticated user id and a correlation id carried into every downstream call

* **D.** Increase the CRM's audit log retention so more history is available when a dispute is raised

* **E.** Have the model include the requesting employee's name in a free-text note on each record it changes

**Correct Answer:** B. Propagate the end user's identity to the CRM so downstream writes are attributed to the person who requested them; C. Record the agent's own session traces with the authenticated user id and a correlation id carried into every downstream call

## Question 95

For each risk scenario, select the most appropriate primary control. Options may be used more than once. Scenario: An agent recommends credit-limit increases, each carrying significant financial and regulatory consequences

* **A.** Human-in-the-loop validation

* **B.** Preventative guardrail

* **C.** Monitoring and audit

**Correct Answer:** A. Human-in-the-loop validation

---

## Category 9: Lifecycle Phases, Discovery, Prioritization, Handoff & AI-Assisted Dev

## Question 9

Which lifecycle phase focuses on transferring runbooks, evaluation suites, architectural decision records, and operational ownership to the maintaining team?

* **A.** Discovery

* **B.** Handoff

* **C.** Ad-hoc experimentation

* **D.** Decommissioning

**Correct Answer:** B. Handoff

## Question 18

Why is it important to record Architectural Decision Records (ADRs) explaining why certain trade-offs were made?

* **A.** They help future engineers understand constraints and avoid accidentally breaking load-bearing design choices

* **B.** They replace all automated tests

* **C.** They automatically rotate API keys

* **D.** They compress image files

**Correct Answer:** A. They help future engineers understand constraints and avoid accidentally breaking load-bearing design choices

## Question 24

In AI-assisted software engineering workflows, what most improves output quality and reduces rework?

* **A.** Providing clear project conventions/instructions and enabling automated verification loops (tests, linters, builds, type checks)

* **B.** Disabling all tests and linters

* **C.** Never reviewing generated changes

* **D.** Hiding repository structure from the tooling

**Correct Answer:** A. Providing clear project conventions/instructions and enabling automated verification loops (tests, linters, builds, type checks)

## Question 25

When comparing two use cases with similar expected value, how does feasibility and risk sequencing help?

* **A.** Starting with lower-risk, high-feasibility wins with clear data access can build momentum and prove value before tackling higher-friction dependencies

* **B.** Always picking the highest-risk blocked dependency first regardless of value

* **C.** Ignoring data licensing and access constraints until launch day

* **D.** Treating all risks as identical

**Correct Answer:** A. Starting with lower-risk, high-feasibility wins with clear data access can build momentum and prove value before tackling higher-friction dependencies

## Question 35

Which activity belongs primarily to the discovery phase of an AI architecture engagement?

* **A.** Clarifying business goals, success metrics, data availability/permissions, risk tolerance, and error costs

* **B.** Handing over production on-call runbooks at project close

* **C.** Shipping final post-launch dashboards after handoff

* **D.** Archiving a retired system

**Correct Answer:** A. Clarifying business goals, success metrics, data availability/permissions, risk tolerance, and error costs

## Question 36

Which activity belongs primarily to the design phase?

* **A.** Defining system architecture, chunking/retrieval strategies, tool interfaces, prompt/workflow structure, and evaluation design

* **B.** Conducting initial stakeholder discovery interviews only

* **C.** Transferring operational ownership at sign-off

* **D.** Deleting production backups

**Correct Answer:** A. Defining system architecture, chunking/retrieval strategies, tool interfaces, prompt/workflow structure, and evaluation design

## Question 37

Which activity belongs primarily to the monitoring and iteration phase?

* **A.** Analyzing production telemetry, error patterns, and evaluation trends to prioritize targeted improvements

* **B.** Skipping production metrics after launch

* **C.** Never updating prompts or retrieval based on real failures

* **D.** Treating pilot metrics as permanent without iteration

**Correct Answer:** A. Analyzing production telemetry, error patterns, and evaluation trends to prioritize targeted improvements

## Question 49

When handing off a system to a receiving operations/engineering team, which artifacts help them operate and evolve it safely?

* **A.** Runbooks, evaluation suites with run instructions, architecture decision records, and configuration/deployment docs

* **B.** Undocumented scripts on a departed laptop

* **C.** No tests and no explanation of constraints

* **D.** Unlabeled environment variables

**Correct Answer:** A. Runbooks, evaluation suites with run instructions, architecture decision records, and configuration/deployment docs

## Question 50

Why should architecture discovery prioritize error impact, verification feasibility, and data access/governance early?

* **A.** These factors fundamentally shape workflow patterns, human-in-the-loop gates, permissions, and whether the solution is viable

* **B.** Error cost and data permissions never affect system architecture

* **C.** Governance is only discussed after public launch

* **D.** Latency and accuracy trade-offs are irrelevant

**Correct Answer:** A. These factors fundamentally shape workflow patterns, human-in-the-loop gates, permissions, and whether the solution is viable

## Question 52

For each activity, select the lifecycle phase in which it primarily belongs. Options may be used more than once. Activity: Walking the client's engineers through the runbooks and formally transferring operational ownership

* **A.** Design

* **B.** Handoff

* **C.** Monitoring and iteration

* **D.** Discovery

**Correct Answer:** B. Handoff

## Question 55

For each activity, select the lifecycle phase in which it primarily belongs. Options may be used more than once. Activity: Reviewing production evaluation trends and prioritising the next round of prompt improvements

* **A.** Handoff

* **B.** Discovery

* **C.** Monitoring and iteration

* **D.** Design

**Correct Answer:** C. Monitoring and iteration

## Question 60

Two candidate use cases have been assessed at broadly equal annual value. The first needs data currently held by a third party under a contract that prohibits secondary use. The second needs data the company already owns and processes. Which should be sequenced first, and why?

* **A.** The first, because resolving the contractual constraint early unblocks a class of future use cases as well as this one

* **B.** The second, because equal value at materially lower feasibility risk delivers a demonstrated outcome sooner, which is what funds the harder work later

* **C.** Both in parallel, since they draw on separate data sources and will not contend for the same engineering effort

* **D.** Whichever has the more engaged executive sponsor, since sponsorship determines whether either reaches production

**Correct Answer:** B. The second, because equal value at materially lower feasibility risk delivers a demonstrated outcome sooner, which is what funds the harder work later

## Question 67

An architect has one discovery session with a new client and must prioritise. Which TWO questions most change the architecture that follows?

* **A.** What does a wrong answer cost, who bears that cost, and how would anyone notice it was wrong

* **B.** When is the first demonstration to the executive team scheduled

* **C.** What is the budget available for licences in the current financial year

* **D.** Which model provider and tier does the client expect the solution to use

* **E.** Where does the required data live, who may access which parts of it, and under what obligations

**Correct Answer:** A. What does a wrong answer cost, who bears that cost, and how would anyone notice it was wrong; E. Where does the required data live, who may access which parts of it, and under what obligations

## Question 73

For each activity, select the lifecycle phase it primarily belongs to. Options may be used more than once. Activity: Choosing chunking and indexing strategies for the agreed corpus

* **A.** Discovery

* **B.** Monitoring and iteration

* **C.** Design

* **D.** Handoff

**Correct Answer:** C. Design

## Question 81

For each activity, select the lifecycle phase it primarily belongs to. Options may be used more than once. Activity: Transferring ownership of the evaluation suite, including who runs it and what threshold blocks a release

* **A.** Monitoring and iteration

* **B.** Discovery

* **C.** Design

* **D.** Handoff

**Correct Answer:** D. Handoff

## Question 84

A receiving team will own a delivered system and must be able to change it safely. Which TWO artefacts most directly enable that?

* **A.** The evaluation suite, with instructions to run it, so any change can be tested before it ships

* **B.** The backlog of features considered but never implemented

* **C.** A recording of the final stakeholder demonstration

* **D.** An organisation chart showing who to contact in the delivering team

* **E.** Decision records explaining the constraints behind key choices, so the team does not unknowingly reverse something load-bearing

**Correct Answer:** A. The evaluation suite, with instructions to run it, so any change can be tested before it ships; E. Decision records explaining the constraints behind key choices, so the team does not unknowingly reverse something load-bearing

## Question 88

For each activity, select the lifecycle phase it primarily belongs to. Options may be used more than once. Activity: Facilitating a workshop to agree what success will mean and exactly how it will be measured

* **A.** Discovery

* **B.** Handoff

* **C.** Monitoring and iteration

* **D.** Design

**Correct Answer:** A. Discovery

## Question 93

A team has adopted AI-assisted development but reports that the output frequently needs substantial rework. Which TWO changes most improve the return on the tooling?

* **A.** Give the tooling the project's conventions, architecture, and common commands in checked-in configuration it loads automatically

* **B.** Reduce code review depth on AI-authored changes, since rework is being caught twice

* **C.** Adopt additional AI development tools so developers can choose whichever performs best for each task

* **D.** Increase the tooling's autonomy so it completes larger units of work without interruption

* **E.** Give the tooling a way to verify its own work - the test command, the build, the linter - so it can find and fix its errors before a human sees them

**Correct Answer:** A. Give the tooling the project's conventions, architecture, and common commands in checked-in configuration it loads automatically; E. Give the tooling a way to verify its own work - the test command, the build, the linter - so it can find and fix its errors before a human sees them
