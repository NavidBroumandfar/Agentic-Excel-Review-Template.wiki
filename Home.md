# Agentic Excel Review Template

**A replacement is scheduled. Should the service ticket be closed?**

<picture>
  <source media="(max-width: 760px)" srcset="https://raw.githubusercontent.com/NavidBroumandfar/Agentic-Excel-Review-Template/bafb9686621f9e1cfee9b63874d643d8d3a24b00/docs/visuals/workflow-mobile.svg">
  <img width="100%" src="https://raw.githubusercontent.com/NavidBroumandfar/Agentic-Excel-Review-Template/bafb9686621f9e1cfee9b63874d643d8d3a24b00/docs/visuals/workflow.svg" alt="The read step preserves the input. The offline demo produces a CSV, while workbook writes use a separate backup path.">
</picture>

The [sample workbook generator](https://github.com/NavidBroumandfar/Agentic-Excel-Review-Template/blob/main/scripts/create_sample_workbook.py) creates five fictional records. Look at record 2. A customer received the wrong item and a replacement is scheduled for next week. The record is still open. Closing it would imply more than the comment establishes.

## Review one suggestion

1. Follow the [offline demo](https://github.com/NavidBroumandfar/Agentic-Excel-Review-Template/blob/main/README.md) with the synthetic workbook. The [demo runner](https://github.com/NavidBroumandfar/Agentic-Excel-Review-Template/blob/main/src/run_excel_review_demo.py) accepts `--n 5 --offline-demo`.
2. Find record 2 in `out/excel_review_demo.csv`. Compare its original comment, status and priority with `AI_SuggestedAction`, `AI_Confidence` and `AI_Rationale`.
3. Check whether the proposed action makes a claim about delivery. If it does, ask what evidence confirms that the replacement arrived.

Compare record 3. Its comment says a credit note was issued and the billing discrepancy was resolved. That gives the reviewer a different basis for accepting a closed status.

The offline suggestions are deterministic examples. This exercise checks the separation between source data and review advice. A reviewer still owns the decision.
