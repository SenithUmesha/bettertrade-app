# Maintenance engineering — December 2026

This checkpoint describes the 2.21.28 release candidate, not a published mobile release. The production implementation and detailed operational evidence remain private.

The work separates efficient journal pages from the complete history required by analytics, reports, export and duplicate detection. Equivalent in-flight history work is shared. A page does not establish completeness, and unavailable evidence remains a recoverable error.

Synthetic host tests cover 0, 100, 1,000, 5,000 and 10,000 records, including open and closed trades, imported records, pending reviews, incomplete monetary evidence and screenshot references. At 10,000 records, the previous replacement path produced 20,000 local record events for one changed trade: deletion plus reinsertion. Reconciliation persists one changed record; identical snapshots produce no trade-record writes. Full comparisons still scan the authoritative history. This result does not establish a device latency percentage, a Firestore bill reduction or a cloud cost forecast.

Account ownership is captured before asynchronous work, and delayed results are fenced against account transitions and cache deletion. Regression coverage includes delayed authenticated requests, statistics ownership, deletion boundaries, duplicate journal rows and interrupted persistence.

Screenshot thumbnails request decoding at their displayed physical width while full-screen viewers keep their original-resolution path. Gallery and weekly-report sources use complete authorized history rather than the journal's first page. Narrow analytics subscriptions avoid recomputing for search and loading state alone.

The release preserves financial calculations, existing user data, plan boundaries and trusted server-side enforcement. It does not introduce a new analytics vendor or a server protocol migration. Native-device performance, real terminal delivery, purchase/restore behavior, consent traffic and final release acceptance must be verified separately. No unmeasured startup, memory or analytics percentage is claimed.
