## 1.1.2 (unreleased)

- Fixed error with replication lag for MySQL 8.4+

## 1.1.1 (2026-10-27)

- Fixed connection leasing for ActiveRecordProxyAdapters 0.11.1

## 1.1.0 (2026-04-01)

- Dropped support for Ruby < 3.3 and Active Record < 7.2

## 1.0.0 (2025-09-23)

- Added support for ActiveRecordProxyAdapters
- Removed `default_to_primary` option (use `by_default` instead)
- Dropped support for Makara
- Dropped support for Ruby < 3.2 and Active Record < 7.1

## 0.5.0 (2024-06-24)

- Dropped support for Makara 0.4
- Dropped support for Ruby < 3.1 and Active Record < 6.1

## 0.4.0 (2022-12-28)

- Made `distribute_reads` method private to behave like `Kernel` methods
- Dropped support for Makara 0.3
- Dropped support for Ruby < 2.6 and Active Record < 5.2

## 0.3.5 (2022-01-30)

- Added support for Aurora Postgres 13 replication lag

## 0.3.4 (2021-08-22)

- Added support for Aurora Postgres replication lag

## 0.3.3 (2020-05-06)

- Fixed deprecation warning with MySQL

## 0.3.2 (2020-01-02)

- Added `eager_load` option
- Removed warning when relation is loaded

## 0.3.1 (2019-10-28)

- Added source location to logging

## 0.3.0 (2019-06-14)

- Use logger instead of stderr
- Handle `NULL` replication lag for MySQL
- Fixed replication lag check running on primary when replicas blacklisted

## 0.2.4 (2018-11-14)

- Added support for Aurora MySQL replication lag
- Added more logging

## 0.2.3 (2018-05-24)

- Added support for Makara 0.4

## 0.2.2 (2018-03-29)

- Added support for MySQL replication lag
- Added `replica` option

## 0.2.1 (2017-12-14)

- Fixed lag check for Postgres 10
- Added `replication_lag` method

## 0.2.0 (2017-10-02)

Breaking

- Jobs default to replica when `default_to_primary` is false

Other

- Replaced `default_to_primary` with `by_default`
- Fixed `max_lag` option
- Added `lag_failover` option
- Added `failover` option
- Added `lag_on` option
- Added `primary` option
- Added default options
- Improved lag query

## 0.1.2 (2017-09-20)

- Raise `ArgumentError` when missing block
- Improved lag query
- Warn if returning `ActiveRecord::Relation`

## 0.1.1 (2017-05-14)

- Added method for jobs

## 0.1.0 (2017-03-26)

- First release
