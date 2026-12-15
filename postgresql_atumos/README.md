# PostgreSQL 18.7 on AtumOS 26.04 LTS — PostgresBench Results

## Environment
- **OS:** AtumOS 26.04 LTS (`Linux 7.0.14-atumos`, x86_64)
- **Database:** Vanilla PostgreSQL 18.7 (official PGDG package)
- **DB Server Hardware:** Vultr Dedicated VX1 `vx1-g-8c-32g-480s` (8 Dedicated vCPUs AMD EPYC-Turin, 32 GB RAM, 480 GB Local NVMe, `ewr`)
- **Client Server:** Separate Vultr High-Performance VM (`vhp-2c-4gb`, Ubuntu 24.04, PostgreSQL 18.7 `pgbench`) in the same `ewr` region connected over private VPC (`10.1.96.0/20`)
- **Benchmark Harness:** Unmodified `ClickHouse/PostgresBench` `./run.sh` (`SCALE_FACTOR=6849`, `CLIENTS=256`, `THREADS=16`, `DURATION=600` x 3 runs, `QUERY_MODE=prepared`, `synchronous_commit=on`)
- **PostgreSQL config:** `shared_buffers=8GB`, `effective_cache_size=24GB`, `maintenance_work_mem=2GB`, `work_mem=16MB`, `max_connections=500`, `wal_buffers=64MB`, `max_wal_size=16GB`, `min_wal_size=4GB`, `checkpoint_completion_target=0.9`, `random_page_cost=1.1`, `effective_io_concurrency=200`, `synchronous_commit=on`

## Summary
- **Load time (`SCALE_FACTOR=6849`, 684.9M rows / 100 GiB DB):** `310.237 s`
- **Run #1:** `1,443.62 TPS` | avg `177.13 ms` | P95 `418.74 ms` | P99 `455.77 ms` | 0 failed
- **Run #2:** `1,389.15 TPS` | avg `184.25 ms` | P95 `447.66 ms` | P99 `486.42 ms` | 0 failed
- **Run #3:** `1,305.11 TPS` | avg `195.66 ms` | P95 `460.28 ms` | P99 `497.31 ms` | 0 failed
- **Storage footprint (`du` on `/var/lib/postgresql/18/main`):** `123,974,058,587` bytes (`115.5 GiB`) apparent -> `15 GiB` physical allocated blocks
