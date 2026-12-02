# Design Decisions, Limitations, and Next Steps

**Chosen Domain/Goal:** Autonomous web research and evidence-based summarization.

**Design:** The system uses Gemini LLM to generate a short research plan from the user's natural-language goal. A controller executes the plan using two tools: DuckDuckGo web search and a webpage reader. The LLM then generates a structured research report using the collected information. The application displays its plan and execution events and saves the results as Markdown and JSON files.

**Failure Handling:** Tool calls use exception handling and bounded retries. The `--demo-failure` option deliberately injects a webpage-reader failure to demonstrate error handling. During testing, the retry also encountered a timeout, but the agent continued researching other sources and completed the report.

**Assumptions/Test Data:** No fixed dataset is required. The user provides a research goal, and the agent retrieves live public web results. Test goals and actual execution outputs are recorded for demonstration.

**Limitations:** Search rankings and webpage access depend on external services. Some websites block automated requests or require JavaScript. LLM-generated summaries may omit context or misinterpret information, so important claims should be verified manually.

**Outputs:** The program generates `final_report.md`, `run_report.json`, and `agent_logs.jsonl` inside the `outputs/` folder.

**With More Time:** Add automated unit tests, source credibility checks, claim-level citations, caching, rate limits, improved retry policies, and a human review step.