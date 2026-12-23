# Cache ship bundle — 23 December 2026 (transport only)

Transport for the verified cache ship set (`cache-meta.json`, `stocks.json`,
`tiers.json`, `filings/` — 3,080 issuers, 268,495 pairs, snapshot
23 December 2026 HKT, window 20231223–20261223). The GitHub connector pushes
UTF-8 text only, so the binary gzip ship set travels as `part-*.b64` chunks
of a tar.gz (sha256 38d4e37dc72e3135773b9b1d7103d8b99618cb8f102c3cc0cf39a6c6176e19cd).

Pushing `cache-ship/COMPLETE` triggers the one-off decode workflow, which
verifies the sha256, unpacks the ship set, removes issuer files dropped from
the new set (keeping the 3 listed-debt files 04508, 04596, 05834), removes
this directory and itself, and commits. Squash-merge so the transport chunks
stay out of main history.
