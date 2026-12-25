# xl-limit

Rate limits for [xlang](https://github.com/hasirciogluhq/xlang), for a whole program or per key.

[![ci](https://github.com/hasirciogluhq/xl-limit/actions/workflows/ci.yml/badge.svg)](https://github.com/hasirciogluhq/xl-limit/actions/workflows/ci.yml)

## Install

```bash
xl pkg add github.com/hasirciogluhq/xl-limit
xl pkg install
```

## Usage

```xlang
from "std" import println
from "github.com/hasirciogluhq/xl-limit" import Limiter, perMinute

@entry fn main() -> i32 {
    local limiter = Limiter(perMinute(2))
    for i in 1..=3 {
        if limiter.allow() { println("request {}", i) } else { println("too many, {} ms to go", limiter.retryAfter()) }
    }
    return 0
}
```

To slow down instead of refusing, `limiter.wait()` blocks the thread until the request may go.

One limit for each user, address or API key:

```xlang
local logins = KeyedLimiter(perMinute(5))
if !logins.allow(&address) { return tooManyRequests(logins.retryAfter(&address)) }
```

### Quotas

`perSecond(n)`, `perMinute(n)` and `perHour(n)` allow `n` requests at once and give them back at a steady rate: with `perMinute(60)`
one more every second. A `Quota` of your own sets the burst apart from the rate:

```xlang
Quota { count: 100, perMs: 1000, burst: 10 }        // 100 a second, at most 10 at once
```

### `Limiter`

| Method | |
|---|---|
| `allow()`, `allow(n)` | takes one token, or `n`, if they are there; more than the burst is never allowed |
| `wait()`, `wait(n)` | takes them and blocks the thread until they may be used |
| `reserve(n)` | takes them and returns the milliseconds to wait, for a fiber or an event loop that sleeps its own way |
| `retryAfter()` | milliseconds until `allow()` would say yes |
| `remaining()` | how many requests may go at once now |
| `reset()` | fills the bucket |

### `KeyedLimiter`

`allow(&key)`, `allow(&key, n)`, `retryAfter(&key)`, `remaining(&key)` and `reset(&key)` do the same for one key, a `String`. A key
takes memory only until its bucket is full again; `allow` clears such keys now and then, and `prune()` does it at once.

Threads may share both through a pointer. Tests can set `now`, a `fn() -> i64` in nanoseconds, to a clock of their own.

The limiter is a token bucket, computed with the
[generic cell rate algorithm](https://en.wikipedia.org/wiki/Generic_cell_rate_algorithm).

## Development

```bash
xl test                          # unit tests
xl run examples/demo.xl          # the examples above
test/run.sh <xlc> <stdlib dir>   # what CI runs
```

CI runs the tests on Linux (x86-64, arm64) and Windows x86-64 with the newest `xlc` and stdlib releases.

Releases are made by [release-please](https://github.com/googleapis/release-please) from
[Conventional Commits](https://www.conventionalcommits.org/) on `main`. Merging its release pull request writes `CHANGELOG.md`, tags
the commit and creates the GitHub release.

## License

Apache 2.0
