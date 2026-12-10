# Cross-Platform Benchmark Results

This branch records automated cross-platform `TestE2EMicroBench` latency and host CPU utilization results.

## Latest Summary by Platform and Backend

| Target | Backend | Commit | `host_new` | `getpid` | `open_close` | `pipe_pingpong` | `futex_pingpong` | `fork_wait` | `fork_exec_true` | `shm_sparse_idle` |
| :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `linux/amd64` | `systrap` | `86ac3bae` | 1.01 ms | 2.9 us (103%) | 8.8 us (113%) | 13.8 us (118%) | 4.3 us (107%) | 2.64 ms (173%) | 413.6 us (126%) | 0.2% CPU |
| `linux/arm64` | `systrap` | `86ac3bae` | 2.13 ms | 3.3 us (101%) | 11.0 us (111%) | 16.5 us (114%) | 5.2 us (105%) | 2.04 ms (179%) | 745.4 us (117%) | 0.3% CPU |
| `windows/amd64` | `systrap` | `86ac3bae` | 53.08 ms | 520 ns (93%) | 3.6 us (108%) | 47.6 us (117%) | 41.8 us (116%) | 8.20 ms (121%) | 5.35 ms (74%) | 1.6% CPU |
| `windows/amd64` | `whpx` | `86ac3bae` | 17.97 ms | 11.7 us (104%) | 28.0 us (122%) | 80.1 us (144%) | 68.8 us (147%) | 1.10 ms (219%) | 1.19 ms (121%) | 0.0% CPU |
| `windows/arm64` | `systrap` | `86ac3bae` | 144.68 ms | 965 ns (86%) | 5.4 us (114%) | 32.1 us (117%) | 27.2 us (99%) | 20.06 ms (40%) | 19.93 ms (23%) | 0.8% CPU |

## Historical Trend (Last 10 Runs per Target)

### `linux/amd64` (`systrap`)

| Timestamp (UTC) | Commit | `getpid` | `pipe_pingpong` | `futex_pingpong` | `fork_wait` | `fork_exec_true` | `shm_sparse_idle` | Failures |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `2026-12-10T10:28:11Z` | `86ac3bae` | 2.9 us (103%) | 13.8 us (118%) | 4.3 us (107%) | 2.64 ms (173%) | 413.6 us (126%) | 0.2% CPU | 0 |

### `linux/arm64` (`systrap`)

| Timestamp (UTC) | Commit | `getpid` | `pipe_pingpong` | `futex_pingpong` | `fork_wait` | `fork_exec_true` | `shm_sparse_idle` | Failures |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `2026-12-10T10:28:11Z` | `86ac3bae` | 3.3 us (101%) | 16.5 us (114%) | 5.2 us (105%) | 2.04 ms (179%) | 745.4 us (117%) | 0.3% CPU | 0 |

### `windows/amd64` (`systrap`)

| Timestamp (UTC) | Commit | `getpid` | `pipe_pingpong` | `futex_pingpong` | `fork_wait` | `fork_exec_true` | `shm_sparse_idle` | Failures |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `2026-12-10T10:28:11Z` | `86ac3bae` | 520 ns (93%) | 47.6 us (117%) | 41.8 us (116%) | 8.20 ms (121%) | 5.35 ms (74%) | 1.6% CPU | 0 |

### `windows/amd64` (`whpx`)

| Timestamp (UTC) | Commit | `getpid` | `pipe_pingpong` | `futex_pingpong` | `fork_wait` | `fork_exec_true` | `shm_sparse_idle` | Failures |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `2026-12-10T10:28:11Z` | `86ac3bae` | 11.7 us (104%) | 80.1 us (144%) | 68.8 us (147%) | 1.10 ms (219%) | 1.19 ms (121%) | 0.0% CPU | 0 |

### `windows/arm64` (`systrap`)

| Timestamp (UTC) | Commit | `getpid` | `pipe_pingpong` | `futex_pingpong` | `fork_wait` | `fork_exec_true` | `shm_sparse_idle` | Failures |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `2026-12-10T10:28:11Z` | `86ac3bae` | 965 ns (86%) | 32.1 us (117%) | 27.2 us (99%) | 20.06 ms (40%) | 19.93 ms (23%) | 0.8% CPU | 0 |

