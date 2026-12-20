# Project instructions

## Start with requests

- Establish what a successful result looks like from concrete user requests.
  Include a similar request that should fall outside the skill. If the scope
  is unclear, confirm the examples before designing the workflow.
- Work through each example from scratch. Identify the decisions, repeated
  steps, and resources another agent would need. Build reusable resources
  first, then write the instructions that connect them.

## Make the skill easy to select

- Create or revise skills directly in `skills/<skill-name>/`. Match the
  directory to the name exactly. Use a short, descriptive name of at most
  64 lowercase letters, digits, and single separating hyphens. Prefer an
  action or a familiar tool or family prefix when it clarifies scope.
- Use only `name` and `description` in `SKILL.md` YAML frontmatter. Put
  what the skill does and when to use it in the description. Include
  specific tasks, inputs, or contexts that distinguish it from nearby
  skills. The body loads after selection.

## Write for another agent

- Use direct, imperative instructions. Assume the agent knows the basics.
  Keep only details that change a decision or improve the result. Prefer
  a short example when it teaches more than a rule.
- Match the detail to the cost of mistakes. Give principles when several
  approaches work, a pattern with adjustable inputs for repeatable tasks,
  and precise steps for fragile operations where order matters.
- Keep the core workflow and guidance for choosing between variants in
  `SKILL.md`. Aim for fewer than 500 lines. Move specialized details into
  `references/` before the body becomes hard to scan. Link each reference
  directly from `SKILL.md` and say when to read it. Add a contents list to
  references over 100 lines and search hints for very large files.
- Put reliable, repeatable operations in `scripts/` and files used in
  outputs or the UI in `assets/`. Include only what the skill uses.
  Remove scaffolding, unused examples, and duplicated guidance.
- Keep personal preferences, private infrastructure, and agent-specific
  requirements out of portable instructions unless essential to the task.
  Keep optional OpenAI UI metadata in `agents/openai.yaml` aligned with
  the skill. Use only supplied or approved icons and brand colors.

## Validate and iterate

- Check frontmatter, naming, links, and resource paths. Resolve icon paths
  from the skill directory. Run added or changed scripts on representative
  inputs and inspect their outputs.
- From the repository root, run `npx skills add ./skills --list` and check
  the returned names. This verifies discovery only.
- Test selection with realistic requests on both sides of the scope
  boundary without naming the skill. Then exercise the workflow and
  inspect the result against the user's goal.
- For complex skills or substantial revisions, run an independent test
  in a fresh context when available and authorized. Give the agent the
  task and original inputs. Withhold expected answers, suspected fixes,
  and earlier outputs. Use safe fixtures for actions with side effects.
- Fix observed failures in the instructions or resources. Repeat the
  failing case from clean inputs and try a new example to catch overfitting.
  Report what was tested and what remains unverified.

## Repository conventions

- Use uppercase Markdown filenames with a lowercase `.md` extension,
  such as `README.md`, `LICENSE.md`, and `SKILL.md`.
- Install, package, or publish a skill only when explicitly requested.

Adapted from the Skill Creator guidance in [OpenAI Skills](https://github.com/openai/skills/tree/49f948faa9258a0c61caceaf225e179651397431/skills/.system/skill-creator)
and [Codex](https://github.com/openai/codex/tree/ad29dc197acc3e38c27f01969b6826214825e188/codex-rs/skills/src/assets/samples/skill-creator).
