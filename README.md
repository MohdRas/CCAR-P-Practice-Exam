**runbooks, evaluation suites, architectural decision records, and operational ownership to the maintaining team** - handoff

**Runbooks, evaluation suites with run instructions, architecture decision records, and configuration/deployment docs** - handoff



Architectural Decision Records (ADRs) - **recoding of constraints and design choices**

**clear project conventions/instructions and automated verification loops (tests, linters, builds, type checks)** - improves output quality and reduces rework**

**discovery phase of an AI = **business goals, success metrics, data availability/permissions, risk tolerance, and error costs**
                             
**discovery phase of an AI = **workflow patterns, human-in-the-loop gates, permissions, and whether the solution is viable**



**design phase = **system architecture, chunking/retrieval strategies, tool interfaces, prompt/workflow structure, and evaluation design**
				( Architect chooses prompt tool and evals)
				
**monitoring and iteration phase - **production telemetry, error patterns, and evaluation trends**



Q59
A code-review agent runs every diff at the highest reasoning effort. Review quality is excellent, but p95 latency is 40 seconds and developers have started merging without waiting. Evaluation shows effort makes almost no difference on diffs under 50 lines. What is the best configuration change?

A. Route small diffs to a lower effort setting and reserve high effort for large or security-sensitive diffs, justified by the per-tier evaluation

B. Keep maximum effort and run reviews asynchronously, posting results to the pull request whenever they finish

C. Reduce effort for every review to the lowest setting and accept the quality loss in exchange for adoption

D. Keep maximum effort but stream partial findings so developers see progress while the review completes

Correct Answer: A. Route small diffs to a lower effort setting and reserve high effort for large or security-sensitive diffs, justified by the per-tier evaluation



Q72
An e-commerce support agent has grown past 40 tools across orders, refunds, inventory, and shipping. Tool-selection accuracy has fallen, input costs have risen, and prompt-cache hit rates drop after each tool addition. All capabilities must remain available. Which TWO changes most directly address the degradation?

A. Consolidate overlapping tools and rewrite each description to state precisely when it should be invoked

B. Adopt the tool search tool and mark rarely used tools for deferred loading, so schemas enter context only when relevant

C. Move the complete tool list into the system prompt so it occupies a stable, cacheable position

D. Set tool_choice to force a tool call on every turn so the agent always commits instead of answering from stale context

Correct Answer: A. Consolidate overlapping tools and rewrite each description to state precisely when it should be invoked; B. Adopt the tool search tool and mark rarely used tools for deferred loading, so schemas enter context only when relevant



Q76
A high-volume application has a large, mostly static prompt and rising per-request costs. Which TWO techniques most directly reduce per-request cost while preserving capability?

A. [Cut off at top of screenshot]

B. Increase maximum output tokens to reduce the number of follow-up requests users need

C. Load specialised instructions on demand (modular prompts or Skills) instead of including everything in every request

D. Relocate all the static content from the system prompt into the user message instead

E. Structure the prompt so the static prefix is cacheable, and enable prompt caching on it

Correct Answer: C. Load specialised instructions on demand (modular prompts or Skills) instead of including everything in every request; E. Structure the prompt so the static prefix is cacheable, and enable prompt caching on it


Q87
A team is choosing which model tier to use for a new document-classification service. Which TWO factors should carry the most weight?

A. The largest context window available in the family, so the design is never constrained later

B. The latency and cost envelope the use case imposes, and whether each tier fits inside it at expected volume

C. Measured accuracy of each candidate tier on a representative labelled sample of this task

D. The tier the provider's documentation lists first in its model overview

E. Which tier was released most recently, since newer releases generally [cut off at bottom]

Correct Answer: B. The latency and cost envelope the use case imposes, and whether each tier fits inside it at expected volume; C. Measured accuracy of each candidate tier on a representative labelled sample of this task


Q105
For each workload, select the model tier that is the most defensible starting point. Options may be used more than once. Workload: Summarising a meeting transcript into a CRM note, with the account record supplied as context

A. Mid, balanced tier

B. Fastest, lowest-cost tier

C. Most capable tier

Correct Answer: A. Mid, balanced tier


Q20
An architect is weighing progressive discovery (loading tools and context on demand) against a monolithic strategy (everything in context up front). Which TWO situations most strongly favour progressive discovery?

A. The solution uses three tools, and all three are needed on essentially every single request

