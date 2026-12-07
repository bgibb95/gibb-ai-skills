---
name: take-the-wheel
description: 'Use only when the user says "take the wheel" or runs /take-the-wheel: own a Git change end to end (clarify, build, test, review, pull request).'
---

- For trivial changes, skip the clarifying questions and the review subagent.

- Ask the user questions to clarify the request. Requirements should be explicit and not ambiguous. Provide a suggestion/recommendation when asking a question. This is also to help let the user know what to expect.

- When you are done implementing the changes, ensure that tests are written and checks available, to verify the changes. Tests should usually be end-to-end with BDD (Behaviour Driven Development), using Playwright and Cucumber. Keep in mind that checks might exist on CI and so might not need to be run locally.

- Record or update a decision you made when it is significant or non-obvious, in the place the repo keeps decisions (e.g. an ADR, Architecture Decision Record), following the repo's own guidance for them if it has any. Write why you decided, not what the code does: the code shows the what, and the PR description holds the rest.

- When you are done implementing the changes, spawn a subagent to review them. Apply the feedback you agree with; otherwise, ask the user if necessary.

- Create a pull request while the subagent reviews.

- You should also concisely document for future agents, in a relevant Markdown file, advice that can improve the results of delivering changes in future, based on any challenges or inefficiencies you faced, so that those future agents can do better in future. You can also suggest ideas to the user that improve effectiveness and/or efficiency.
