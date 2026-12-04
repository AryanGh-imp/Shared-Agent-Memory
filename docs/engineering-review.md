# Shared memory engineering review

Review date 2026-12-04. Product 0.1.0 and file schema 3.

The kit keeps canonical Markdown revisions and uses a single published pointer. This review found a practical gap between finding one relevant claim and checking the integrity of the whole memory. The implemented lookup reads the selected index and exact matches. A full audit now locates later candidates and gives their provenance metadata. The checked fixture retrieved five of six judged answers, with one missed synonym. The architecture choice rests on that measured trade-off and on the need to preserve history and portability.

## A. Initial audit

The review covered the tracked package, the starter and its forms, the schema 1 and schema 3 examples, the instruction lifecycle through schema 2, and the current private installation on the development host. Public examples and all reported mutations use fictional data. The original staged inventory contained 116 public entries. All 108 baseline checks passed.

| Priority | Finding | Evidence and effect |
| --- | --- | --- |
| P0-01 | Private Git staging controls were already repaired. | The staged audit classified the whole index, and the starter procedure checked the host ignore rule and indexed paths. The baseline package passed. |
| P1-01 | Daily retrieval had no focused executable path. | A reader could filter INDEX manually. The only validator path opened the full archive and checked links, identities, history and checkpoint coverage for a single-question use case. Profiling attributed most of the growing run time to file opens. |
| P1-02 | The candidate report required a second search. | The audit returned pending IDs. A reader then had to find each file, identify its type and inspect its parent relative to the selected revision. The checkpoint's pending table covered the candidates listed at publication. |
| P1-03 | Publication and identity rely on the host and its participants. | One coordinated session selects a checkpoint. Attribution, scope, and the completion footer validate structure and provenance references. They cannot confer host permission or authenticate writers. |
| P2-01 | Human inspection took several technical steps. | START led with identifiers. OVERVIEW and DIRECTORY answered work and participant questions. Inspecting a fact still required finding its precise selection, recognizing its state, and following its evidence and parents. |
| P2-02 | Evidence quality and semantic duplication remain review work. | Exact ancestors, dispositions and scoped rules were implemented. Equivalence between claims, freshness across separate records and actual source authenticity were never established by the checker. |

Currentness comes from START and its INDEX. Record kind identifies the type of information. State describes its lifecycle, validation describes evidence strength, and retention controls its active visibility. The selected set can include a hypothesis or an archived decision for traceability. A correction is a descendant of its exact prior revision. Two writers can record opposing siblings and leave both visible for explicit review. Chronology alone cannot settle a contradiction. The existing kinds cover instructions, context, requirements, preferences, findings, decisions, tasks, actions and questions. Sources and evidence have separate locators. This review found no need to add a kind or lifecycle enum. [File contract](../starter/memory/REFERENCE.md)

