# Legacy Prompt Archive

## Purpose

This directory is the archive location for older prompt files that predate the standardized numbered prompt library.

These files are kept here so that:

- old references do not disappear abruptly
- migration remains traceable
- earlier prompt wording can still be reviewed if needed
- the repository can separate legacy prompt history from the maintained prompt system

This directory is **not** the preferred place to pull prompts from going forward.

The maintained prompt library lives under:

```text
../
````

---

## Canonical Prompt Library

Use the standardized maintained prompt library under:

```text
PROMPTS/
```

That prompt library includes:

* `BOOTSTRAP_PROMPTS/`
* `OPERATING_PROMPTS/`
* `WORKFLOW_PROMPTS/`
* `TASK_PROMPTS/`
* `USER_SHORTCUT_PROMPTS/`

When choosing prompts for real workflow use, prefer the maintained numbered prompts there.

---

## Why These Files Are Legacy

These archived files represent an earlier prompt structure in which a smaller unnumbered prompt set lived in the older bootstrap location.

Examples include older files such as:

* `NEW_CHAT_BOOTSTRAP.md`
* `IMPLEMENTATION_MODE.md`
* `DOCS_MODE.md`
* `CONTEXT_COMPILATION_MODE.md`

Those files were useful during the earlier phase of the context-repo design, but they were superseded by the standardized prompt library because the newer system is:

* more structured
* easier to scale
* easier to index
* easier to maintain
* clearer about workflow category and intent

---

## How to Treat This Directory

Use this directory for:

* historical reference
* migration traceability
* comparing old vs new prompt wording
* preserving old filenames during transition

Do **not** treat this directory as the canonical active prompt source unless you intentionally decide to keep a specific legacy prompt active.

---

## Preferred Replacements

When possible, prefer these maintained prompt replacements:

* legacy new-chat prompt → `../BOOTSTRAP_PROMPTS/00-NEW_CHAT_BOOTSTRAP.md`
* legacy implementation prompt → `../OPERATING_PROMPTS/10-IMPLEMENTATION_MODE.md`
* legacy docs prompt → `../OPERATING_PROMPTS/11-DOCS_MODE.md`
* legacy context-compilation prompt → `../OPERATING_PROMPTS/12-CONTEXT_COMPILATION_MODE.md`

If you are unsure which modern prompt to use, start at:

```text
../index.md
```

---

## Future Cleanup Policy

This archive may remain indefinitely for historical clarity, or it may later be removed if:

* no tooling or workflow still depends on legacy filenames
* the migration is fully complete
* the standardized prompt library has been stable long enough
* there is no practical value left in retaining the older files

Until then, this directory serves as a safe migration buffer.

---

## Maintenance Notes

Update this file if:

* additional legacy prompts are archived here
* canonical replacements change
* the repository decides to retire the archive completely
* the migration policy changes materially

Keep this file short, clear, and migration-oriented.

```

## What changed from the earlier version

The key corrections were:

- all paths now point to `repos/context/...`
- the canonical prompt library is now under `repos/context/PROMPTS/...`
- the old unnumbered prompt files are treated as legacy under the old root-level `BOOTSTRAP_PROMPTS` area
- `PROMPTS/index.md` now acts as the front door to the standardized library
- `LEGACY_PROMPTS/README.md` provides a clean migration story