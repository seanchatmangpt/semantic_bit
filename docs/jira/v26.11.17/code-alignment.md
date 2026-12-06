# code-alignment — semantic_bit v26.11.17

Standing: PASS

## Identity
- Path: `/Users/sac/semantic_bit`
- Branch at generation: main
- HEAD: 77891cbafd2633355dd0b017dcddfb119a2770a3
- Tracked files: 379
- Tracked docs markdown: 3

## Build manifests (tracked at the commit above)
- `Cargo.toml`
- `Justfile`

## Top-level layout (tracked file counts)
- `.`: 6
- `book`: 348
- `docs`: 3
- `ontology`: 2
- `queries`: 1
- `src`: 18
- `templates`: 1

## Prior doc waves
- `docs/jira/v26.9.19`
- `docs/jira/v26.11.16`

## Falsifiers
- Any tracked path above absent at HEAD, or a count differing from `git ls-files`.
- HEAD sha not equal to or an ancestor of the live HEAD.

## Acceptance
```bash
python3 ~/zcode-cli/scripts/docs_v261117.py validate /Users/sac/semantic_bit
```
Expected: exit 0 and `PASS`.

## See Also
- `~/zcode-cli/scripts/docs_v261117.py`
