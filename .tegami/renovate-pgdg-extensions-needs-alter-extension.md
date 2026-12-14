---
packages:
  hippo-ext: patch
---

### Upgrade pgdg extensions (needs alter extension) (postgresql-18-cron, postgresql-18-hypopg, postgresql-18-partman, postgresql-18-pg-stat-kcache, postgresql-18-pgaudit, postgresql-18-pgvector and 1 more)

- pgvector 0.8.7 to 0.8.7 ([release notes](https://github.com/pgvector/pgvector/releases))
- pg_cron 1.6.8 to 1.6.8 ([release notes](https://github.com/citusdata/pg_cron/releases))
- pg_partman 5.5.0 to 5.5.1 ([release notes](https://github.com/pgpartman/pg_partman/releases))
- pgaudit 18.0 to 18.1 ([release notes](https://github.com/pgaudit/pgaudit/releases))
- pg_repack 1.5.3 to 1.5.3 ([release notes](https://github.com/reorg/pg_repack/releases))
- hypopg 1.4.5 to 1.4.6 ([release notes](https://github.com/HypoPG/hypopg/releases))
- pg_stat_kcache 2.3.2 to 2.3.2 ([release notes](https://github.com/powa-team/pg_stat_kcache/releases))

Once every member runs the new image, update the extensions on the leader in each database where they are installed:

```sql
ALTER EXTENSION pg_partman UPDATE;
ALTER EXTENSION pgaudit UPDATE;
ALTER EXTENSION hypopg UPDATE;
```

pg_partman's fixes to `partition_data_time()`, `partition_data_proc()`, `inherit_template_properties()` and `show_partition_info()`, and partition pruning with `uuid7_time_encoder()`, only apply after the update. The pgaudit and hypopg updates only record the new version.
