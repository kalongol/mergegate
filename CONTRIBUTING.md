# Contributing to MergeGate

Thanks for helping maintainers breathe. MergeGate follows the house
rules of the Loophalt org: small, verifiable changes; no dependencies;
every behaviour proven by a fixture.

## Ground rules

1. **Zero dependencies.** `mergegate.py` is standard-library only and
   must stay that way. If a feature seems to need a package, it needs a
   different design.
2. **Every signal ships with fixtures.** A new or changed scoring signal
   must come with selftest fixtures showing it (a) fires on a slop PR and
   (b) stays silent on a clean, well-described PR. Unverifiable scoring
   changes will not be merged.
3. **Explainability is the product.** If a point can't be explained in
   one evidence sentence in the PR comment, it doesn't belong in the
   score.
4. **Run the suite before opening a PR:**
   `python3 -m unittest tests.selftest` — all tests must pass.
5. **AI contributions are welcome — with disclosure.** Say in your PR
   body what was AI-generated and what you verified yourself. (MergeGate
   eats its own cooking: this repo's policy is enforced by MergeGate.)

## Good first contributions

- New generic/boilerplate phrases observed in the wild (with a real-world
  example, anonymised).
- New test-file / source-file patterns for `is_test_file` / `is_source_file`.
- Duplicate-detection heuristics with fixture pairs.
- Documentation and translations of the scoring table.

## Development layout

```
mergegate.py          the whole tool (engine + GitHub shell + CLI)
tests/selftest.py     fixture-driven unittest suite (no network)
action.yml            the GitHub Action definition
examples/             sample .mergegate.yml and consumer workflow
docs/CONFIG.md        configuration reference
```
