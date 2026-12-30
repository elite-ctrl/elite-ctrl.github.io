# Cache ship bundle — 30 December 2026 (transport only)

Transport for the verified cache ship set (`cache-meta.json`, `stocks.json`,
`tiers.json`, `filings/` — 3,080 issuers, 268,404 pairs, snapshot
30 December 2026 HKT, window 20231230–20261230). The GitHub connector pushes
UTF-8 text only, so the binary gzip ship set travels as `part-*.b64` chunks
of a tar.gz (sha256 f8650eeb55c5dd099e63285288dfb794944ad46fa26f6bd589021e810fc1eae6).

Pushing `cache-ship/COMPLETE` triggers the one-off decode workflow, which
verifies the sha256, unpacks the ship set, removes issuer files dropped from
the new set (keeping the 3 listed-debt files 04508, 04596, 05834), removes
this directory (staged with `git rm` so the deletion lands in the same
commit) and itself, and commits. Squash-merge so the transport chunks
stay out of main history.
