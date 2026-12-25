# health

Health routes for [turbine](https://github.com/turbineserver/turbine). A `Health` answers the two
questions a supervisor or a load balancer asks of a server: whether it is alive (`GET /livez`) and
whether it will take traffic (`GET /readyz`). Each answer is built from named checks, run at once
and each within a time of its own. Readiness follows the application's turbine `Lifecycle`: not
ready while its services start, ready while it serves, not ready again as soon as it begins to drain.

```hocon
dependencies {
  health { git = "github.com/turbineserver/health", version = "0.0.8" }
}
```

## Using it

`health(life, …)` makes a `Health` from the application's lifecycle and its checks; `routes()` is a
turbine `Router` of its two routes, mounted like any other. The lifecycle is a required parameter:
readiness has no meaning without the lifecycle whose state it reports.

```avin
import avin.net.http.{Response, ServerRequest}
import avin.time.seconds
import dev.turbineserver.health.{check, health, Health}
import dev.turbineserver.turbine.{get, lifecycle, mount, router, Router}

items(r: ServerRequest) -> Response = Response.text(200, "the items")

pingDatabase() -> Result[unit, string] = Ok(())

routes(ops: Health) -> Router = router
  get("/items", items)
  mount("/", ops.routes())

main()
  val life = lifecycle(grace = seconds(5))
  val ops = health(life, [check("db", () -> pingDatabase(), timeout = seconds(1))])
  val table = routes(ops).compile().ok.get
  life.serve(table, "0.0.0.0", 8080) match
    Ok(_) -> ()
    Err(e) -> eprintln(e.message)
```

While the lifecycle starts, `/readyz` answers `503`; once the server listens it asks `db` on each
request and answers `200 ok`, or `503 failed` where the probe answers `Err` or takes more than a
second. `/livez` has no checks and answers `200 ok` while the process answers at all, whatever state
the lifecycle is in. On `SIGTERM` or `SIGINT` the lifecycle drains: `/readyz` turns `503` at once
without asking `db`, the server goes on accepting for the five seconds' grace so the balancer sees
it, and the requests in flight finish before the services stop. The drain itself, its deadline and
how a second signal forces the end are the lifecycle's; they are described in turbine's README under
"Lifecycle".

As a builder, the same router is `router().get("/items", items).mount("/", ops.routes())`. Mounted
under a prefix, `mount("/health", ops.routes())`, the routes are `/health/livez` and
`/health/readyz`.

## The answers

Each answer is `text/plain` with `Cache-Control: no-store`: `200` and `ok` where every check passed,
`503` and `failed` otherwise. A request carrying `?verbose` gets a line per check first, in the order
given:

```
[+] db ok
[-] cache failed: connection refused
[-] search timed out after 1000ms
failed
```

A failure's reason is put on one line and cut at 200 characters. A lifecycle that is not ready
(`starting`, `draining` or `stopped`) answers `503` without running the checks, listed as
`[-] ready failed: draining`, naming its state.

## The options

`health(...)` takes these, each but the first with a default:

| Option | Default | Meaning |
|---|---|---|
| `life` | required | The `Lifecycle` readiness follows. |
| `checks` | `[]` | The checks readiness runs, while the lifecycle is ready. |
| `live` | `[]` | The checks liveness runs; none means the process answering is alive. |
| `livePath` | `"/livez"` | The liveness route's pattern, relative to where the router is mounted. |
| `readyPath` | `"/readyz"` | The readiness route's pattern. |

A path not beginning with `/` traps. `check(name, probe, timeout = seconds(2))` makes a check: `probe`
answers `Ok(())` where all is well or `Err(reason)`, and runs on a thread of its own each time the
route is asked; one still running at `timeout` is reported as timed out and left to end on its own.
An empty name, a name holding a control character, or a timeout of zero or less traps. `Check` and
`Health` hold these rules as invariants, so their constructors trap as `check` and `health` do. A probe that
traps stops the program, as any thread's trap does, so it answers its failures as `Err`.

A `Health` may be shared between threads: `live(request)` and `ready(request)` are the two handlers,
for an application that wants to declare the routes itself. Readiness is read from the lifecycle on
each request; stopping a server, draining it and the signals that begin the drain are the
lifecycle's (turbine's README, "Lifecycle").

## Where it applies

The routes are ordinary turbine routes: `HEAD` is answered by them as by any `GET` route, another
method gets the table's `405`, and the middleware of the routers above them covers them like any
other route. Mount the health router outside an authenticating subtree, since a supervisor asks
without credentials.