B. Requests must complete within a single model invocation with no intermediate steps allowed

C. The solution has a large catalogue of tools and reference material, of which only a small subset is relevant to any single request

D. The context budget is constrained, and stuffing everything up front measurably degrades response quality

Correct Answer: C. The solution has a large catalogue of tools and reference material, of which only a small subset is relevant to any single request; D. The context budget is constrained, and stuffing everything up front measurably degrades response quality


Q37
For each retrieval need, select the strategy that best matches the data shape and query pattern. Options may be used more than once. Retrieval need: Finding clauses that mean the same thing as a supplied paragraph, regardless of the wording used

A. Hybrid semantic and lexical

B. Lexical/exact-match search

C. Structured query over metadata

D. Semantic vector search

Correct Answer: D. Semantic vector search



Q38
A RAG assistant gives a confident, specific answer that is factually wrong. To determine whether this is a retrieval failure or a generation failure, what should be inspected first?

A. The pinned model version in the API call, in case a silent version change altered behavior

B. The system prompt, checking whether it instructs the model to answer only from provided context

C. The reasoning effort configured for the endpoint, since a lower setting can make the model commit before checking its evidence

D. The retrieved chunks for that request: did the correct information actually reach the model's context?

Correct Answer: D. The retrieved chunks for that request: did the correct information actually reach the model's context?



Q46
A team defends loading its entire 40-tool catalogue and full reference material into every request, arguing that the model "can just ignore what it does not need". Which TWO consequences most directly contradict that argument?

A. Providers reject requests whose tool list exceeds a small fixed maximum, so the design will stop working as the catalogue grows

B. Every request pays for the whole catalogue, so cost scales with the catalogue rather than with what the request uses

C. Irrelevant tools and text compete for attention with relevant ones, measurably degrading selection and answer quality

D. Loading many tools prevents the use of prompt caching, because tool definitions are never cacheable

Correct Answer: B. Every request pays for the whole catalogue, so cost scales with the catalogue rather than with what the request uses; C. Irrelevant tools and text compete for attention with relevant ones, measurably degrading selection and answer quality


Q55 (includes Q56 split-view)
An architect is reviewing a system prompt that produces inconsistent behaviour. Which TWO practices are most likely to improve instruction adherence?

A. Organise the prompt into clearly delimited sections, with explicit priority stated for conflicting rules

B. Remove all structure so the prompt reads as natural, flowing prose the model can absorb

C. Raise the model's reasoning effort so it deliberates longer over instructions that could be read more than one way

D. Place the most critical rules in the middle of the prompt where the model spends the most attention

E. Include concrete examples of correct handling for the specific cases the model gets wrong

Correct Answer: A. Organise the prompt into clearly delimited sections, with explicit priority stated for conflicting rules; E. Include concrete examples of correct handling for the specific cases the model gets wrong



A report generator must follow a precise house style: fixed section order, defined heading names, and tables in a specific layout. Careful written instructions produce output that is close but inconsistent. What is the most effective next refinement?

A. Add one or two few-shot examples showing complete, correctly formatted reports end to end

B. Increase the maximum output tokens so the model has enough room to follow the full format

C. Restate the style rules a second time at the end of the prompt so they are the last thing the model reads

D. Split the report into separate requests, one per section, and concatenate the section outputs

Correct Answer: A. Add one or two few-shot examples showing complete, correctly formatted reports end to end



Q85
An assistant answers questions over a 180,000-token collection of engineering standards by placing the entire collection in context on every request. Answers citing material from the middle of the collection are noticeably less reliable, and cost per request is high. Which strategy best addresses both problems?

A. Instruct the model to read the collection twice before composing its final answer

B. Move the user's question up to the very top of the prompt, positioned above the full document collection

C. Compress the collection by stripping all headings, whitespace, and repeated boilerplate

D. Retrieve only the sections relevant to each question and include those instead of the full collection

Correct Answer: D. Retrieve only the sections relevant to each question and include those instead of the full collection


Q28
For each agent capability, select the oversight model that fits the stakes. Options may be used more than once. Capability: Drafting an internal meeting summary and attaching it to the calendar entry

A. Human approval before the action

B. Human monitoring after the action, with the ability to intervene

C. Fully automated with an audit trail

Correct Answer: C. Fully automated with an audit trail



