# MergeGate configuration reference

MergeGate reads `.mergegate.yml` from the root of the repository being
triaged. Every key is optional. The parser accepts a small YAML subset:
top-level keys, one level of nesting, scalar values, and `- item` lists.
A `#` after whitespace, outside quotes, starts a comment that runs to the end of the line, so `warn: 35  # medium from here` reads as 35.

```yaml
thresholds:
  warn: 35
  fail: 60
labels:
  enabled: true
ai_disclosure:
  required: true
  label: ai-generated
disabled_signals:
  - no_linked_issue
weights:
  no_tests: 25
```

## `thresholds`

| Key | Default | Meaning |
|---|---|---|
| `warn` | `35` | Score ≥ warn → band at least *medium*; the MergeGate check concludes `neutral` instead of `success`. |
| `fail` | *(unset)* | Score ≥ fail → check concludes `failure`. Also: when `fail` is set, a missing required AI disclosure fails the check. Leave unset to never fail PRs automatically. |

## `labels`

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `true` | Apply suggested `mergegate:*` labels in Action mode. Set `false` for comment-and-check-only operation. |

Suggested labels: `mergegate:slop-high` (band = high),
`mergegate:needs-tests` (`no_tests` signal fired),
`mergegate:duplicate-suspect` (a duplicate pair involves this PR),
`mergegate:needs-ai-disclosure` (disclosure required but missing).

## `ai_disclosure`

| Key | Default | Meaning |
|---|---|---|
| `required` | `false` | Enforce the repo's AI-contribution policy. |
| `label` | `ai-generated` | Label that counts as disclosure. A PR also passes with disclosure text in the body: an "AI Disclosure" section, a checked AI checkbox (`- [x] … AI …`), or a "generated with Claude/ChatGPT/Copilot" style statement. |

## `disabled_signals`

List of signal names to switch off entirely. Disabled signals render as
"disabled in config" in the breakdown and contribute 0 points. Signal
names: `huge_diff_thin_description`, `no_tests`, `generic_description`,
`first_time_huge_pr`, `generic_commits`, `no_linked_issue`,
`no_verification_section`.

## `weights`

Per-signal weight overrides. Defaults sum to 100; an override changes
only the named signal's maximum (the score is still clamped to 0–100).
Raising `no_tests` to 25 makes test-less PRs dominate the score; lowering
`generic_description` softens the boilerplate penalty.
