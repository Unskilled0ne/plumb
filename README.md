# plumb

**JSON nesting depth capped before it crashes the parser — a deep-nesting DoS proven blocked both ways in CI.**

`json.loads` is recursive: a payload like `[[[[…]]]]` nested 20,000 deep raises
`RecursionError` and can abort the process, so one tiny request is a denial of
service. A byte-size cap doesn't help — the payload is a few kilobytes. `plumb`
measures nesting depth with a cheap, **non-recursive** scan and rejects anything
deeper than a sane limit before the parser ever sees it, and proves both
directions on every push against the real `json` module.

```
parse_unsafe("[" * 20000 + "]" * 20000)              ─► RecursionError (process crash)  → DoS (the risk)
parse_safe(  same payload, max_depth=100)             ─► TooDeep (controlled, no recursion) → BLOCKED
parse_safe(  '{"user":"alice","roles":["a","b"]}')    ─► the correct dict                   → OK
```

## How it works

[`plumb.py`](plumb.py):

- **`max_nesting_depth(text)`** — a single pass that counts `[`/`{` against
  `]`/`}`, tracking the deepest level, and skips brackets inside string literals.
  No recursion, so measuring the payload can't itself overflow the stack.
- **`parse_safe(text, max_depth)`** — raises `TooDeep` if the measured depth
  exceeds the limit (default 100), otherwise calls `json.loads`.
- **`parse_unsafe`** — `json.loads` directly, included only to demonstrate the
  crash in the tests.

## Run it

Requires Docker.

```bash
bash tests/run_depth.sh
```

Expected tail:

```
 plumb json depth limit: 8 passed, 0 failed
```

## Layout

```
plumb.py            parse_safe (depth guard) + max_nesting_depth (iterative scan) + parse_unsafe (the demo)
tests/test_plumb.py the two-way proof (deep JSON crashes json.loads, then rejected; normal JSON parses; boundary)
tests/run_depth.sh  runs it in a pinned Python image against real json
.github/workflows/  CI: the depth proof + shellcheck
```

## Limits (what this does and does not prove)

- **Depth is one JSON DoS vector; cap size and keys too.** Also bound the raw body
  size (companion `brim` repo), the number of object keys and array elements, and
  total token count — a wide-but-shallow payload is a different exhaustion.
- **Match the limit to your data.** 100 levels is generous for most APIs; set it
  to just above your legitimate maximum. Enforce it at the edge and in the
  service.
- **Some parsers accept deeper and hurt differently.** A streaming/iterative
  parser may not raise `RecursionError` but can still allocate unboundedly; the
  depth cap protects regardless of parser internals by rejecting early.
- **`parse_unsafe` is a teaching device** that must never ship.

## License

MIT — see [LICENSE](LICENSE).
