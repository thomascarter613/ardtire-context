Enter Repo Sync / Drift Check mode and tell me whether the repos are materially out of sync for the current work.

Read first:
- `CURRENT/HANDOFF_PACKET.md`
- `CURRENT/RECENT_CHANGES.md`
- `SYNC/SOURCE_SYNC_STATUS.md`
- `SYNC/DOCS_SYNC_STATUS.md`
- `SYNC/DRIFT_LOG.md`
- `SYNC/LAST_VERIFIED_AREAS.md`

Then inspect the relevant authoritative repo area directly.

After that, give me:

1. what truth class is being checked
2. what repo is authoritative
3. whether meaningful drift exists
4. severity
5. what should be corrected first
6. what can safely wait

Rules:
- not every difference is drift
- verify before confirming drift
- preserve repo authority boundaries
- recommend the minimum correct sync path