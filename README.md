# health

Health routes and a graceful drain for [turbine](https://github.com/turbineserver/turbine). A
`Health` answers the two questions a supervisor or a load balancer asks of a server: whether it is
alive (`GET /livez`) and whether it will take traffic (`GET /readyz`). Each answer is built from
named checks, run at once and each within a time of its own. Readiness is also a switch the
application flips: off while it starts, off again once it begins to stop. `drainOnSignal` stops a
server in the order a load balancer needs: not ready first, then no new connections, then the
requests in flight finish, within a deadline.

```hocon
dependencies {
  health { git = "github.com/turbineserver/health", version = "0.0.3" }
}
```

## Using it

`health(…)` makes a `Health` from its checks; `routes()` is a turbine `Router` of its two routes,
mounted like any other:

```avin
import avin.net.http
import avin.net.http.{Response, ServerRequest}
import avin.time.seconds
import dev.turbineserver.health.{check, drainOnSignal, health}
import dev.turbineserver.turbine.{get, mount, router}

items(r: ServerRequest) -> Response = Response.text(200, "the items")

pingDatabase() -> Result[unit, string] = Ok(())

val ops = health([check("db", () -> pingDatabase(), timeout = seconds(1))], ready = false)

val app = router
  get("/items", items)
  mount("/", ops.routes())

main()
  val table = app.compile().ok.get
  val server = http.serve("127.0.0.1", 8080, table.handle).ok.get
  ops.setReady(true)
  _ = drainOnSignal(server, Some(ops), grace = seconds(5))
```

Here the server starts not ready, so `/readyz` answers `503` until `setReady(true)`; from then on it
asks `db` on each request and answers `200 ok`, or `503 failed` where the probe answers `Err` or takes
more than a second. `/livez` has no checks and answers `200 ok` while the process answers at all. On
`SIGTERM` or `SIGINT`, `/readyz` turns `503` at once, the server goes on accepting for the five
seconds' grace so the balancer sees it, then stops accepting, and the requests in flight are given
thirty seconds to finish.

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

A failure's reason is put on one line and cut at 200 characters. Readiness switched off answers `503`
without running its checks, listed as `[-] ready failed: not ready`.

## The options

`health(...)` takes these, each with a default:

| Option | Default | Meaning |
|---|---|---|
| `checks` | `[]` | The checks readiness runs. |
| `live` | `[]` | The checks liveness runs; none means the process answering is alive. |
| `ready` | `true` | Whether the program starts ready. |
| `livePath` | `"/livez"` | The liveness route's pattern, relative to where the router is mounted. |
| `readyPath` | `"/readyz"` | The readiness route's pattern. |

A path not beginning with `/` traps. `check(name, probe, timeout = seconds(2))` makes a check: `probe`
answers `Ok(())` where all is well or `Err(reason)`, and runs on a thread of its own each time the
route is asked; one still running at `timeout` is reported as timed out and left to end on its own.
An empty name, a name holding a control character, or a timeout of zero or less traps. A probe that
traps stops the program, as any thread's trap does, so it answers its failures as `Err`.

A `Health` may be shared between threads: `setReady(bool)` flips readiness, `isReady()` reads it,
and `live(request)` and `ready(request)` are the two handlers, for an application that wants to
declare the routes itself.

## Draining

`drain(server, health = None, deadline = seconds(30), grace = Duration.Zero)` stops the server
`http.serve` answered: `health`, where given, stops being ready; after `grace` the server stops
accepting; and the requests in flight are given `deadline` to finish. It answers whether every
connection had ended by then; one that has not goes on running, and the caller decides whether to end
the program anyway. A connection idle between two requests is ended at once.

`drainOnSignal(server, health, deadline, grace, signals = [signal.Terminate, signal.Interrupt])`
waits until one of `signals` arrives, or the server is stopped by other code, then drains it. While
it waits the signals no longer end the program. It answers `Err` with the `IoError` of a signal that
cannot be watched, leaving the server as it was.

## Where it applies

The routes are ordinary turbine routes: `HEAD` is answered by them as by any `GET` route, another
method gets the table's `405`, and the middleware of the routers above them covers them like any
other route. Mount the health router outside an authenticating subtree, since a supervisor asks
without credentials.
