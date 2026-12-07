# Worked cases

Each case is a real pattern, generalized. Numbers are illustrative.

## 1. Evidence-only repair
A few evidence files were repaired in minutes. The data, the oracle, the comparator, and the scope were unchanged. The full comparison ran again anyway and took about five and a half hours, four of them on a comparison whose output was byte-identical to earlier runs.
Lesson: repair cost is not re-proof cost. The comparison boundary was clean, because it never read the repaired evidence.
Typical decision: `SCOPED_RUN` if the contract permits scoping, else `RUN_AS_REQUIRED` with a follow-up.

## 2. Parallel negative cases
Six workers each proved a different negative case against the same data and oracle. Each one repeated the same common validation, multiplying tens of millions of lookups. The inputs were shared. The computation was not.
The contract required a full checker receipt per negative case, so sharing the common result was not permitted without a contract change.
Lesson: data reuse is not computation reuse, and technically reusable is not contractually reusable.
Typical decision: `RUN_AS_REQUIRED` with a follow-up.

## 3. Post-processing rereads
After the main comparison ended, post-processing ran for almost ninety minutes. A handful of cases referenced about 77 GB of streams, and the code path read them about four times.
Lesson: check whether one proof is being re-verified in several passes.

## 4. Byte duplication
More than half of a 550 GB evidence archive was byte-identical by hash and size. The independent execution receipts, the separate provenance, and the distinction between expected and actual could not be merged.
Lesson: content deduplication is not execution deduplication.

## 5. Successful audit, failed ingestion
An independent audit passed with no major findings. The collection script could not parse its final output, so the result was not accepted as evidence.
Lesson: an audit pass is not an ingested result. Repair ingestion first. A later change to the audit target is a separate reason for a fresh audit.
Typical decision: `SCOPED_RUN` limited to the ingestion if the contract permits re-ingesting an intact result, else `RUN_AS_REQUIRED` with a follow-up. `RUN` if the audit target changed.

## 6. Corrected hypothesis
Setup for a batch of negative cases was suspected to take half a day. Observation showed setup took about one second because existing state was reused. The time went to repeated validation.
Lesson: optimize the measured bottleneck, not the dramatic hypothesis.
