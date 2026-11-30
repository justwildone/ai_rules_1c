---
description: "High-load performance impact — when a change touches data paths, assess scaling, propose and verify optimizations, and report unmeasured points."
alwaysApply: false
category: quality
---

# Performance impact on high-load bases

**When to load:** a full-cycle change that touches paths whose cost grows with data volume — posting (including extension posting mechanisms), queries, reports and DCS, batch/data processors, register metadata (dimensions, resources, indexes), locks and transactions. A change that only renames, documents or restyles gets a stated "no material impact" with the path considered.

The aim is to tell the user whether the change will slow a loaded base down and what to do about it — findings and fixes, not a generic checklist.

## What to assess

Read the actual code and queries:

- queries: full scans vs indexed access; conditions inside virtual-table parameters instead of `ГДЕ` after them; joins and cumulative self-joins; casts on indexed fields; result size and grouping; number of queries per posting and their place in the packet;
- BSL: loops over rows, per-row queries, repeated metadata/registry reads, object reads (`ПолучитьОбъект`) where a narrow query suffices;
- transaction and locks: what runs inside the posting transaction, how long locks are held, deadlock-prone order, tempdb/memory growth per concurrent operation;
- reports: full-register scans without filters, period predicates, grouping width, whether settings filters reach the query (`{ГДЕ ...}` extensions);
- data growth: what the cost scales with (register rows, open партии per item, document lines, concurrent postings) and how that behaves at high volume;
- extension specifics: interceptors that add queries to every posting, indexes the extension adds, borrowed metadata it changes.

## Estimate honestly

Name the assumption and the scale: rows, open партии, documents per day, concurrent postings. Give orders of magnitude, not false precision. A number without environment and data volume is not evidence. Without a load stand, say so and keep the estimate structural — never present it as measured.

## Proposals and fixes

For each confirmed finding give: path and line, effect at high volume, proposed change, expected effect, risk and how to verify (re-post comparison, timing, query validation, platform checks). Fix in-scope, low-risk, verifiable findings — the same rule as review findings (`verification-delivery.md → Soft gate C`) — and re-run the affected checks on the changed state. Leave out-of-scope or unverifiable optimization as a follow-up with the reason, never as a silent omission.

## Delivery

The delivery summary carries a **Performance impact** subsection: affected paths and scaling, findings ranked by expected effect, what was applied and verified, what remains (with why), measurements with data volume and environment, and unmeasured points marked as such. "No material impact" is reported with the path considered. Missing load testing is reported as unverified, not as a pass; it does not by itself block delivery.