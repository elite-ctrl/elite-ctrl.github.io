# Cache ship bundle — 20 December 2026 (transport only)

Transport for the verified cache ship set (`cache-meta.json`, `stocks.json`,
`tiers.json`, `filings/` — 3,076 issuers, 268,856 pairs, snapshot
20 December 2026 HKT, window 20231220–20261220). The GitHub connector pushes
UTF-8 text only, so the binary gzip ship set travels as `part-*.b64` chunks
of a tar.gz (sha256 224682d569f2e839334a27d1895c389dd1fb8ab2da5a14e1d7376341b1d82135).

Pushing `cache-ship/COMPLETE` triggers the one-off decode workflow, which
verifies the sha256, unpacks the ship set, removes issuer files dropped from
the new set (keeping the 3 listed-debt files 04508, 04596, 05834), removes
this directory and itself, and commits. Squash-merge so the transport chunks
stay out of main history.