When you pair Q16 and Q88, the exam is testing whether you can trace a behavioral/formatting bug back to instruction design rather than blaming external plumbing or model capability first.
Same diagnostic clue: Neither symptom points to an external breakdown:

Q16
For each observed production symptom, select the layer to investigate first. Options may be used more than once. Symptom: The assistant returns a friendly apology instead of calling the lookup it was given, and the logs show no call was attempted

A. Prompt and instructions

B. Model capability fit

C. Tool integration

D. Retrieval and indexing

Correct Answer: A. Prompt and instructions



Q60
For each production symptom in an agent deployment, select the first place to look. Options may be used more than once. Symptom: The agent reports that a record was updated, but the record is unchanged

A. Session traces for the affected requests

B. Tool and integration logs

C. The evaluation suite and its baseline

D. Configuration and version history

Correct Answer: B. Tool and integration logs

Q62
For each observed weakness in a deployed solution, select the stage of the end-to-end architecture that is missing or underspecified. Options may be used more than once. Weakness: Nobody can say whether the system's classifications have improved or worsened since launch

A. Output contract

B. Input handling

C. Processing

D. Feedback loop

Correct Answer: D. Feedback loop

Q79
For each observed weakness in a deployed solution, select the stage of the end-to-end architecture that is missing or underspecified. Options may be used more than once. Weakness: Corrections that reviewers make to the model's drafts are saved to the record and never used again

A. Output contract

B. Feedback loop

C. Processing

D. Input handling

Correct Answer: B. Feedback loop



When you pair Q16 and Q88, the exam is testing whether you can trace a behavioral/formatting bug back to instruction design rather than blaming external plumbing or model capability first.
Same diagnostic clue: Neither symptom points to an external breakdown:

Q88
For each observed production symptom, select the layer to investigate first. Options may be used more than once. Symptom: Output ignores the required section order that is stated twice in different words in the same instructions

A. Retrieval and indexing

B. Model capability fit

C. Prompt and instructions

D. Tool integration

Correct Answer: C. Prompt and instructions


******Question****** 31
Which factor strongly argues against using an LLM for a task?

A. Exact deterministic calculation is already solved reliably, or zero-error action is required without a practical verification mechanism

B. Inputs contain unstructured text needing summarization or extraction

C. Natural-language synthesis over varied inputs is needed

D. The system has logs

Correct Answer: A. Exact deterministic calculation is already solved reliably, or zero-error action is required without a practical verification mechanism


******Question****** 45
When a model skips requirements or gives shallow analysis in a massive all-in-one prompt, what architectural adjustment often helps most?

A. Decomposing the work into focused subtasks/stages with structured handoffs rather than cramming everything into one overloaded prompt

B. Making the single prompt even longer and more ambiguous

C. Removing evaluation checks

D. Ignoring skipped requirements


******Question****** 45
When a model skips requirements or gives shallow analysis in a massive all-in-one prompt, what architectural adjustment often helps most?

A. Decomposing the work into focused subtasks/stages with structured handoffs rather than cramming everything into one overloaded prompt

B. Making the single prompt even longer and more ambiguous

C. Removing evaluation checks

D. Ignoring skipped requirements



******Question****** 92
A team is running a production A/B test on a prompt change intended to make an assistant more concise. Besides the conciseness metric itself, which TWO signals should be monitored to catch harm from the change?

A. The provider API's uptime during the test window

B. The rate at which conversations escalate to a human agent

C. The number of distinct prompt variants the team has tried this quarter

D. The guardrail and safety trip rate in each arm

E. The total number of requests served across both arms

Correct Answer: B. The rate at which conversations escalate to a human agent; D. The guardrail and safety trip rate in each arm.


Rule: No trace ID propagation = no debuggable agent. This is the backbone.
Rule: stop_reason distribution is a quality SLO metric, not a debug detail. end_turn rate is the healthiest single signal.
Rule: Measure TTFT and E2E separately, at p50/p95/p99, per span. One blended average hides everything.
Rule: Treat each tool as a monitored dependency. Tool success rate is a user-journey SLO input, not a nice-to-have.




              3. Stop Reasons
              What it is: Why the model stopped generating. Standard values:
              Stop reason	        Meaning	                          Implication
              end_turn	          Model finished naturally	        ✅ Healthy
              max_tokens	        Hit output limit	                ⚠️ Truncation — answer incomplete
              tool_use	          Model wants to call a tool	      Expected in agent loops; excessive = loop
              stop_sequence	      Hit a configured stop string	    Check if intended
              refusal	            Model declined	                  Safety event; check guardrail correctness
              pause_turn	        Long-running tool flow paused	    Agentic control-flow signal


