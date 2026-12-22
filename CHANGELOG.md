# alumna-mongo Changelog

## 2.0.0 - 2026-12-22

### Added

* **Complete Avant rewrite (`alumna_mongo.av`, `alumna_mongo/`):** thread-safe `const class MongoService` implementing `alumna.Service` for Alumna Backend in Avant (`>= v0.86.0`) backed by `avant-mongo` (`libmongoc2 2.2.2`) and pure-Avant `avant-bson`.
* **Direct pure-Avant BSON `Bytes` fast path (`alumna_mongo/bson_bridge.av`):** encodes records, `_id` ObjectId filters, and queries directly to BSON `Bytes` and decodes via zero-copy `BsonIter` without intermediate JSON serialization.
* **Full query, index, and transaction support:** translates `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$in`, `$nin`, `$regex`, `$exists`, `$contains`, `$or`, `$sort`, `$select`, `$skip`, `$limit`; plans partial unique and compound schema indexes; implements `Service.patch_where`, multi-document ACID transactions (`with_transaction`), GridFS (`Bytes`), and Change Streams (`watch`).
* **Tests, benchmarks & CI:** 128 offline unit assertions, live MongoDB 8 replica-set API tests, `bench/bench_alumna_mongo.av` (`3,490 ops/s` single-thread `get`, `18,099 ops/s` 8-thread `get`), and GitHub Actions CI with cached `mongo-c-driver 2.2.2`.
