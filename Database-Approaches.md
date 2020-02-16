# Database Information

## LSM-based key-value stores
### RocksDB
RocksDB uses LSM-tree and is widely adopted by many databases are storage engine.

1. [Official site](https://rocksdb.org)
2. [Official Github repository](https://github.com/facebook/rocksdb)
3. [Titan plugin to use WiscKey for RocksDB](https://github.com/tikv/titan)
4. [Titan plugin design and implementation](https://pingcap.com/blog/titan-storage-engine-design-and-implementation)
5. [Rust wrapper for RocksDB](https://github.com/rust-rocksdb/rust-rocksdb)
### WiscKey
**WiscKey** is a persistent LSM-tree-based key-value store, optimized for SSD storages.
Claims to be faster than LevelDB and RocksDB.
[WiscKey: Separating Keys from Values in SSD-Conscious Storage](https://www.usenix.org/system/files/conference/fast16/fast16-papers-lu.pdf)
### HaloDB
1. [HaloDB Source Code](https://github.com/yahoo/HaloDB)
2. [Introducing HaloDB](https://yahoodevelopers.tumblr.com/post/178250134648/introducing-halodb-a-fast-embedded-key-value)

## Embedded key-value stores
### libmdbx
libmdbx is a embeddable key-value ACID database without WAL.

1. [libmdbx source code](https://github.com/leo-yuriev/libmdbx)

### Sophia
Sophia is a transactional MVCC key-value/row storage library.

1. [Sophia source code](https://github.com/pmwkaa/sophia)

## Distributed consensus algorithms
### Raft

1. [The Raft Consensus Algorithm](https://raft.github.io/)
2.  [Stackoverflow: Raft vs MongoDB Primary Election](https://stackoverflow.com/questions/21018090/raft-vs-mongodb-primary-election)

## Useful links
1. [TiKV Deep Dive](https://tikv.org/deep-dive/introduction)
2. [How TiKV reads and writes](https://tikv.org/blog/how-tikv-reads-writes)
3. [MongoDB: Replica Set Election Algorithm](https://docs.mongodb.com/manual/core/replica-set-elections)
4. [MongoDB: Replica States](https://docs.mongodb.com/manual/reference/replica-states)
5. [YugaByte: Document Data Modeling with the JSON Data Type](https://blog.yugabyte.com/yugabyte-db-1-1-new-feature-document-data-modeling-with-json-data-type)
6. [Comparison of YugaByte and MongoDB](https://docs.yugabyte.com/latest/comparisons/mongodb)
7. [YugaByte: Introducing YSQL](https://blog.yugabyte.com/introducing-ysql-a-postgresql-compatible-distributed-sql-api-for-yugabyte-db)
8. [YugaByte: Mapping YugaByte DB Concepts to PostgreSQL and MongoDB](https://blog.yugabyte.com/mapping-yugabyte-db-concepts-to-postgresql-and-mongodb)
9. [Yugabyte: Comparing Distributed SQL Performance](https://blog.yugabyte.com/comparing-distributed-sql-performance-yugabyte-db-vs-amazon-aurora-postgresql-vs-cockroachdb)
10: [Yugabyte: Testing PostgreSQL Compatibility in Yugabyte](https://dzone.com/articles/testing-postgresql-compatibility-in-yugabyte-db-20)
11. [YugaByte: The Distributed SQL Blog](https://medium.com/yugabyte)
12. [JESPEN: YugaByte DB 1.1.9](https://jepsen.io/analyses/yugabyte-db-1.1.9)
13. [Raft: Building a Large-Scale Distributed Storage System Based on Raft](https://dzone.com/articles/building-a-large-scale-distributed-storage-system)

## Books
1. [Database Internals](https://www.databass.dev)

