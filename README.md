# alumna-mongo

MongoDB adapter for [Alumna Backend](https://github.com/avant-lang/backend) in [Avant](https://github.com/avant-lang/avant), backed by [`avant-lang/mongodb`](https://github.com/avant-lang/mongodb) (`libmongoc2` + `libbson2`).

Provides a thread-safe `alumna.Service` implementation with full query operator translation, schema index management, conditional atomic updates (`patch_where`), multi-document ACID transactions, GridFS binary storage (`Bytes`), and Change Streams — powered by direct pure-Avant BSON encoding/decoding via [`avant-bson`](https://github.com/avant-lang/bson) with zero mutable shared state.

## Index

- [Quick Start](#quick-start)
- [Installation](#installation)
- [Connecting](#connecting)
- [CRUD Service & Queries](#crud-service--queries)
- [Indexes & Unique Constraints](#indexes--unique-constraints)
- [Conditional Updates (`patch_where`) & `$unset`](#conditional-updates-patch_where--unset)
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
alumna = { git = "https://github.com/avant-lang/backend.git" }
alumna_mongo = { git = "https://github.com/alumna/mongodb.git" }

[link]
mongo = "source"
```

System prerequisite: `libmongoc2` and `libbson2` (`mongo-c-driver >= 2.0`) discoverable via `pkg-config`.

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

Call `mongo.service(database, collection, schema:, max_limit:)` to build a `MongoService` and `.to_service()` to mount it on `alumna.App`:

- **Identity:** Alumna `"id"` maps transparently to MongoDB `"_id"` (`ObjectId`, 24 lowercase hex characters). Incoming `"id"` / `"_id"` fields on `create` and `update` are ignored. Invalid ObjectIds return `404` on `get`/`update`/`patch`/`remove` without hitting the database.
- **Types:** `String`, `Int` (BSON `$numberLong`), `Float64`, `Bool`, `Nil`, `std.time.Time` (BSON `$date`), `Bytes` (BSON `$binary`), nested `Array(AnyData)`, and nested `Record` round-trip losslessly.
- **Query operators:** `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$in`, `$nin`, `$sort` (`field:1`, `field:-1`, `id:1`), `$skip`, `$limit` (clamped to `max_limit` when configured), and `$select` (inclusion `name,age` always keeping `_id`, or exclusion `-secret`). Unknown query, sort, or select fields return `400 Bad Request` when a `Schema` is attached.

## Indexes & Unique Constraints

`users.create_indexes()` creates MongoDB indexes declared on your `Schema`:

- Single-field `unique: true` (with optional `partial: true` generating a `$type` `partialFilterExpression`),
- Single-field `indexed: true`,
- Compound `.index(["org", "slug"], unique: true, partial: false)`.

Index names are deterministic (`uniq_<collection>_<fields>` / `idx_<collection>_<fields>`). When MongoDB raises `E11000 duplicate key`, `alumna-mongo` maps the index name back to the schema field and returns HTTP **422 Unprocessable Entity** (`{"<field>": "already exists"}`), matching Alumna's `MemoryService` and `SqliteService`.

## Conditional Updates (`patch_where`) & `$unset`

`patch` executes a single atomic `find_one_and_update` (`returnDocument: "After"`) supporting both `$set` (including schema-validated dotted nested paths) and `$unset` (accepting either an object `{"note": true}` or array `["note"]`, while blocking unsetting `id` or required fields).

For optimistic concurrency or state-machine transitions, `patch_where(ctx, equals)` adds equality predicates to the `_id` filter in one atomic operation and returns `404` if the document does not exist or any condition fails:

```avant
updated = users.patch_where(ctx, ["status": "pending"]) else e { return e }
```

## Transactions

Multi-document ACID transactions (requires a MongoDB replica set) automatically commit on success and abort on any returned `ServiceError`:

```avant
mongo.transaction((tx): Void | ServiceError {
  acc = tx.insert_one("myapp", "accounts", ["owner": "alice", "balance": 100])?
  id = if v = acc.get("id") { switch v { case s: String { s } else { "" } } } else { "" }
  _ = tx.patch("myapp", "accounts", id, ["balance": 90])?
  nil
}) else e { return e }
```

## GridFS Binary Storage

`mongo.gridfs(database, bucket_name: "fs")` provides zero-copy `Bytes` upload and download:

```avant
gfs = mongo.gridfs("myapp", bucket_name: "uploads") else e { panic(e.message()) }
file_id = gfs.upload_bytes("avatar.png", png_bytes, metadata: ["owner": "alice"]) else e { panic(e.message()) }
raw = gfs.download_bytes(file_id) else e { panic(e.message()) }
files = gfs.find() else e { panic(e.message()) }
gfs.delete(file_id) else e { panic(e.message()) }
```

## Change Streams

`mongo.watch(database, collection: "", pipeline_json:, opts_json:)` opens a collection-level or database-level Change Stream (requires a replica set):

```avant
cs = mongo.watch("myapp", "users", opts_json: "{\"maxAwaitTimeMS\": 500}") else e { panic(e.message()) }
defer cs.close()
if ev = cs.next() else e { panic(e.message()) } {
  println(ev)
}
```

## Benchmarks

3-round median release build (`avant compile --release --cpu=native`) against local Docker MongoDB 8 (`rs0`, loopback):

| Workload | Throughput (ops/s) | Notes |
| --- | --- | --- |
| `create` (single-thread) | **208 ops/s** | Direct pure-Avant BSON `Bytes` (`avant-bson`) + journaled `rs0` `w:majority` `insert_one_bson` |
| `get` (single-thread) | **3,490 ops/s** | Direct `_id` BSON `ObjectId` filter + zero-copy `BsonIter` decode (+7.8% vs Extended JSON) |
| `patch` (single-thread) | **204 ops/s** | Single-RTT atomic `find_one_and_update` (`returnDocument: "After"`) |
| `mt8_get` (8 threads) | **18,099 ops/s** | Shared `const class MongoService` over `mongo.Pool` (**5.2×** 1T scaling) |

## Testing & Coverage

- **Tier 1 (Offline unit tests):** `avant test --coverage tests/unit/` tests `codec.av`, `query.av`, and `service.av` (via `MongoRunner`) with zero Docker dependency.
- **Tier 2 (Live MongoDB 8 API tests):** `ALUMNA_MONGO_URI='mongodb://127.0.0.1:27098/?replicaSet=rs0&directConnection=true' avant test tests/api/` exercises full HTTP CRUD on `alumna.App`, queries, indexes, `patch_where`, transactions, GridFS, and Change Streams.
- **Tier 3 (Mutation testing):** `avant test --mutate --jobs 8 tests/unit/test_codec.av tests/unit/test_query.av`.

## License

MIT