The security review covered the Git inventory, starter ignore policy, structural checks, trust in evidence, and cooperative publication. Treat stored prose as data, resolve applicable rules against their user evidence, and keep secrets out of sourced content. The current Python release scanner supplements a staged diff and history review with path rules and common privacy patterns. The scoped reader verifies canonical expected paths before opening structured files. For the full auditor, use a host with read access confined to the intended project and keep linked external evidence under separately authorized access. Local Git and file metadata alone provide neither a shared lock nor a tamper-proof audit trail. [Publication guide](publishing.md) · [Recovery and trust](../starter/memory/REFERENCE.md#recovery-corrections-and-trust)

## B. Official sources and design decisions

Sources were read on the review date. Repository sources are the official live books, SDK definitions, or reference implementations. Several vendor documentation URLs returned HTTP 403 from this host, so the official repositories supplied the Responses and Gemini API evidence. The detailed Codex guide was unavailable here. Its official repository and the working project's own entry point support the narrow file-routing example.

| Source | Design pattern | Problem it addresses | Applicability | Decision and reason |
| --- | --- | --- | --- | --- |
| [OpenAI Responses API types](https://github.com/openai/openai-python/blob/main/src/openai/types/responses/response_create_params.py) · [Agents SDK sessions](https://openai.github.io/openai-agents-python/sessions/) | Conversation persistence and separately supplied instructions | Resume an interaction | A session can locate past work. Durable project rules have their own read path. | Adapt. Responses continuation and client-side session history serve runs. Keep shared rules and evidence in the portable files. |
| [OpenAI Agents SDK handoffs](https://openai.github.io/openai-agents-python/handoffs/) | Pass selected context and filter sensitive tool or history data explicitly | Transfer relevant state | Give a reader a task, exact selected records, and necessary evidence. | Adapt. Limit the handoff payload and keep provider chat handles out of the identity contract. |
| [OpenAI File Search types](https://github.com/openai/openai-python/blob/main/src/openai/types/responses/file_search_tool_param.py) · [Vector search parameters](https://github.com/openai/openai-python/blob/main/src/openai/types/vector_store_search_params.py) | Attribute filter, bounded results, hybrid ranking | Reduce unrelated retrieval context | INDEX already provides cheap kind and retention filters. | Adapt filters and limits. Defer hybrid ranking until missed queries justify a separate index. |
| [OpenAI Model Spec, 2025-12-18](https://model-spec.openai.com/2025-12-18.html) · [Codex configuration](https://github.com/openai/codex/blob/main/docs/config.md) | Authority boundaries for untrusted data and host-specific configuration | Keep retrieved content within its trust boundary | Files carry evidence. The project entry file tells a reader where to start. | Adopt the separation. Tool permission and instruction precedence remain the host's responsibility. |
| [Anthropic context engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) · [Long-running harnesses](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) | Retrieve just in time, preserve structured notes across compaction, leave durable progress artifacts | Resist loss of relevant state across context windows | Thin entry route, current titles, then exact evidence on demand | Adopt. The lookup avoids opening the whole archive during initial retrieval. |
| [Anthropic agent design](https://www.anthropic.com/research/building-effective-agents) · [Claude Code memory](https://code.claude.com/docs/en/memory) | Compose simple workflows and scope persistent instructions | Limit repeated context and orchestration overhead | Tool-specific entry files can point at one portable contract. | Adapt. Keep one Markdown memory and a short adapter for each tool. |
| [Google ADK session and memory](https://adk.dev/sessions/) · [ADK memory implementation guide](https://adk.dev/sessions/memory/) | Separate conversation state from a searchable memory service | Persist relevant knowledge separately from local runtime state | Session registrations and Markdown records already serve distinct lifetimes. | Adapt. Preserve the separation and use local keyword retrieval at current scale. |
| [Google ADK parallel workflows](https://github.com/google/adk-docs/blob/main/docs/agents/workflow-agents/parallel-agents.md) | Independent branches, separate outputs and order-independent collection | Preserve parallel contributions and avoid timing dependencies | Independent revision paths preserve each writer's contribution. | Adapt. One publisher reviews candidates and changes START after validating the checkpoint. |
| [Gemini caching](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Caching.ipynb) · [Gemini File Search](https://github.com/google-gemini/cookbook/blob/main/quickstarts/File_Search.ipynb) | Reuse stable prompt content, filter retrieval, pair spans with source citations | Reduce repeated processing and verify grounding | Stable snapshot IDs and evidence locators can support local caching and grounding. | Adapt exact provenance and bounded reads. Defer provider cache integration because its lifetime and access are host concerns. |
| [LangGraph persistence](https://docs.langchain.com/oss/python/langgraph/persistence) · [Letta stateful agents](https://docs.letta.com/v1-sdk/concepts/stateful-agents) | Checkpoint execution state separately from cross-thread knowledge, or attach shared writable memory blocks | Recover state and share durable facts | Markdown revisions and saved selections already provide continuity and inspectable history. | Adapt the separation. Reject shared editable blocks as the canonical store because explicit selection and ancestry are product requirements. |
| [MCP resources, 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/server/resources) · [Git reference updates](https://git-scm.com/docs/git-update-ref) · [Diátaxis](https://diataxis.fr/) | Resource discovery, expected-parent checks, task-oriented docs | Expose durable context, detect stale writes, and guide users to the right material | Links identify resources, a publisher rechecks START, and guides point to one file contract. | Adopt the documentation pattern. Adapt the expected-parent principle to one publisher. Defer the MCP adapter until a deployment needs it. |

## C. Changes applied

| Files | Previous issue | Change and effect |
| --- | --- | --- |
| `docs/validator.md` | Full audit coupled a quick query to every record and link check. | `--lookup` validates selected checkpoint headers and exact returned revision paths and metadata. Title terms and kind select results, the limit bounds output, and an archive flag permits historical inspection. |
| `docs/validator.md` | A pending ID did not give the current comparison or path. | The audit returns candidate paths, kind, state, validation, parent IDs, selected base, and whether INDEX listed the candidate. Existing output fields remain supported. |
| `README.md`, `docs/readability.md`, `docs/operations.md`, `docs/architecture.md` and `docs/README.md` | The human reading guides concentrated on participants and handoff. | Added routes to evidence, prior revisions, dispositions, archived data and candidate review. |
| All portable `PROTOCOL.md` and `REFERENCE.md` copies, starter and current example `START.md` | Initial browsing required opening technical views before knowing their purpose. | Synced the reading procedure and used descriptive entry text and link labels. Existing record and checkpoint formats still apply. |
| `docs/validation.md`, `docs/validation-report.md` and `CHANGELOG.md` | Existing tests and documents covered older behavior. | Recorded the scope, results, and re-run instructions. The validator includes nine additional checks. |

[Lookup and audit commands](validator.md#look-up-selected-knowledge) · [Human reading workflow](readability.md)

## D. Architecture evaluation

| Dimension | A. Current Markdown with focused improvements | B. Markdown event ledger and generated views | C. Transactional local database with Markdown export |
| --- | --- | --- | --- |
| Simplicity and maintenance | Existing files and one pointer, optional reader | Extra replay and projection tooling | Database, schema and export tooling |
| Reliability and correctness | Exact selection and auditable ancestry, publication coordinated externally | A deterministic replay can detect inconsistent events, event and migration rules become critical | Transactions can commit data and pointer together, application invariants still need design |
| Retrieval and scale | Linear scan of current titles, direct evidence, growing full audit cost | Rebuild a richer derived index over the log, with replay and freshness costs | Indexed filtering and joins can serve large current sets |
| History | Existing immutable files and checkpoints | Event history must reproduce each prior published view | Revision history and evidence need explicit retention and versioned export |
| Multiple writers | Separate revisions, one publisher | Separate events, one ordering or reconciliation policy | Local transactions serialize conflicting writes, distributed operation needs a service or deployment-specific coordination |
| Human reading and portability | Direct Markdown plus readable routes | Generated views are portable when bundled and current | Markdown exports need generation and faithful source links |
| Security | Local host permissions and private Git exclusions | Same file trust and an added generated-artifact boundary | Additional database access, backup and export policies |
| Migration cost | Low, current checkpoints remain readable | High, rebuild and compare old selections, provenance and dispositions | Highest, import and round-trip every history and user rule |

**Selected option A.** It fixes demonstrated retrieval and navigation gaps while keeping existing evidence and publication history directly inspectable. The trade-offs are limited lexical recall, a linear selected-index scan and continued cooperative publication. Adopt a bigger architecture only when observed workloads justify its added operations and migration.

| Retrieval method | Strength and limit | Fit |
| --- | --- | --- |
| Title or text search | Cheap lexical precision on known terms. Synonyms and body-only details require a follow-up search. | Adopt title lookup and use selected-record text for a wider pass. |
| Metadata filters | Precise kind, retention and state selection. Metadata quality limits the result. | Adopt kind and archive filters, expose lifecycle fields. |
| Related links | Direct attribution and low reading cost. Missing links lower recall. | Adopt for evidence and related records, cross-check active selection. |
| Derived index | Fast cross-section retrieval when rebuilt correctly. Invalidation and versioning add work. | Reuse checkpoint INDEX. Defer an independent index. |
| Briefs and topics | Short orientation and browsing context. Granularity and editorial coverage vary. | Keep briefs. Defer a maintained topic hierarchy until real queries show the need. |
| Semantic and vector search | Can catch paraphrases, with model, ranking, privacy and maintenance costs. | Defer. Preserve exact selected revision and source filters in future experiments. |
| Hybrid retrieval | Can combine lexical precision with semantic recall. Requires a judged corpus and index governance. | Defer until the recall gain and operating costs can be measured. |

## E. Proposals awaiting evidence

| Priority | Proposal and benefit | Cost or risk | Decision |
| --- | --- | --- | --- |
| P1 | Stream a candidate inventory from filenames and parent metadata for very large archives. | Medium complexity. It must agree with full ancestry, dispositions and unlisted-instruction handling. | Prototype against a shared acceptance suite after measuring a real large memory. |
| P1 | Add host-specific locking or Git compare-and-swap publication for installations with competing publishers. | Medium to high deployment cost. Scope and recovery depend on host filesystem and coordination. | Keep one coordinated publisher for the tested use case. Establish competing-writer requirements first. |
| P2 | Add selected-record body search or a rebuildable lexical cache to recover body terms. | Low to medium complexity. Extra reads and duplicate descriptions can degrade context and freshness. | Test body-only and synonym queries on a larger judged corpus first. |
| P2 | Recognize semantically similar claims or prompt for evidence freshness review. | Medium complexity. Wrong merges can erase uncertainty and attribution. | Keep human review and ancestry. Measure missed or repeated claims before new state fields. |
| P3 | Compare a local transaction store, optional MCP adapter and semantic backends in a separate prototype. | High migration risk for a new source of truth, plus access, backup and release policy changes. | Require a migration proposal and replay checks before changing the canonical format. |

## F. Scenario results

The Windows Python 3.13.18 run passed **117 checks**, up from 108. The groups contributed 26 legacy checks, 1 initialization check, 23 instruction and migration checks, 34 view checks, 8 scoped lookup and recovery checks, and 25 package and setup checks. Mutation and multi-writer tests used disposable copies.

| Scenario | Method and expected result | Observed result |
| --- | --- | --- |
| 1. Knowledge sharing | Retrieve a published title-preservation finding and open its exact evidence from the index. | Selected confirmed finding and evidence available from files alone. |
| 2. Session continuity | Read a later Planner session and its explicit predecessor from the legacy fixture. | Identity and predecessor retained across two sessions. |
| 3. Multiple contributors | Create two competing revisions from different registered actors in parallel. | Both independent candidates survived with their own writers and common base. |
| 4. Contradiction | Query the published finding while the siblings propose opposing claims. | Selection stayed current, and the audit marked both siblings unverified and unlisted. |
| 5. Correction | Follow the corrected finding and its parent. | Current performer is Fixture Builder. The previous attribution remains available. |
| 6. Obsolete information | Search for the archived synchronization decision in the schema 1 fixture. | Default lookup excludes it. Explicit archive inspection returns its exact revision. |
| 7. Duplicate avoidance | Look up the sampled observation before opening a record for the same claim. | Lookup returns the existing ID for reuse. Semantic equivalence still requires review. |
| 8. Relevant retrieval | Ask six predefined questions about evidence, action, task, rules and a blocked input. | Five relevant results and one missed synonym. Precision was 5/5 and recall was 5/6 on this small corpus. |
| 9. Scale | Increase ancestry, selected rows, agent and session counts on copied fixtures. | The exact target stayed retrievable. Lookup reading stayed at 8 calls as the archive grew, and selected-index latency rose with index size. |
| 10. Publication coordination | Let two writers contribute and one prepared pointer select the validated checkpoint. | Candidates remained distinguishable and unpublished until a selection. This exercises one coordinated publisher. |
| 11. Interruption and recovery | Interrupt before replacing START, replace it atomically, remove and restore a selected file, and leave a draft. | Old selection stayed readable before the swap. A missing requested revision stopped lookup. Restoration succeeded. The draft failed the full audit and stayed out of the scoped result. |
| 12. Human inspection | Walk through the rendered link labels and verify evidence, history, blocked task, owner and next action. | The path and expected answers were present in the example. This was a scripted walkthrough. |

| Total revision files | Selected records | Lookup reads and median | Full audit reads and time |
| --- | --- | --- | --- |
| 9 | 7 | 8 reads, 4.71 ms | 86 reads, 107.43 ms |
| 109 | 7 | 8 reads, 4.97 ms | 286 reads, 791.29 ms |
| 1,009 | 7 | 8 reads, 7.62 ms | 2,086 reads, 8,170.60 ms |

The lookup measurement is the median of seven runs, and the full audit column gives one timed run per size. The counters track calls to the validator's Markdown reader, including repeated reads. They exclude directory entries and interpreter startup. The lookup read 14,927 bytes per trial of this fixed-size checkpoint. At 107 and 507 selected rows a synthetic index stress test measured lookup medians of 6.91 and 18.98 ms, with eight reads each. A separate pass used 22 registered participants and 43 sessions. Two independent roots returned their own distinct records for the same question. These workloads are synthetic and the figures are local measurements. Model token usage and independent model, platform and human behavior remain unmeasured. [Acceptance procedures](validation.md) · [Public fictional example](../examples/readable-handoff/SCENARIO.md)

## G. Roadmap

1. Run a blind, cross-session reader trial with a human and at least two file-capable agent tools. Record missed rules and candidates, evidence accuracy, files opened and time to answer.
2. Build a larger judged retrieval corpus with literal terms, synonyms, body-only evidence and related records. Compare selected-body search and a rebuildable lexical index before considering embeddings.
3. Profile candidate discovery on actual archives and define host coordination needs. Compare any new inventory or locking mechanism against the current failure and recovery scenarios.
4. Consider broader architecture changes after collecting migration inputs, explicit concurrency requirements and measured limits. Preserve record identities, exact provenance and historical choices in migration acceptance checks.
