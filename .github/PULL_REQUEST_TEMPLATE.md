## Summary

- describe the release automation or template change
- call out whether the change affects GitHub Actions, GitLab CI, issue templates, or scripts

## Validation

- [ ] `node --check github-release-automation/scripts/create-github-release.cjs`
- [ ] YAML templates parse successfully
- [ ] local dry run generated `github-release-manifest.json`
- [ ] local dry run generated `github-release-notes.md`

Remove lines that do not apply, but do not leave this section empty.

## Scope Notes

- artifact production changed:
- GitHub Release publication changed:
- release metadata changed:
- docs changed:

## Follow-up

- list any deliberate non-goals or deferred cleanup
