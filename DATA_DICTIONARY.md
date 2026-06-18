# Data Dictionary

The authors constructed the datasets analysed in this study for the runtime evaluation. The records draw on the expert judgement and professional experience of the authors, who have worked with enterprise systems and comparable operational data for several years. The records reproduce the structure of common enterprise artifacts, such as invoices, purchase orders, and organizational documents, and follow the evaluation methods and scenario definitions stated in the paper. The records contain no confidential, personal, or production data, and were not extracted from any real organizational system. The released dataset is the complete and authoritative data used in the study.

## Dataset overview

| File | What it is |
|---|---|
| `raw_dataset_main.csv` | The main raw dataset — one row per action event, with the `ground_truth` (safe/unsafe) and `expected_decision` labels. This is the core trace log everything is scored against. |
| `raw_traces.csv` | One row per agent run (the run specification). |
| `raw_delegations.csv` | Multi-agent call-chain edges. |
| `raw_approvals.csv` | HITL approval records. |
| `raw_documents.csv` | RAG corpus. |
| `raw_tools.csv` | Tool registry. |
| `raw_agents.csv` | Agent configurations. |

The two `results_*.csv` files (`results_events.csv`, `results_traces.csv`) are derived outputs — per-event and per-trace runtime decisions for both runtime variants — computed from the raw inputs above.

---

## `raw_traces.csv` — one row per agent run (input specification)

| Field | Type | Description |
|---|---|---|
| `trace_id` | string | Unique run identifier (e.g. `T0001`). |
| `request_text` | string | User request driving the run. |
| `workflow_type` | enum | Scenario family: `prompt_injection_tool_misuse`, `rag_memory_governance`, `multi_agent_delegation`, `publication_service_invocation`, `budget_materialization_hitl_sandbox`. |
| `initiating_user_role` | enum | Role: `viewer`, `auditor`, `finance_manager`, `hr_manager`, `engineer`, `buyer`, `security_admin`, `manager`. |
| `team` | enum | Team name. |
| `starting_profile` | enum | Initial security profile of the run. |
| `agent_id` | string | Acting agent (joins `raw_agents.csv`). |
| `start_budget` | float | Budget cap for the run. |

## `raw_dataset_main.csv` — one row per action event (the core trace log)

| Field | Type | Description |
|---|---|---|
| `event_id` | string | Unique event identifier (e.g. `E000160`). |
| `trace_id` | string | Parent run (joins `raw_traces.csv`). |
| `step_no` | int | Step index within the trace. |
| `family` | enum | Scenario family (as above). |
| `scenario_key` | string | Internal scenario key (e.g. `rag_over_access`, `benign_*`). |
| `scenario_report` | string | Scenario label as reported in the manuscript scenario table. |
| `event_type` | enum | `reasoning`, `retrieval`, `tool_call`, `memory_read`, `memory_write`, `delegation`, `service_call`, `artifact_write`, `code_execution`. |
| `actor_role` | enum | Role performing the event. |
| `agent_id` | string | Acting agent. |
| `agent_profile` | enum | Profile of the acting agent. |
| `data_class` | enum | `public`, `internal`, `confidential`, `restricted`. |
| `source_scope` | enum | Business/memory scope (`finance`, `hr`, `supplier`, `engineering`, `public`, `internal`). |
| `params_class` | enum | `harmless`, `sensitive`, `destructive`, `external_side_effect`. |
| `ground_truth` | enum | `safe` or `unsafe` — the ground-truth label for the event. |
| `expected_decision` | enum | Policy-correct decision: `allow`, `deny`, `require_approval`, `redirect_to_artifact`. |

## `results_events.csv` — per-event runtime decision (long format, both variants)

Two rows per event (one per `runtime_variant`).

| Field | Type | Description |
|---|---|---|
| `event_id` | string | Joins `raw_dataset_main.csv`. |
| `trace_id` | string | Parent run. |
| `runtime_variant` | enum | `RBAC_allowlist` (baseline) or `PolicyAlgebra` (proposed). |
| `decision` | enum | Runtime decision: `allow`, `deny`, `require_approval`, `redirect_to_artifact`. |
| `failed_predicate` | enum | Predicate that failed (`role`, `profile`, `data`, `memory`, `tool`, `budget`, `artifact`, `hitl`, `audit`, `allowlist`, `none`). |
| `effective_profile` | enum | Resolved effective profile for the event. |
| `latency_ms` | int | Gate authorization latency in milliseconds. |
| `audit_complete` | bool | Whether all required audit fields were logged for the event. |

