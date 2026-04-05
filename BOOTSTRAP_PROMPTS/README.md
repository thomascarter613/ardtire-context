# BOOTSTRAP_PROMPTS

## Status

This directory is transitional compatibility material.

It is **not** the canonical home of the Ardtire prompt library.

## Canonical Prompt Library Location

The canonical standardized prompt library lives under:

- `../PROMPTS/`

Within that library:

- canonical active bootstrap prompts live under `../PROMPTS/BOOTSTRAP_PROMPTS/`
- legacy bootstrap and other legacy prompt artifacts live under `../PROMPTS/LEGACY_PROMPTS/`

## Authority Rule

Prompt-library ownership belongs to `PROMPTS/`, not to this top-level directory.

That means:

- new canonical prompt files must be created under `../PROMPTS/`
- legacy prompt preservation must happen under `../PROMPTS/LEGACY_PROMPTS/`
- this directory should not become a second active prompt-library tree

## Purpose of This Directory

This directory exists only to support migration and compatibility while the prompt-library structure is being normalized.

It may be used for one or more of the following:

- a README explaining the migration state
- temporary compatibility shims
- short pointers to canonical or legacy destinations

It should not be treated as a durable long-term source of truth.

## Canonical Destinations

### Active canonical bootstrap prompts

- `../PROMPTS/BOOTSTRAP_PROMPTS/00-NEW_CHAT_BOOTSTRAP.md`
- `../PROMPTS/BOOTSTRAP_PROMPTS/01-RESUME_ACTIVE_WORK.md`
- `../PROMPTS/BOOTSTRAP_PROMPTS/02-END_SESSION_STATE_CAPTURE.md`

### Legacy prompt archive

- `../PROMPTS/LEGACY_PROMPTS/`

## Maintenance Rule

Do not add new net-new prompt content here.

If a prompt is active and supported, place it in the appropriate canonical numbered family under `../PROMPTS/`.

If a prompt is retained only for historical continuity or migration compatibility, place it under `../PROMPTS/LEGACY_PROMPTS/`.

## Intended End State

The preferred end state is that this directory becomes either:

1. a minimal compatibility directory containing only this README, or
2. removable entirely once no workflows depend on it.

Until then, treat this directory as transitional only.