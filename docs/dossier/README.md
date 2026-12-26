# caw-oss source dossier

[Source revision](https://github.com/jumpstartscaling/caw-oss/commit/c051c7b0b823c6dd6ef250b14c32c0263caf0063) · GitHub ID 1289303899

This dossier describes the pinned source revision. Runtime behavior requires separate verification.

The [coverage ledger](coverage.json) maps 45 tracked paths at the checked commit. It contains 3 manifest or entry-point matches. Inventory groups describe file types. Behavioral review covers only the operations below.

- [Fetch page content by slug](https://github.com/jumpstartscaling/caw-oss/blob/c051c7b0b823c6dd6ef250b14c32c0263caf0063/server/db.js#L18-L18) — The server normalizes the requested slug before looking up the matching content record.

## Review path

Start with the [Harris Matrix](HARRIS.md). Follow the [subsystem traces](SUBSYSTEMS.md) for context and the [Atlas](atlas.json) for structured evidence. Check the pinned source before citing a line. Refresh the ledger and anchors together when updating the revision.

## Source review and commands

The [machine-readable review](atlas.json) records the same links and commands under `source_review`. The links below open the source directories at the reviewed commit.

- [Fetch page content by slug](https://github.com/jumpstartscaling/caw-oss/tree/c051c7b0b823c6dd6ef250b14c32c0263caf0063/server) · [line 18](https://github.com/jumpstartscaling/caw-oss/blob/c051c7b0b823c6dd6ef250b14c32c0263caf0063/server/db.js#L18-L18)

### Verification skills

Repository identification, Git tree reconciliation, Dossier verification, Exact-line source review, Harris evidence tracing. Run the following read-only checks from the repository root with the source revision available. Compare the tree with `960cc84201b61a2bb7d696f27176cae111efa39f` and the count with 45 tracked entries.

```sh
# Confirm the reviewed tree
git rev-parse c051c7b0b823c6dd6ef250b14c32c0263caf0063^{tree}
# Count tracked entries
git ls-tree -r -z --name-only c051c7b0b823c6dd6ef250b14c32c0263caf0063 | python3 -c "import sys; print(sys.stdin.buffer.read().count(bytes([0])))"
# Read fetch page content by slug
git show c051c7b0b823c6dd6ef250b14c32c0263caf0063:server/db.js | nl -ba | sed -n '16,20p'
# Check the dossier JSON
python3 -m json.tool docs/dossier/atlas.json >/dev/null && python3 -m json.tool docs/dossier/coverage.json >/dev/null
```
