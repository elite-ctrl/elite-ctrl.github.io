# Cache ship bundle — 16 December 2026 (transport only, do not merge as-is)

This directory is transport for the verified cache ship set
(`cache-meta.json`, `stocks.json`, `tiers.json`, `filings/` — 3,074 issuers,
268,309 pairs, snapshot 16 December 2026 HKT, window 20231216–20261216).
The Muse GitHub connector pushes UTF-8 text only, so the binary gzip ship
set travels as `part-*.b64` chunks of a tar.gz
(sha256 3add7a8deee6e28f869c95826d26efe5a27cda835728a0b9c21111b30eea9db5).

One step remains before this PR is mergeable: the Muse GitHub App cannot
write `.github/workflows/` (403 Resource not accessible by integration).
Either grant the app workflows write permission, or copy
`cache-ship/decode-cache-ship.yml` to `.github/workflows/decode-cache-ship.yml`
on this branch. Then push `cache-ship/COMPLETE`; the workflow verifies the
sha256, unpacks the ship set, deletes the 8 dropped issuer files in
`deletions.txt`, removes this directory and itself, checks
3,077 filings files (3,074 new + 3 listed-debt files restored in #82 and
kept), and commits. After that commit the PR diff is only the ship set.
Squash-merge recommended so the transport chunks stay out of main history.
