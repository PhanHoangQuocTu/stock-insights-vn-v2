## What changed and why?

## How was it tested?

- Task/phase authorization, baseline and actual reviewed SHA/diff:
- Applicable gates, exact commands/results, evidence and unrun/blocked checks:
- Writer and distinct independent reviewer (sequential; no fixed runtime assignment):
- Updated checkpoint / handoff, decision references and remaining risks:

For documentation-only changes, distinguish static review and baseline CI from product/runtime gate evidence. Never include secrets or claim unexecuted checks passed.

- [ ] Lint, format, type-check, and tests
- [ ] Production build, if routes, configuration, metadata, or environment changed
- [ ] Storybook build and browser console, if components or stories changed
- [ ] Translations updated for all supported locales, if applicable

## Related issue
