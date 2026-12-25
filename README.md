# alumna-mongo

MongoDB adapter for [Alumna Backend](https://github.com/alumna/backend) in [Avant](https://github.com/avant-lang/avant), backed by [`avant-lang/mongodb`](https://github.com/avant-lang/mongodb) (`libmongoc2` + `libbson2` + `libmongocrypt`).

Provides a thread-safe `alumna.Service` implementation with full query operator translation, schema index management, conditional atomic updates (`patch_where`), opt-in client-side field level encryption (FLE1), multi-document ACID transactions with automatic transient retries, GridFS binary storage (`Bytes`), and Change Streams — powered by direct pure-Avant BSON encoding/decoding via [`avant-bson`](https://github.com/avant-lang/bson) with zero mutable shared state.

## Index

- [Quick Start](#quick-start)
- [Installation](#installation)
- [Connecting](#connecting)
- [CRUD Service & Queries](#crud-service--queries)
- [Indexes & Unique Constraints](#indexes--unique-constraints)
- [Conditional Updates (`patch_where`) & `$unset`](#conditional-updates-patch_where--unset)
- [Client-Side Field Level Encryption (FLE1)](#client-side-field-level-encryption-fle1)
- [Transactions](#transactions)
- [GridFS Binary Storage](#gridfs-binary-storage)
- [Change Streams](#change-streams)
- [Benchmarks](#benchmarks)
- [Testing & Coverage](#testing--coverage)
- [License](#license)

## Quick Start

```avant
import alumna { App, Schema }
import alumna_mongo

fn main {
  mongo = alumna_mongo.connect("mongodb://127.0.0.1:27017") else e { panic(e.message()) }
  defer mongo.close()

  user_schema = Schema.new()
    .str("email", unique: true)
    .str("name", min_length: 1)
    .int("age", required: false)

  users = mongo.service("myapp", "users", schema: user_schema, max_limit: 100) else e {
    panic(e.message())
  }
  users.create_indexes() else e { panic(e.message()) }

  app = App.new().mount("/users", users.to_service())
  app.listen(3000)
}
```

## Installation

Add `alumna_mongo` (and `alumna`) to `avant.toml`, linking `mongo` from source so `avant` compiles the `libmongoc2` C shim automatically:

```toml
[dependencies]
alumna = { git = "https://github.com/alumna/backend.git" }
alumna_mongo = { git = "https://github.com/alumna/mongodb.git" }

[link]
mongo = "source"
```

System prerequisites: `libmongoc2` and `libbson2` (`mongo-c-driver >= 2.0`, built with `libmongocrypt` when using FLE1) discoverable via `pkg-config`.

## Connecting

`Mongo` wraps a thread-safe `mongo.Pool` (`const class`) and can be shared across all Alumna HTTP worker threads and `spawn` tasks:

```avant
mongo = alumna_mongo.connect("mongodb://127.0.0.1:27017") else e { panic(e.message()) }
// or read from MONGODB_URI (or a custom env var):
mongo = alumna_mongo.from_env("MONGODB_URI") else e { panic(e.message()) }
defer mongo.close()
```

URIs are validated before connecting (`mongodb://` or `mongodb+srv://`), and any `user:pass@` credentials are automatically stripped from error messages before leaving the adapter.

## CRUD Service & Queries

Call `mongo.service(database, collection, schema:, max_limit:, encryption:)` to build a `MongoService` and `.to_service()` to mount it on `alumna.App`:

- **Identity:** Alumna `"id"` maps transparently to MongoDB `"_id"` (`ObjectId`, 24 lowercase hex characters). Incoming `"id"` / `"_id"` fields on `create` and `update` are ignored. Invalid ObjectIds return `404` on `get`/`update`/`patch`/`remove` without hitting the database.
- **Types:** `String`, `Int` (BSON `$numberLong`), `Float64`, `Bool`, `Nil`, `std.time.Time` (BSON `$date`), `Bytes` (BSON `$binary`), nested `Array(AnyData)`, and nested `Record` round-trip losslessly. External BSON types written by other tools (`UUID` subtype `04`, `Decimal128`, `Regex`, `Timestamp`, `Code`, `Symbol`, `CodeWithScope`, `DbPointer`, `MinKey`, `MaxKey`, `Undefined`) decode cleanly into Alumna `String` / `AnyData` values rather than failing reads.
- **Query operators:** `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$in`, `$nin`, `$regex` (length-capped at 1,024 bytes with `maxTimeMS: 5000` defense-in-depth), `$exists`, `$contains` (escaped literal regex match with `maxTimeMS: 5000`), `$or`, `$sort` (`field:1`, `field:-1`, `id:1`), `$skip`, `$limit` (clamped to `max_limit` when configured; `$limit=0` short-circuits to `[]`), and `$select` (inclusion `name,age` always keeping `_id`, or exclusion `-secret`). Unknown query, sort, or select fields return `400 Bad Request` when a `Schema` is attached.

## Indexes & Unique Constraints

`users.create_indexes()` creates MongoDB indexes declared on your `Schema`:

- Single-field `unique: true` (with optional `partial: true` generating a `$type` `partialFilterExpression`),
- Single-field `indexed: true`,
- Compound `.index(["org", "slug"], unique: true, partial: false)`.

Index names are deterministic (`uniq_<collection>_<fields>` / `idx_<collection>_<fields>`). When MongoDB raises `E11000 duplicate key`, `alumna-mongo` maps the index name back to the schema field and returns HTTP **422 Unprocessable Entity** (`{"<field>": "already exists"}`), matching Alumna's `MemoryService` and `SqliteService`.

## Conditional Updates (`patch_where`) & `$unset`

`patch` executes a single atomic `find_one_and_update` (`returnDocument: "After"`) supporting both `$set` (including schema-validated dotted nested paths) and `$unset` (accepting a single field string `"note"`, an object `{"note": true}`, or an array `["note"]`, while blocking unsetting `id` or required fields).

For optimistic concurrency or state-machine transitions, `patch_where(ctx, equals)` adds equality predicates to the `_id` filter in one atomic operation and returns `404` if the document does not exist or any condition fails:

```avant
updated = users.patch_where(ctx, ["status": "pending"]) else e { return e }
```

## Client-Side Field Level Encryption (FLE1)

Opt-in local-KMS FLE1 encrypts configured top-level fields before writing to MongoDB and decrypts them automatically on read using `libmongocrypt` (no `mongo_crypt_v1.so` shared library required; works across standalone, replica set, sharded, and load-balanced topologies):

```avant
import alumna_mongo { MongoEncryption }

enc = MongoEncryption.create(
  "encryption.__keyVault",
  local_master_key_96_bytes,
  ["ssn": "deterministic", "note": "random"]
) else e { panic(e.message()) }

users = mongo.service("myapp", "users", schema: user_schema, encryption: enc) else e {
  panic(e.message())
}
```

- **Algorithms:** `"deterministic"` (`AEAD_AES_256_CBC_HMAC_SHA_512-Deterministic`, supports equality `$eq`/`$ne` filters, `$or` groups, and `patch_where` / `patch_where_typed`) and `"random"` (`AEAD_AES_256_CBC_HMAC_SHA_512-Random`, maximum indistinguishability; queries on random fields return `400 Bad Request`).
- **Key management:** On `mongo.service(..., encryption: enc)`, the adapter reuses an existing data key in `key_vault_namespace` or creates one automatically (or accepts a pre-validated 16-byte base64 `key_id_b64:`).
- **Safety invariants:** Master key bytes stay private inside `MongoEncryption`, `id`/`_id` and dotted subpaths of encrypted fields are rejected (`400 Bad Request`) across writes, `$unset`, and queries so plaintext can never leak onto disk.

## Transactions

Multi-document ACID transactions (requires a replica set or sharded cluster) automatically commit on success, abort on any returned `ServiceError`, and retry `TransientTransactionError` and `UnknownTransactionCommitResult` (excluding `MaxTimeMSExpired` code `50`) up to `max_retries` (default `5`):

```avant
mongo.transaction((tx): Void | ServiceError {
  acc = tx.insert_one("myapp", "accounts", ["owner": "alice", "balance": 100])?
  id = if v = acc.get("id") { switch v { case s: String { s } else { "" } } } else { "" }
  _ = tx.update("myapp", "accounts", id, ["owner": "alice", "balance": 100])?
  _ = tx.patch("myapp", "accounts", id, ["balance": 90])?
  rows = tx.find("myapp", "accounts", ctx)?
  _ = rows
  nil
}) else e { return e }
```

`MongoTx` supports `insert_one`, `get`, `find`, `update`, `patch`, and `remove`.

## GridFS Binary Storage

`mongo.gridfs(database, bucket_name: "fs", chunk_size_bytes: nil)` provides zero-copy `Bytes` upload, download, lookup by filename/revision, rename, and deletion:

```avant
gfs = mongo.gridfs("myapp", bucket_name: "uploads", chunk_size_bytes: 261120) else e { panic(e.message()) }
file_id = gfs.upload_bytes("avatar.png", png_bytes, metadata: ["owner": "alice"]) else e { panic(e.message()) }
raw = gfs.download_bytes(file_id) else e { panic(e.message()) }
latest = gfs.download_by_name("avatar.png", revision: -1) else e { panic(e.message()) }
gfs.rename(file_id, "profile.png") else e { panic(e.message()) }
_ = gfs.rename_by_name("profile.png", "avatar.png") else e { panic(e.message()) }
files = gfs.find() else e { panic(e.message()) }
_ = gfs.delete_by_name("avatar.png") else e { panic(e.message()) }
```

`download_by_name(filename, revision:)` follows the MongoDB GridFS specification (`-1` newest, `-2` second newest, `0` oldest, `1` second oldest).

## Change Streams

`mongo.watch(database, collection: "", pipeline_json:, opts_json:, resume_after_json:, max_await_time_ms:, full_document:)` opens a collection-level or database-level Change Stream (requires a replica set or sharded cluster):

```avant
cs = mongo.watch("myapp", "users", max_await_time_ms: 500, full_document: "updateLookup") else e {
  panic(e.message())
}
defer cs.close()
if ev = cs.next_event() else e { panic(e.message()) } {
  println(ev)
}
```

Use `cs.next_event()` for a decoded Alumna `Record` (`operation_type`, `resume_token`, `document_key`, `document_id`, `full_document`, `ns`), `cs.next()` for raw Extended JSON, and `cs.resume_token()` for the latest resume token.

## Benchmarks

3-round median release build (`avant compile bench/bench_alumna_mongo.av --release --cpu=native`, Avant `v0.86.0`) against local Docker MongoDB 8 (`rs0`, loopback), peak RSS **17.6 MiB** (`18,072 KiB`):

| Workload | Throughput (ops/s) | Notes |
| --- | --- | --- |
| `create` (single-thread) | **241 ops/s** | Direct pure-Avant BSON `Bytes` (`avant-bson`) + journaled `rs0` `w:majority` `insert_one_bson` |
| `get` (single-thread) | **3,636 ops/s** | Direct `_id` BSON `ObjectId` filter + zero-copy `BsonIter` decode |
| `find50` (single-thread) | **1,470 ops/s** | 50-doc paginated `find_bson` + zero-copy `BsonIter` decode (**73,500 docs/s**) |
| `patch` (single-thread) | **217 ops/s** | Single-RTT atomic `find_one_and_update_bson` (`returnDocument: "After"`) |
| `mt8_get` (8 threads) | **19,417 ops/s** | Shared `const class MongoService` over `mongo.Pool` (**5.3×** 1T scaling) |

## Testing & Coverage

- **Tier 1 (Offline unit tests):** `avant test --coverage --coverage-full-lines tests/unit/` runs 490 offline assertions across all 6 source files (`alumna_mongo.av`, `bson_bridge.av`, `codec.av`, `encryption.av`, `query.av`, `service.av`) via `MongoRunner` and an in-process MongoDB Wire Protocol mock server (exercising real `libmongocrypt` AES-256 FLE1) with **100% Stmts / 100% Branch / 100% Funcs / 100% Lines** coverage and zero Docker dependency.
- **Tier 2 (Live MongoDB 8 4-topology API tests):** CI runs `tests/api/test_live_mongo_api.av` against a 4-topology MongoDB 8 matrix (`standalone`, `replicaset`, `sharded`, `load-balanced`), exercising 57 live assertions on clustered topologies (**73% Stmts / 76% Branch / 94% Funcs / 74% Lines** standalone coverage) and 54 live assertions on standalone (verifying full CRUD, queries, indexes, `patch_where`, `patch_where_typed`, FLE1 ciphertext on disk, GridFS, transactions, and Change Streams).
- **Tier 3 (Mutation testing):** `avant test --mutate --jobs 8 --mutate-filter /alumna_mongo --mutate-min 90 tests/unit/` (**305/327 killed = 93%**).

## License

MIT
