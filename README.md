Welcome to the notebook.

This notebook is a competition package for a Bengali hallucination-detection challenge. Its job is to take a prompt and candidate response, decide whether the answer is faithful or hallucinated, and do so in a way that can still run offline inside the competition kernel limits.

Current status: **private leaderboard rank 24, private score 0.917**.

What the notebook does, in order:

- Sets up the runtime and checks which local models, datasets, and wheels are available.
- Normalizes Bengali text and applies deterministic rules for exact matches, numeric conflicts, and other high-confidence cases.
- Uses public lookup banks and retrieval layers where they help recover clear verdicts without unnecessary model calls.
- Falls back to prompt-based equivalence and judge passes when the earlier layers abstain.
- Switches to a smaller fine-tuned judge when the row count indicates that the larger recipe would exceed the time budget.
- Writes the final `submission.csv` in the required `id,label` format.

The design is intentionally practical. Reliable deterministic checks are used first, retrieval is used where it provides grounded evidence, and model-based decisions are reserved for the ambiguous cases. The notebook is organized to stay within the offline runtime constraints while still reproducing the Phase 1 submission behavior.

For a reviewer, the fastest way to read it is to follow the markdown cells as a walkthrough of the stack, then inspect the code cells in order to see how the layers are combined into the final submission.
