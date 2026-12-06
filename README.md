# track-record-hashes

SHA-256 fingerprints of the monthly records of my live systematic trading account on OKX,
live since 16 October 2026.

Each month I download the OKX exports (trading, order and funding history, account
statement) and a backup of the engine's own records, then publish their fingerprints here.
The commit date proves the files existed unchanged at that time.

To verify a file: `sha256sum <file>` (Linux/macOS) or
`Get-FileHash -Algorithm SHA256 <file>` (Windows), and compare with that month's list.
The files themselves are available on request; they contain personal account details.

The execution engine's code is private and available to reviewers on request.
Version trading live since 16 October 2026: tag `v1.0-live`,
commit `12bb4bbee6f79440801fc42fad0ef848495256fa`.