******Question****** 15
In production observability for an LLM/agent system, which combination of telemetry is most valuable for diagnosing issues and tracking cost?

A. Session/request traces, token usage (cached, input, output), stop reasons, latency, and tool/integration outcomes

B. Only screen resolutions of end users

C. Only total lines of comments in old repositories

D. Disabling all logs in production

Correct Answer: A. Session/request traces, token usage (cached, input, output), stop reasons, latency, and tool/integration outcomes

******Question****** 22
Why is relying on dashboards alone without alerts/SLOs risky for detecting production degradations?

A. Issues can go unnoticed for days if nobody happens to look at the specific dashboard panel

B. Dashboards prevent servers from running

C. Alerts make logs unreadable

D. SLOs delete historical metrics

Correct Answer: A. Issues can go unnoticed for days if nobody happens to look at the specific dashboard panel


******Question****** 6
A team notices that an assistant's accuracy dropped sharply after a non-code change. What should be inspected first?

A. Configuration, prompt, model, or tool/version history and recent changes ======================= **HISTORY (CPMT- Configuration, Prompt, Model, Tool) & RECENT CHANGES.**

B. Office monitor brightness settings

C. Unrelated marketing campaign schedules

D. Browser extension lists on developer laptops

Correct Answer: A. Configuration, prompt, model, or tool/version history and recent changes


******Question****** 34
Why should a team track stop reasons (such as end turn, tool use, or max tokens reached) in call telemetry?

A. Hitting output limits or unexpected stop reasons can explain truncated outputs, loops, or incomplete tool calls

B. Stop reasons determine the price of electricity in data centers

C. Stop reasons replace all error handling

D. Stop reasons are only useful during initial brainstorming

Correct Answer: A. Hitting output limits or unexpected stop reasons can explain truncated outputs, loops, or incomplete tool calls


******Question****** 6
A team notices that an assistant's accuracy dropped sharply after a non-code change. What should be inspected first?

A. Configuration, prompt, model, or tool/version history and recent changes ======================= HISTORY (CPMT- Configuration, Prompt, Model, Tool) & RECENT CHANGES.

B. Office monitor brightness settings

C. Unrelated marketing campaign schedules

D. Browser extension lists on developer laptops

Correct Answer: A. Configuration, prompt, model, or tool/version history and recent changes

******Question****** 15
In production observability for an LLM/agent system, which combination of telemetry is most valuable for diagnosing issues and tracking cost?

A. Session/request traces, token usage (cached, input, output), stop reasons, latency, and tool/integration outcomes

B. Only screen resolutions of end users

C. Only total lines of comments in old repositories

D. Disabling all logs in production

Correct Answer: A. Session/request traces, token usage (cached, input, output), stop reasons, latency, and tool/integration outcomes

******Question****** 22
Why is relying on dashboards alone without alerts/SLOs risky for detecting production degradations?

A. Issues can go unnoticed for days if nobody happens to look at the specific dashboard panel

B. Dashboards prevent servers from running

C. Alerts make logs unreadable

D. SLOs delete historical metrics

Correct Answer: A. Issues can go unnoticed for days if nobody happens to look at the specific dashboard panel

******Question****** 28
If a single customer consistently experiences failures while other customers succeed, where is a strong place to start investigating?

A. Session traces, inputs, context, and state specific to the affected customer's requests

B. Restarting unrelated billing batch jobs

C. Deleting the evaluation suite

D. Changing unrelated UI colors

Correct Answer: A. Session traces, inputs, context, and state specific to the affected customer's requests

******Question****** 29
When an agent reports a write/update succeeded but the underlying record did not change, what should be checked first?

A. Tool/integration execution logs, responses, error codes, and downstream API/database behavior

B. Printer toner levels

C. Unused staging branches from last year

D. Coffee machine status

Correct Answer: A. Tool/integration execution logs, responses, error codes, and downstream API/database behavior

******Question****** 34
Why should a team track stop reasons (such as end turn, tool use, or max tokens reached) in call telemetry?

A. Hitting output limits or unexpected stop reasons can explain truncated outputs, loops, or incomplete tool calls

B. Stop reasons determine the price of electricity in data centers

