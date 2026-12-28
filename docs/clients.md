# Clients

## ioredis and iovalkey

Without a `commandTimeout`, a call against a server that stops answering stays pending in the client until the connection closes. `@nestjs/locks` 0.0.3 waits for it that long; from 0.0.4 it stops waiting after its `storeTimeout`, as `@nestjs/idempotency` does (10 s by default in both), but the command stays queued in the client, as does every later one. `ioredisRunner()` warns when the client has no `commandTimeout`. Keep that connection apart from one that runs `XREADGROUP BLOCK` or `BLPOP`: a `commandTimeout` applies to blocking commands too (`redis.duplicate({ commandTimeout: 2000 })` makes one). `ioredisRunner()` refuses a client with `stringNumbers`, whose integer replies the stores cannot read, and `duplicate()` copies that option: pass `stringNumbers: false` there if the client you start from has it. A client with `enableOfflineQueue: false` refuses commands until it has connected, and the startup check runs as the stores are built: have the factory hand over a connected client (`lazyConnect: true`, then `await redis.connect()`), or the check fails under `'strict'` and verifies nothing under `'warn'`.

A `Cluster` takes the timeout in `redisOptions: { commandTimeout: 2000 }`, and it starts only once a command reaches a node: a call made while the cluster is unreachable waits in the cluster's own queue without one. From ioredis 6.2, `commandTimeoutIncludesOfflineQueue: true` on the `Cluster` covers that wait too.

## Sentinel

Only the client changes. Give ioredis (or iovalkey) the sentinels and the name of the primary, and the stores the runner as before:

```ts
const redis = new Redis({
  sentinels: [
    { host: 'sentinel-1', port: 26379 },
    { host: 'sentinel-2', port: 26379 },
    { host: 'sentinel-3', port: 26379 },
  ],
  name: 'mymaster',
  commandTimeout: 2000,
});
```

Leave `role` at its default, the primary: a replica refuses what the stores write, and the startup check reports one. glide does not speak to Sentinel.

Replication is asynchronous, so a failover can lose the last writes. A lost lock can be taken by another instance while its holder still runs, and a lost idempotency record runs the handler again. The fence is lost along with its lock, and the next token then comes from the new primary's clock alone: it is still larger than the last one unless that clock is behind, so keep every node on NTP. A job that must never run twice needs its locks in a database that does not lose writes.

## glide

For glide, set `requestTimeout` above the slowest healthy script call and below the official packages' `storeTimeout` (10 s): the default, 250 ms, is shorter than a failover. glide also refuses calls past its `inflightRequestsLimit` (1000 by default), with `Inflight request limit exceeded` from 2.6 and `Reached maximum inflight requests` before it: set it above the store calls a client runs at once, or give the stores a client of their own. Before 2.6 glide counts a script call twice, so set it to at least twice as many there. A refused `complete()` leaves its record in flight until `lockTtl`, and the retry then runs the handler again.

In a cluster, glide logs each `NOSCRIPT` (a replica promoted by a failover has no scripts cached) and each `MOVED` (a slot that moved) it recovers from as a `WARN` line on stdout, while the store call succeeds:

```text
2026-10-14T16:54:07.841326Z  WARN logger_core: cluster - Received request error An error was signalled by the server: - Moved: 8125 127.0.0.1:17105 on node "127.0.0.1:17102".
```

To quiet them, set glide's own logger once at startup: `Logger.setLoggerConfig('error')`, with `Logger` from `@valkey/valkey-glide` (`'off'` silences glide altogether).

## Another client

A runner is one method, so any client fits:

```ts
import type { ScriptRunner } from 'nestjs-valkey';

// node-redis: a sketch, not covered by this package's tests.
const runner: ScriptRunner = {
  async run(script, keys, args) {
    const options = { keys: [...keys], arguments: [...args] };
    try {
      return await client.evalSha(script.sha1, options);
    } catch (error) {
      if (!(error instanceof Error) || !/^NOSCRIPT\b/.test(error.message)) throw error;
      return client.eval(script.source, options);
    }
  },
};
```

Send every key as a script key, so a cluster client routes by them, and resend the source on `NOSCRIPT` only: a call that failed otherwise may have run.
