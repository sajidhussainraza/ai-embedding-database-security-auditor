# Checks

## Tenant isolation not enforced

Key `tenant_isolation_enforced`, severity critical, weight 20. Cross-tenant retrieval leaks private documents. Fix: Enforce and test per-tenant vector isolation.

## Access control not applied

Key `access_control_applied`, severity critical, weight 18. Anyone with the API key reads every embedding. Fix: Apply least-privilege access per collection.

## Embedding inversion not assessed

Key `inversion_risk_assessed`, severity high, weight 14. Embeddings can be inverted back toward source text. Fix: Assess inversion risk for sensitive corpora.

## Poisoned vectors not checked

Key `poisoned_vectors_checked`, severity high, weight 12. Injected vectors steer retrieval and answers. Fix: Validate ingestion sources and vector provenance.

## Query logging not enabled

Key `query_logging_enabled`, severity high, weight 12. Exfiltration via search stays invisible. Fix: Log queries, users and returned document IDs.

## Vector backups not encrypted

Key `backups_encrypted`, severity medium, weight 10. Backups carry the same sensitive meaning. Fix: Encrypt backups and snapshots at rest.

## Deletion does not propagate

Key `deletion_propagates`, severity medium, weight 8. Deleted documents live on as embeddings. Fix: Verify deletion removes vectors and caches.

## No index owner named

Key `index_owner_named`, severity low, weight 6. Orphaned indexes outlive their data owners. Fix: Name an owner for every collection.
