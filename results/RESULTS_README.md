# Benchmark Results and Evidence

This folder is reserved for run-level result exports and screenshots. Keep each agent's first response and corrected response as separate evidence.

## Required record for every question

| Field | Description |
|---|---|
| Agent | Exact Genie agent name |
| Question ID | E01–E07, M01–M07, or H01–H07 |
| Prompt | Exact text submitted to Genie |
| First response | Full initial answer |
| Generated SQL | SQL shown by Genie, if available |
| Expected result | Reference KPI/result and definition |
| Actual result | Value or output returned |
| Classification | Correct / Incorrect / Partially Correct / Unverified |
| Correction | Whether a rerun was performed and why |
| Final response | Full corrected response, if any |
| Evidence | Screenshot/export path or reference |

## Suggested folder layout

```text
results/
├── Agent_1/
│   ├── Easy/
│   ├── Medium/
│   ├── Hard/
│   └── Semantic_Variants/
├── Agent_2/
│   ├── Easy/
│   ├── Medium/
│   ├── Hard/
│   └── Semantic_Variants/
└── Agent_3/
    ├── Easy/
    ├── Medium/
    ├── Hard/
    └── Semantic_Variants/
```

Do not create placeholder screenshots or imply that an evidence file exists when it has not been uploaded. Use question IDs in filenames, for example `A2_M05_First_Response.png` and `A2_M05_Corrected_Response.png`.

## Classification rules

- **Correct:** Correct result and required breakdown, with benchmark-compatible metric definition.
- **Incorrect:** Wrong KPI, value, entity, grain, join logic, date logic, or denominator.
- **Partially Correct:** Some values are correct but the answer omits requested scope or contains a material narrative error.
- **Unverified:** Insufficient source evidence to classify confidently.

The same standards must be applied to all three agents.
