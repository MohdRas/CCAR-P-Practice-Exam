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
