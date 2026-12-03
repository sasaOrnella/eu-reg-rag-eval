# gdpr-04 candidate archive

The project owner approved v6 for archiving after independent content review on 2026-12-03. The canonical candidate file is `outputs/v6/gdpr-04_v6_questions.csv` (Q175–Q192). All 18 rows retain `author:ai` and `human_review:pending`.

The 34 original payload files from all six version ZIPs are preserved byte for byte. The v1–v3 ZIPs were recovered from the local Trash by reading them in place. Their CSV and prompt hashes match the later revision history. All six versions match their own declared input and output hashes. The ZIP containers and OS sidecars are outside this archive. See `SHA256SUMS.txt` and `review/verification.json` for the payload and source ZIP hashes.

The project v3.1 validator ran with all three preceding GDPR batches. The separate exact-quota check confirmed all 18 IDs, 13 joint cells, High 8 / Low 7 / N/A 3, and 23 uniquely located verbatim evidence passages. Only the Q180 question field changes from v5. It compares the factors in Articles 24(1) and 25(1), with lexical overlap 0.375. The CSV reader accepts quoted source line breaks in gold evidence as required by R-F1 and R-E3. No candidate bytes were normalized.

The batch uses 18 evidence units across 20 question-unit uses. Six units enter the historical ID set, which rises from 182 to 188. The updated ledger retains 126 permanent exclusions, 17 saturated new Test units and 45 once-used new Test units. GDPR has 29 Article uses and 306 Recital uses remaining. The original question bank, frozen quotas and statistical configuration were outside the archive change, and no Test retrieval or scoring was run.

Project tests passed 105/105. The archived validation has no effect on the pending human review tags.
