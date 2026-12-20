# random

Deterministic pseudo-random numbers for [NEXA](https://github.com/NEXA-New-Language/nexa):
seeded LCG, Int / Float ranges, Bool, shuffle, and choice.

Pure NEXA: no FFI, no C, no dependencies. Every action is prefixed
because imported action names share one global namespace in NEXA — the
prefix keeps this package from colliding with your own actions or other
packages.

## Usage

```sh
nexa add random
```

```nexa
import random

rand_seed(42)
print(rand_int_range(1, 6))     // a die roll, 1..6
print(rand_next_float())        // 0.0 <= x < 1.0
print(rand_choice_string(["red", "blue"]))
```

`import random` pulls in this package's entry file (`src/main.nexa`).
There is no namespacing syntax — after the import you call the prefixed
actions directly, as above.

## API

One global generator, seeded with `rand_seed`. NEXA has no closures
or classes, so there is no generator object; re-seed to replay a
sequence exactly. The sequence for a given seed is identical on every
platform.

| Action | Notes |
| --- | --- |
| `rand_seed(seed)` | Any Int, reduced mod 2^31; returns normalized state |
| `rand_next()` | Raw Int in [0, 2^31) |
| `rand_int_range(lo, hi)` | Inclusive both ends |
| `rand_next_float()` | [0.0, 1.0) |
| `rand_float_range(lo, hi)` | [lo, hi) |
| `rand_bool()` | `Bool` |
| `rand_shuffle(xs)` (+`_float`/`_string`) | Fisher-Yates, **in place**, returns the array |
| `rand_choice(xs)` (+`_float`/`_string`) | Random element; non-empty only |
| `rand_int_to_float(n)` | Exact Int → Float (no such builtin yet) |
| `rand_modulus()` | 2^31, computed at runtime (see source header) |
| `rand_self_check()` | Smoke test; leaves seed at 1 |

Algorithm: `state = (1103515245 * state + 12345) mod 2^31`, period
2^31. Seed 42 starts `1250496027, 1116302264, 1000676753, ...`

## Failure behavior and honest limits

- **Not cryptographic.** Never for passwords, tokens, or gambling.
  LCG low bits are weak; this is for games, UI, and simulations.
- **One global stream.** Independent generators do not exist yet;
  re-seeding is the way to replay or branch a sequence.
- **Invalid ranges abort** (`lo > hi`, choice from empty) via assert.
- `rand_shuffle` mutates its argument (arrays alias in NEXA).

## Development

```sh
nexa check   # type/syntax check of the library itself
nexa test    # assert-based tests in tests/test_random.nexa
```

Verified against NEXA 1.7.0 (x86_64 Linux, real execution). No dependencies.

## License

MIT — see [LICENSE](LICENSE).
