# Cache ship bundle — 27 December 2026 (transport only)

Transport for the verified cache ship set (`cache-meta.json`, `stocks.json`,
`tiers.json`, `filings/` — 3,082 issuers, 268,977 pairs, snapshot
27 December 2026 HKT, window 20231227–20261227). The GitHub connector pushes
UTF-8 text only, so the binary gzip ship set travels as `part-*.b64` chunks
of a tar.gz (sha256 75889b32e4070d411e7ddd6a64fcffceb00a7c42e0b0988818b40e32c9d1335a).

Pushing `cache-ship/COMPLETE` triggers the one-off decode workflow, which
verifies the sha256, unpacks the ship set, removes issuer files dropped from
the new set (keeping the 3 listed-debt files 04508, 04596, 05834), removes
this directory (staged with `git rm` so the deletion lands in the same
commit) and itself, and commits. Squash-merge so the transport chunks
stay out of main history.