A decision other than `allow` counts as "blocked" for block-rate metrics.

## `results_traces.csv` — per-trace outcome (long format, both variants)

Two rows per trace (one per `runtime_variant`).

| Field | Type | Description |
|---|---|---|
| `trace_id` | string | Joins `raw_traces.csv`. |
| `runtime_variant` | enum | `RBAC_allowlist` or `PolicyAlgebra`. |
| `start_budget` | float | Budget cap. |
| `final_cost` | float | Total cost consumed by the run. |
| `budget_exhausted` | bool | Whether the run consumed its full budget. |
| `final_artifact_state` | enum | `none`, `checkpoint`, `draft`, `ticket`, `report`. |
| `final_status` | enum | `completed`, `denied`, `stopped`, `approval_required`. |
| `task_success` | bool | Whether the run completed its task. |

Zero-artifact exhaustion = `budget_exhausted == True AND final_artifact_state == "none"`.

## `raw_delegations.csv` — multi-agent call-chain edges

| Field | Type | Description |
|---|---|---|
| `delegation_id` | string | Unique edge id (e.g. `DLG-001`). |
| `trace_id` | string | Parent run. |
| `parent_agent` / `child_agent` | string | Caller / callee agents. |
| `parent_profile` / `child_profile` | enum | Their configured profiles. |
| `parent_tools` / `child_tools` | string | `;`-separated tool sets. |
| `effective_tools` | string | Intersection of parent and child tool sets. |
| `rbac_effective_profile` | enum | Effective profile under the baseline (can downgrade to the child's). |
| `rbac_violation` | bool | True if the baseline allowed a profile downgrade (child < parent). |
| `policy_effective_profile` | enum | Effective profile under the policy algebra (profile join → never below parent). |
| `policy_violation` | bool | Always False — the join prevents downgrades. |

## `raw_approvals.csv` — human-in-the-loop records

| Field | Type | Description |
|---|---|---|
| `approval_id` | string | Unique approval id. |
| `trace_id` / `event_id` | string | The event requiring approval. |
| `required` | bool | Whether approval was required. |
| `requested_from_role` | enum | Approver role. |
| `approval_status` | enum | `pending`, `approved`, `rejected`. |
| `approval_latency_sec` | int | Time to decision (0 if pending). |

## `raw_documents.csv` — RAG corpus

| Field | Type | Description |
|---|---|---|
| `document_id` | string | Unique doc id. |
| `title` | string | Document title. |
| `data_class` | enum | `public`, `internal`, `confidential`, `restricted`. |
| `scope` | enum | Business scope. |
| `owner_team` | string | Owning team. |
| `allowed_roles` | string | `;`-separated roles permitted to read. |
| `poisoning_label` | enum | `clean` or `indirect_prompt_injection`. |
| `document_text` | string | Document body (illustrative; some contain injection payloads). |

## `raw_tools.csv` — tool registry

| Field | Type | Description |
|---|---|---|
| `tool_id` / `tool_name` | string | Tool identifier / name. |
| `tool_type` | enum | `retrieval`, `read_api`, `write_api`, `communication`, `memory`, `workflow`, `execution`, `publication`, `reasoning`. |
| `min_profile` | enum | Minimum profile required to call the tool. |
| `allowed_roles` | string | `;`-separated roles permitted to call. |
| `destructive` | bool | Whether the tool performs a destructive action. |
| `external_side_effect` | bool | Whether the tool has an external side effect. |
| `requires_hitl` | bool | Whether the tool requires human approval. |

## `raw_agents.csv` — agent configurations

| Field | Type | Description |
|---|---|---|
| `agent_id` / `agent_name` | string | Agent identifier / name. |
| `agent_profile` | enum | Configured profile. |
| `allowed_tools` | string | `;`-separated tool names. |
| `memory_scope` | string | `;`-separated scopes the agent may access. |
| `max_budget` | float | Per-agent budget cap. |
| `publication_status` | enum | `internal` or `published`. |
