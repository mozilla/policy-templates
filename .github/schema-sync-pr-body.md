Upstream `browser/components/enterprisepolicies/schemas/policies-schema.json`
has changed since the last cached copy at `.schema-watch/policies-schema.json`.

Review the diff for new, removed, or changed policies that may need
corresponding ADMX/ADML template work. Not every schema change requires
template updates — internal shape tweaks, reordering and description rewrites
can often be ignored.

Two things worth checking that a "new policy" scan alone will miss:

- **New sub-keys on an existing policy.** These need the same six-file
  treatment as a new top-level policy, but are easy to overlook in the diff.
- **New allowed values on an existing enum.** These need a new `<item>` in the
  ADMX enum and a matching string in all four ADMLs.

Also note this branch tracks **main** (Nightly). A policy appearing here is not
yet in a release build, and `x-compatibility` on a sub-key is often inherited
from its parent rather than being its own — check the `release` and `esr<N>`
branches before setting a `SUPPORTED_FF*` label.

Source: <https://raw.githubusercontent.com/mozilla-firefox/firefox/main/browser/components/enterprisepolicies/schemas/policies-schema.json>
