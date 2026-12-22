# Factory run ledger

Coordinator-owned. Add a dispatch row when each worker returns, and keep the
findings table current at every triage. The final report and the PR's factory
section are built from this file. Use "not reported" when the harness gives no
token or time figures; never estimate them.

## Dispatches

For an interrupted dispatch, record the interruption and resume under the
same dispatch ID. Sum only measured active intervals. If an interval is
missing, mark the duration "not reported" and label any measured subtotal
with its exclusions. Exclude idle time between sessions. When a worker is
resumed for another round instead of started fresh, the harness may report
one running total; record it under the new dispatch marked "cumulative since
<first dispatch>", and start a fresh worker when per-round cost matters.

| Dispatch | Stage | Round | Model and effort | Tokens | Duration | Result | Findings worked |
| --- | --- | --- | --- | --- | --- | --- | --- |

**Totals:** none yet

Update the totals line with every row: tokens, duration, and the dispatches
they cover, for example "build-01 to review-02". Name what is left out, such
as planning and coordination when the harness gives no figure for them.

## Findings

One row per finding lineage. A recurrence or partial fix keeps the root ID
and lists the later IDs under "Seen as". Attempts count repair dispatches that
targeted the lineage; the cost is the sum of those dispatches and their
re-reviews.

| Root ID | Seen as | Blocking | Summary | Attempts | Approach per attempt | Cost | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
