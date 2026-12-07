# JPFlow · What happens when the same file arrives twice?

A sender retries a shipment file because its first request timed out. The receiving system needs to recognize what it already saved. Silently ignoring every repeated ID could hide a change in shipment status.

**[Download the interactive demo](https://raw.githubusercontent.com/carcodez1/carcodez1/main/jpflow/demo.html)** · [Recorded run](run.txt) · [All six timings](results.csv)

Save the HTML file and open it locally. The three scenarios display recorded synthetic examples. No upload, database access or installation is required.

| File | What arrived | What remained in PostgreSQL |
| --- | --- | --- |
| First import | Packed, shipped, packed | Three distinct events |
| Same file again | All three unchanged | Three events, zero new rows |
| Conflicting update | E-102 now says cancelled instead of shipped, plus a new E-104 | Transaction rolled back. E-102 stays shipped and E-104 is absent. |

## How the decision works

Each source owns its event IDs. Matching keys and payloads count as duplicates. A changed account, topic or timestamp for an existing key rejects the entire file. This protects existing data and leaves a clear decision for an operator. A legitimate correction needs a separate, authorized process.

## What I measured

I ran the Java 21 and Spring Boot 4.2.0 importer against local PostgreSQL 16.15 on macOS arm64. Each trial started with an empty event table. I loaded 100,000 unique synthetic rows, replayed the identical file and checked the final row count. Timing covers parsing through commit, excluding JVM startup, application initialization and opening the file.

| Three paired trials | First load | Replay |
| --- | ---: | ---: |
| Median | 1,023 ms | 830 ms |
| Range | 987–1,066 ms | 737–864 ms |
| New rows per run | 100,000 | 0 |

Seven integration tests passed. They covered exact replay, equivalent timezone offsets, rollback after a conflict, conflicts within a file, an invalid final row, independent sources and two concurrent imports in reverse order.

These measurements describe a local batch workload. They do not establish customer savings, production throughput, end-to-end latency or delivery guarantees across other services. The implementation stays private. This page provides a recorded demonstration and reported results.

[PostgreSQL conflict handling](https://www.postgresql.org/docs/16/sql-insert.html) · [Transaction isolation](https://www.postgresql.org/docs/16/transaction-iso.html) · [Java time handling](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/time/OffsetDateTime.html)

[Jeffrey Plewak LLC](https://www.jeffreyplewak.com) · [Discuss a data integration problem](https://www.jeffreyplewak.com/contact)
