# project-curmudgeon

Can a model spot a bad assumption, explain why it matters and still get a laugh? The harder test is whether it knows when the idea is sound.

This is a hands-on project to learn how to fine-tune an open model at minimal cost. The learner runs the training and judges the results.

## First experiment

1. Define the voice with examples of justified disagreement, earned agreement and situations where humor would get in the way.
2. Reserve unseen prompts before building the training set. Run the original model and save its answers privately.
3. Train a small adapter. Record the model revision, dataset version, settings, runtime and cost.
4. Compare anonymous pairs of answers using the same prompts and generation settings. Score accuracy, usefulness, independent judgment and humor separately. Count gratuitous objections as failures.

## How we use [AI Success Patterns](https://aisuccesspatterns.com/)

- **Begin with the End in Mind** defines the behavior before choosing a model.
- **Avoid AI Slop** uses an interview to capture the voice in the owner's own words.
- **Test Adversarially** checks whether the model can resist pressure to agree and change its mind when evidence warrants it.
- **The Chat Is Not Your Memory** keeps decisions and next steps in a private handoff. Read it at the start of each session and update it at the end.

## Publication boundary

This repository holds public documentation and reusable code. Keep training data, evaluation prompts, interview notes, raw responses and run logs in a separate private workspace. Clear notebook outputs and inspect the staged diff before publishing. Ignore rules are a backup, not access control.

## Status

Project setup. No training runs or performance claims yet.
