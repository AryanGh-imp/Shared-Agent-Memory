# Fictional evidence for a local note exporter

Everything in this example, including identities, times, requests and test results, is synthetic fixture data. It is not a report of real software work or a real user instruction.

## User brief

The fictional user wants a local project-note exporter. All project notes must remain offline; no external service may receive them. Architecture choices are delegated to the Fixture Planner. Mandatory export fields have not been specified.

## Coordination

The fictional controller designates the Planner's first session as publisher. It later explicitly hands that participant's local identity to the Planner's second session and transfers publication through the intermediate checkpoint. The Builder is a distinct agent, even though platform, model and conversation labels match.

## Design proposals

The initial accepted choice is Markdown-only export. The Planner proposes adding JSON; the Builder proposes a local HTML preview. The resumed Planner reconciles these by retaining Markdown as the canonical export, allowing an optional local HTML preview, and excluding JSON from current scope. This is a fixture decision under delegated authority, not a real product decision.

A cloud-sync proposal conflicts with the offline requirement. Its task candidate is rejected, and a separate rejected-decision record preserves that choice and reason.

## Test observation

At fictional time 2026-11-01T10:15:00Z, the Builder reports a local round-trip check on three sample notes. All three titles were preserved. The Planner's resumed session records this report. The Planner did not perform the test. This fixture does not establish behavior of real code.

## Unresolved question and hypothesis

The user has not specified mandatory note fields. Final schema work is blocked until those fields are supplied. A local HTML preview might make review easier, but no usability evaluation has been performed. Keep that claim a hypothesis.
