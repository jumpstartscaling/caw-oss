# caw-oss source dossier

[Source revision](https://github.com/jumpstartscaling/caw-oss/commit/c051c7b0b823c6dd6ef250b14c32c0263caf0063) · GitHub ID 1289303899

This dossier describes the pinned source revision. Runtime behavior requires separate verification.

The [coverage ledger](coverage.json) maps 45 tracked paths at the checked commit. It contains 3 manifest or entry-point matches. Inventory groups describe file types. Behavioral review covers only the operations below.

- [Fetch page content by slug](https://github.com/jumpstartscaling/caw-oss/blob/c051c7b0b823c6dd6ef250b14c32c0263caf0063/server/db.js#L18-L18) — The server normalizes the requested slug before looking up the matching content record.

## Review path

Start with the [Harris Matrix](HARRIS.md). Follow the [subsystem traces](SUBSYSTEMS.md) for context and the [Atlas](atlas.json) for structured evidence. Check the pinned source before citing a line. Refresh the ledger and anchors together when updating the revision.
