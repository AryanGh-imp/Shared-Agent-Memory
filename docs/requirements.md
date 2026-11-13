# Requirements and acceptance coverage

This table defines the public acceptance contract for the portable kit. Private project briefs and development conversations are not distributed.

| ID | Requirement | Implementation | Acceptance evidence |
| --- | --- | --- | --- |
| R01 | Resume without full conversation history | Brief, exact revision index, supported next actions | Conversation-free handoff fixture and live-memory reading check |
| R02 | Preserve goals, context, user requirements and preferences | `context`, `requirement`, and `preference` records; pinned brief sections | Starter templates and live user-requirements records |
| R03 | Distinguish verified facts, unverified findings, and hypotheses | Finding state plus independent validation | Confirmed and hypothesis example records |
| R04 | Track accepted, rejected, and replaced decisions | Decision states, revision parents, selected index | Example decision changes and explicit rejected decision |
| R05 | Track actions, completed work, uncertainties and remaining work | Action, question, and task records with evidence | Handoff questions and task lifecycle checks |
| R06 | Update without unnecessary loss of history | Immutable full revisions and checkpoints | Parent graph, retention, and history checks |
| R07 | Record source, writer, time, validation and change reason | Required metadata and evidence/attribution table | Schema, identity and evidence checks |
| R08 | Avoid attributing one actor's work to another | Separate writer/session from originator/performer | Example where a publisher records another agent's result |
| R09 | Distinguish agents on the same model, platform or conversation | Independent local agent and session IDs | Two fictional agents with identical external descriptors |
| R10 | Allow one agent across sessions without inventing continuity | Explicit continuity basis; separate session files | Resumed example session and missing-continuity procedure |
| R11 | Never invent inaccessible identity or time data | Literal `unknown`; provenance for external metadata | Unknown model version, conversation and time scenarios |
| R12 | All memory and instruction output is Markdown | `.md` files with headings, tables and relative links | Repository extension scan and portable-copy audit |
| R13 | Remain independent of vendors, APIs, databases and chats | Self-contained copied protocol and forms | Fresh-copy initialization and no-runtime review |
| R14 | Enable human-readable setup and maintenance | Quickstart, templates, worked example, operations | Setup walkthrough and link checks |
| R15 | Default to English and support a selected language | `language` setting; stable schema values | English artifacts and Persian-prose fixture check |
| R16 | Adapt to context, capability, time and cost constraints | Three detail modes, staged retrieval, declared unknown budgets | Brief word counts and compact handoff assertions |
| R17 | Avoid needless duplication and repeated work | Evidence locators, full concise records, archived index, action search | History excluded from initial read; completed-work lookup |
| R18 | Make recent changes, ownership and pending work visible | Brief change/handoff section, checkpoint parent, pending table | Current versus prior checkpoint comparison |
| R19 | Handle concurrent updates and interruptions reliably | Fresh candidate paths, one publisher, base recheck, conflict review | Fork, stale-base, partial-write and torn-pointer rejection scenarios |
| R20 | Explain architecture choices and test agent instructions | Decision document, portable protocol, acceptance scenarios | Published validation report with explicit testing limits |
| R21 | Capture explicit instructions throughout work, not only at setup | Instruction revisions, scoped RULES view, per-message capture and pre-action checks | Issue, amend, revoke, conflict, and late-arrival tests |
| R22 | Keep development context out of publication | Ignore rules, explicit staging, public-only docs and synthetic examples | Staged-tree and full-history review |

| R23 | Identify participants and responsibilities at a glance | Readable registration paths, DIRECTORY, introductory prose | Filename, identity collision, role and recorded-activity mutation checks |
| R24 | Show work, ownership, changes and blockers without inventing live presence | OVERVIEW derived from selected records and parent checkpoint | Owner, omitted work/change rows, pending review and snapshot semantics checks |
| R25 | Support an evolving initial public release | Product 0.1.0, independent schema 3, explicit legacy migration | Fresh schema 3 bootstrap and schema 1 to 2 to 3 history preservation |

| R23 | Identify participants and responsibilities at a glance | Readable registration paths, DIRECTORY, introductory prose | Filename, identity collision, role and recorded-activity mutation checks |
| R24 | Show work, ownership, changes and blockers without inventing live presence | OVERVIEW derived from selected records and parent checkpoint | Owner, omitted work/change rows, pending review and snapshot semantics checks |
| R25 | Support an evolving initial public release | Product 0.1.0, independent schema 3, explicit legacy migration | Fresh schema 3 bootstrap and schema 1 to 2 to 3 history preservation |

| R23 | Identify participants and responsibilities at a glance | Readable registration paths, DIRECTORY, introductory prose | Filename, identity collision, role and recorded-activity mutation checks |
| R24 | Show work, ownership, changes and blockers without inventing live presence | OVERVIEW derived from selected records and parent checkpoint | Owner, omitted work/change rows, pending review and snapshot semantics checks |
| R25 | Support an evolving initial public release | Product 0.1.0, independent schema 3, explicit legacy migration | Fresh schema 3 bootstrap and schema 1 to 2 to 3 history preservation |

| R23 | Identify participants and responsibilities at a glance | Readable registration paths, DIRECTORY, introductory prose | Filename, identity collision, role and recorded-activity mutation checks |
| R24 | Show work, ownership, changes and blockers without inventing live presence | OVERVIEW derived from selected records and parent checkpoint | Owner, omitted work/change rows, pending review and snapshot semantics checks |
| R25 | Support an evolving initial public release | Product 0.1.0, independent schema 3, explicit legacy migration | Fresh schema 3 bootstrap and schema 1 to 2 to 3 history preservation |

| R23 | Identify participants and responsibilities at a glance | Readable registration paths, DIRECTORY, introductory prose | Filename, identity collision, role and recorded-activity mutation checks |
| R24 | Show work, ownership, changes and blockers without inventing live presence | OVERVIEW derived from selected records and parent checkpoint | Owner, omitted work/change rows, pending review and snapshot semantics checks |
| R25 | Support an evolving initial public release | Product 0.1.0, independent schema 3, explicit legacy migration | Fresh schema 3 bootstrap and schema 1 to 2 to 3 history preservation |

“Acceptance evidence” describes what should be checked. Actual results and remaining limits are recorded separately in the [validation report](validation-report.md).
