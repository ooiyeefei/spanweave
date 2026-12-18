---
type: decision
source: auto-extraction
confidence: 1.0
reasoning: This approach allows the system to process only new bytes since the last successful run (Kafka consumer-offsets style), preventing re-extraction overlap and ensuring that decisions are not lost due to scrolling or repeated runs.
timestamp: 2026-05-28T14:01:06.435995+00:00
tags:
- architecture
- data_processing
- watermarking
---
The auto-capture pipeline will use a byte-offset watermark for delta processing, replacing the `--recent N` recency window as the primary mechanism.
