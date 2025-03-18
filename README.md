# DSPy Prompt Optimization

Uses DSPy to automatically optimize prompts for a sentiment classifier instead of hand-tuning them.

## Setup

```bash
pip install -r requirements.txt
export OPENAI_API_KEY=sk-...
jupyter lab
```

Open `optimize.ipynb`.

## What it does

1. Defines a `Signature` for sentiment classification, the input/output contract DSPy compiles into a prompt
2. Builds a zero-shot `dspy.Predict` module and scores it on a labeled dev set as a baseline
3. Runs `BootstrapFewShot` to automatically pick good few-shot examples from the training set
4. Adds `ChainOfThought` on top and scores again
5. Saves the compiled program as a JSON file so it can be versioned and reused

## Notes

- DSPy treats prompts as compiled artifacts rather than strings you edit by hand
- `BootstrapFewShot` samples the training set, runs predictions, and keeps the successful ones as demonstrations
- `ChainOfThought` adds a reasoning step before the final answer

## Not run

This needs a paid `OPENAI_API_KEY`, which isn't available in this environment, so it hasn't been executed end to end here. The notebook code has been reviewed and cleaned up but not verified against live API calls.
