There are two environment variables that matter to database configuration, which are `db_name` and `db_config`.

The `db_name` means the name of the type of the database, the `db_config` means the configuration of it.

## Memory

> [Memory Driver](https://unstorage.unjs.io/drivers/memory) is the default database and it doesn't need any configuration.

However, it keeps data in memory using [Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map), so the data may be lost when the memory is cleared.

Memory Driver can't be used in production mode.

```env
db_name=memory
db_config={}
```

## Node.js Filesystem

> [Node.js Filesystem](https://unstorage.unjs.io/drivers/fs).
>
> Maps data to the real filesystem using directory structure for nested keys. Supports watching using [chokidar](https://github.com/paulmillr/chokidar).
This driver implements meta for each key including `mtime` (last modified time), `atime` (last access time), and size (file size) using `fs.stat`.

Options:
- `base`: Base directory to isolate operations on this directory
- `ignore`: Ignore patterns for watch

```env
db_name=fs
db_config={"base": "./.tmp"}
```

## Redis

> [Redis](https://unstorage.unjs.io/drivers/redis).
>
> Store data in a [Redis](https://redis.com/) storage using [ioredis](https://github.com/luin/ioredis).

Options:
- `base`: Optional prefix to use for all keys. Can be used for namespacing. Has to be used as hastag prefix for redis cluster mode.
- `url`: Url to use for connecting to redis. Takes precedence over host option. Has the format `redis://<REDIS_USER>:<REDIS_PASSWORD>@<REDIS_HOST>:<REDIS_PORT>`.
- `cluster`: List of redis nodes to use for cluster mode. Takes precedence over url and host options.
- `clusterOptions`: Options to use for cluster mode.
- `ttl`: Default TTL for all items in seconds.

```env
db_name=redis
db_config={ "base": "csur", "url": "redis://<REDIS_USER>:<REDIS_PASSWORD>@<REDIS_HOST>:<REDIS_PORT>" }