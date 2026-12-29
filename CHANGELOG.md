# alumna-mongo Changelog

## 2.1.0 - 2026-12-29

### Added

* **Underlying pool getter (`alumna_mongo/service.av`):** exposed read-only `pub get pool: mongo.Pool` on `Mongo` so applications can run custom counts, queries, or aggregations without opening a second connection pool.

### Changed

* Updated `alumna` dependency to `v0.5.0`.

## 2.0.0 - 2026-12-25

### Added

* **Complete Avant rewrite (`alumna_mongo.av`, `alumna_mongo/`):** thread-safe `const class MongoService` implementing `alumna.Service` for Alumna Backend in Avant (`>= v0.86.0`) backed by `avant-mongo` (`libmongoc2 2.2.2` + `libmongocrypt 1.17.0`) and pure-Avant `avant-bson`.
* **Direct pure-Avant BSON `Bytes` fast path (`alumna_mongo/bson_bridge.av`):** encodes records, `_id` ObjectId filters, update documents, find options, and transaction operations directly to BSON `Bytes` and decodes via zero-copy `BsonIter` without intermediate JSON serialization, including read support for external BSON types (`UUID`, `Decimal128`, `Regex`, `Timestamp`, `Code`, `Symbol`, `CodeWithScope`, `DbPointer`, `MinKey`, `MaxKey`, `Undefined`) and Extended JSON UUID parity.
* **Client-Side Field Level Encryption (FLE1, `alumna_mongo/encryption.av`):** opt-in local-KMS `MongoEncryption` supporting deterministic and random AES-256 encryption across `create`, `get`, `find` (including `$or`), `update`, `patch`, `patch_where`, and `patch_where_typed`, with automatic key-vault reuse/creation, strict 16-byte base64 key-ID validation, private master key encapsulation, and dotted-subpath plaintext-leak rejection.
* **Full query, index, transaction, GridFS, and Change Stream parity:** translates `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$in`, `$nin`, `$regex` (length-capped with `maxTimeMS`), `$exists`, `$contains`, `$or`, `$sort`, `$select`, `$skip`, `$limit`; supports single-string/object/array `$unset`; plans partial unique and compound schema indexes with collision-free naming; implements `MongoTx` (`insert_one`, `get`, `find`, `update`, `patch`, `remove`) with typed `TransientTransactionError` and `UnknownTransactionCommitResult` (excluding `MaxTimeMSExpired`) retries; adds GridFS `chunk_size_bytes`, `download_by_name(filename, revision:)`, `delete_by_name`, `rename`, and `rename_by_name`; adds Change Streams typed options (`resume_after_json`, `max_await_time_ms`, `full_document`) and `MongoChangeStream.next_event()`.
* **Security hardening:** wraps `Op.eq` `Hash` values in `{"$eq": ...}` to prevent NoSQL operator injection, enforces 128-level nesting depth caps and NUL/UTF-8 key validation across both BSON and Extended JSON codecs, redacts credentials in `sanitize_error`, validates `resume_after_json` and `max_await_time_ms` in `Mongo.watch`, and pins SHA-256 checksums for CI downloads.
* **Tests, benchmarks & 4-topology CI:** **100% Stmts / 100% Branch / 100% Funcs / 100% Lines** offline unit coverage across all 6 source files, **93% mutation score** (`305/327 killed`), live MongoDB 8 API suite across a 4-topology CI matrix (`standalone`, `replicaset`, `sharded`, `load-balanced`), and `bench/bench_alumna_mongo.av` (`3,636 ops/s` single-thread `get`, `1,470 ops/s` 50-doc `find50`, `19,417 ops/s` 8-thread `get`, `17.6 MiB` peak RSS).
