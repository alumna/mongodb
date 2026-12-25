# alumna-mongo Changelog

## 2.0.0 - 2026-12-22

### Added

* **Complete Avant rewrite (`alumna_mongo.av`, `alumna_mongo/`):** thread-safe `const class MongoService` implementing `alumna.Service` for Alumna Backend in Avant (`>= v0.86.0`) backed by `avant-mongo` (`libmongoc2 2.2.2`) and pure-Avant `avant-bson`.
* **Direct pure-Avant BSON `Bytes` fast path (`alumna_mongo/bson_bridge.av`):** encodes records, `_id` ObjectId filters, update documents, find options, and transaction operations directly to BSON `Bytes` and decodes via zero-copy `BsonIter` without intermediate JSON serialization.
* **Full query, index, and transaction support:** translates `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$in`, `$nin`, `$regex` (length-capped with `maxTimeMS` protection), `$exists`, `$contains`, `$or`, `$sort`, `$select`, `$skip`, `$limit`; plans partial unique and compound schema indexes with collision-free naming; implements `patch_where`, `patch_where_typed`, multi-document ACID transactions (`Mongo.transaction`), GridFS (`Bytes`), and Change Streams (`Mongo.watch`).
* **Security hardening:** wraps `Op.eq` `Hash` values in `{"$eq": ...}` to prevent NoSQL operator injection, enforces 128-level nesting depth caps and NUL/UTF-8 key validation across both BSON and Extended JSON codecs, redacts credentials (including commas and `@` in passwords and comma-separated cluster URIs) in `sanitize_error`, and pins SHA-256 checksums for CI downloads.
* **Tests, benchmarks & CI:** 345 offline unit assertions (**100% Stmts / 100% Branch / 100% Funcs / 100% Lines** coverage, **95% mutation score**), 46 live MongoDB 8 replica-set API assertions (70% standalone coverage), `bench/bench_alumna_mongo.av` (`3,636 ops/s` single-thread `get`, `1,470 ops/s` 50-doc `find50`, `19,417 ops/s` 8-thread `get`, `17.6 MiB` peak RSS), and GitHub Actions CI with SHA-256 verified `mongo-c-driver 2.2.2` and mutation gate.
