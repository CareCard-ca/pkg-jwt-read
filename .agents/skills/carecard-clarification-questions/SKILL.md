---
name: carecard-clarification-questions
description: Explain a decision and give a concrete example before asking the user any clarification, preference, approval or follow-up question.
---

# Asking the user a question

Always give the user enough information to make the decision. Apply this to
questions in chat, multiple-choice prompts and approval tools. Keep the
explanation, example and question together so the prompt makes sense on its own.

- State what you verified, what is uncertain and why the answer affects the work.
  Define any technical term the reader needs.
- Describe each viable option and its practical effect. Give a concrete example
  that shows how the outcome changes. Identify hypothetical numbers or situations
  as examples.
- Recommend the option that best fits the user's goal and explain why. If only
  one action is possible, explain what it enables and what happens if it is deferred.
- Ask the specific question last. Check the workspace and earlier decisions first
  so the user can spend their time on choices that still need their judgment.

## Example

> The report is for staffing intake. We record both the date a request arrives
> and the date a reviewer decides it. Suppose a request arrives on May 31 and
> is approved on June 2. Grouping by arrival counts it in May. Grouping by
> decision counts it in June. I recommend arrival date because it shows when
> work reached the team. Which date should determine the reporting month?

## Existing repository isolation contract

Non-negotiable repository isolation rule: Every repository must run its Husky
hooks and tests using only files, code, fixtures, dependencies, and services
contained within that repository. Tests and Husky scripts must not import,
require, read, execute, or otherwise depend on sibling repositories or paths
outside the repository root. app-e2e-tests is the only exception because
cross-repository end-to-end testing is its explicit responsibility.

Also apply [$carecard-workspace-standards](../carecard-workspace-standards/SKILL.md)
for the mandatory TDD and code organization rules.
