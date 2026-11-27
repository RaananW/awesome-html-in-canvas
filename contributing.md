# Contribution Guidelines

Thanks for helping to keep this list useful. Please read this page before you open a pull request.

## Disclosure

Maintained by Raanan Weber, who also maintains Underglass and an HTML-in-Canvas polyfill; entries are listed on their merits.

## What belongs here

- The entry must use HTML-in-Canvas or be about it: drawing live DOM into a canvas with `drawElementImage` or its WebGL and WebGPU counterparts. A project that only mentions canvas does not qualify.
- Rasterizers such as html2canvas or dom-to-image do not belong here, because they do not use the API.
- The project must have a README or page with real content and must not be archived, abandoned or empty.
- Demos should be notable, have source or an explanation, and not duplicate an entry that is already listed.
- Prefer a small number of strong entries over a complete index.

## Format

- Add the entry at the bottom of the fitting section, in the form `- [Name](url) - Description.`
- Descriptions are one sentence, start with a capital letter, end with a period, and are factual. Leave out marketing words and self-praise.
- Do not credit authors in the description, except to tell apart two projects that share a name.
- Use the canonical URL of the resource, with no tracking parameters and no URL shorteners.
- Every link must resolve. For GitHub repositories, check that the repository is not archived.
- Do not hard-wrap lines.

## How to submit

1. Fork the repository and edit `readme.md`.
2. Run `npx awesome-lint` and fix the reported problems.
3. Open one pull request per entry or per related group of entries, and say in it how the project uses HTML-in-Canvas.

Entries that stop working, are archived or no longer use the API are removed.
