# Plan: fix template block in answer.yml

**Status:** done (local file fixed and checked; not yet installed on the server, not committed)

## Goal

Make `data/questions/answer.yml` load the package's real template and stop calling the document a petition or an appeal.

## Context

- Running the interview fails with: `Unable to read content file ['Last Will.md'] after trying to find it at None`, block on line 4 of `answer.yml`.
- `answer.yml` is placeholder content from another project: `template: Last_Will`, `content file: Last Will.md`, and title/attachment names "Petition for Allowance of Appeal".
- The only template in the package is `data/templates/eviction_answer_tmpl.md`.
- Per `pyproject.toml`, the tool drafts an Answer to a Florida residential eviction complaint, with affirmative defenses, an optional counterclaim and an optional jury demand.

## Steps

1. [x] Point the template block at `eviction_answer_tmpl.md` under the name `eviction_answer`; reference it from the attachment.
2. [x] Replace the metadata title/short title and the attachment name/filename with eviction-answer wording.
3. [x] Verify: YAML parses, every `content file` exists in `data/templates/`, no "Last Will"/"Petition"/"Appeal" text remains. Save script and log under `.plans/evidence/fix-template-block/`.

## Results

- New names: metadata title `Florida Eviction Answer`, short title `Eviction Answer`, template `eviction_answer`, attachment `Answer to Eviction Complaint` / `Answer_to_Eviction_Complaint`.
- `.plans/evidence/fix-template-block/02-verify.log`: `blocks parsed: 3`, `content file 'eviction_answer_tmpl.md' exists=True`, placeholder wording `none`, `exit=0`.
- `01-verify.log` is a failed first run (`ModuleNotFoundError: No module named 'yaml'`; system Python has no PyYAML). The script now runs under `uv run --with pyyaml`.

## Open questions

- The template uses variables that no question in `answer.yml` defines (e.g. `defendant_first`, `eviction_reason`, `answer_title`, `include_counterclaim`). The interview will fail on the first undefined one until those questions are added. Where do they live (Playground?) — not in this repo.
  - Confirmed on the server after the fix: `There was a reference to a variable 'defendant_first' that could not be looked up in the question file`.
  - `.plans/evidence/fix-template-block/03-template-vars.log`: `undeclared names in template: 99`; `mentioned anywhere in answer.yml: 0 of 99`. Four of the 99 are docassemble functions (`comma_and_list`, `currency`, `current_context`, `format_date`), leaving 95 interview variables.

## Out of scope

- Writing the missing question blocks.
- Installing on the server.