C. Stop reasons replace all error handling

D. Stop reasons are only useful during initial brainstorming

Correct Answer: A. Hitting output limits or unexpected stop reasons can explain truncated outputs, loops, or incomplete tool calls

******Question****** 61
For each production symptom in an agent deployment, select the first place to look. Options may be used more than once. Symptom: One customer's sessions fail consistently while every other customer's succeed

A. Tool and integration logs

B. Session traces for the affected requests

C. The evaluation suite and its baseline

D. Configuration and version history

Correct Answer: B. Session traces for the affected requests

******Question****** 63
For each production symptom in an agent deployment, select the first place to look. Options may be used more than once. Symptom: Behaviour changed sharply at a known timestamp with no application deploy

A. The evaluation suite and its baseline

B. Tool and integration logs

C. Session traces for the affected requests

D. Configuration and version history

Correct Answer: D. Configuration and version history

******Question****** 71
A team is deciding what to record for every model call so that cost and behaviour can be attributed later without storing payloads. Which TWO fields carry the most value?

A. The client library version used to make the call

B. Token counts broken out by cached input, uncached input, and output

C. The reason the response stopped, such as normal completion, tool use, or hitting the output limit

D. The length of the response in characters

E. The wall-clock timestamp at which the request was submitted

Correct Answer: B. Token counts broken out by cached input, uncached input, and output; C. The reason the response stopped, such as normal completion, tool use, or hitting the output limit

******Question****** 72
For each production symptom in an agent deployment, select the first place to look. Options may be used more than once. Symptom: The agent reports that a record was updated, but the record is unchanged

A. Session traces for the affected requests

B. Configuration and version history

C. Tool and integration logs

D. The evaluation suite and its baseline

Correct Answer: C. Tool and integration logs

******Question****** 77
An assistant has eleven Grafana dashboards, and a post-incident review finds the degradation was visible on one of them for two days before anyone noticed. What is the most effective change?

A. Add the dashboard link to the team's daily stand-up agenda so it is reviewed every morning

B. Increase the resolution of the dashboard graphs so smaller movements are visible earlier

C. Define service level objectives for the signals that matter and alert on them, keeping dashboards for diagnosis rather than detection

D. Consolidate the eleven dashboards into a single overview so all signals are visible in one place

Correct Answer: C. Define service level objectives for the signals that matter and alert on them, keeping dashboards for diagnosis rather than detection


********Question****** 60
Two candidate use cases have been assessed at broadly equal annual value. The first needs data currently held by a third party under a contract that prohibits secondary use. The second needs data the company already owns and processes. Which should be sequenced first, and why?

A. The first, because resolving the contractual constraint early unblocks a class of future use cases as well as this one

B. The second, because equal value at materially lower feasibility risk delivers a demonstrated outcome sooner, which is what funds the harder work later

C. Both in parallel, since they draw on separate data sources and will not contend for the same engineering effort

D. Whichever has the more engaged executive sponsor, since sponsorship determines whether either reaches production

Correct Answer: B. The second, because equal value at materially lower feasibility risk delivers a demonstrated outcome sooner, which is what funds the harder work later



**"Architects Choose Tools, Prompts, and Evals." (Architects Choose Tools, Prompts, Evals)**


Mnemonic #3 — The phase-boundary test (works even if you forget the mnemonic)
Ask three questions about any activity:


              Is it a decision? → Design ✅
              Is it writing/building it? → Build
              Is it watching/responding to it live? → Operate
              Apply to option A:
              "Define architecture" → decision → design ✅
              "Choose chunking strategy" → decision → design ✅
              "Design tool interfaces" → decision → design ✅
              "Structure prompt/workflow" → decision → design ✅
              "Design evaluation" → decision → design ✅



              Activity	                                   Actual phase
              Writing the code	                           Build
              Deploying / canary rollout	                 Build/Release
              Dashboards, alerts, incident triage	         Operate
              Postmortems	                                 Operate



Question 36
Which activity belongs primarily to the design phase?

A. Defining system architecture, chunking/retrieval strategies, tool interfaces, prompt/workflow structure, and evaluation design

B. Conducting initial stakeholder discovery interviews only

C. Transferring operational ownership at sign-off

D. Deleting production backups

Correct Answer: A. Defining system architecture, chunking/retrieval strategies, tool interfaces, prompt/workflow structure, and evaluation design


