# random — numbers, choices and text for Asmora

A random number library for [Asmora](https://baristhedeveloper.github.io/Asmora/), written in
Asmora. The language has no random numbers in its own library (`STDLIB.md`: "no trigonometric,
exponential or logarithmic functions and no random numbers yet"), so this package brings them:
dice, ranges, floats, coins, shuffles, picks and text.

xoshiro256\*\*, seeded by SplitMix64 — a small, fast, well-tested generator. Same seed, same numbers, on every run and every computer.

## Adding it to a project

From a folder:

```
asmora add --path ../Random
```

From GitHub, once this repository is pushed and tagged:

```
asmora add BarisTheDeveloper/random
```

Then, in the source:

```asmora
#use random

process main() {
    io.println(random.between(1, 6));      // a die: 1 to 6
}
```

`asmora run` prints a die. Nothing is set up, nothing is seeded by hand: the first call takes a
seed from the system.

## The everyday calls

```asmora
#use random

random.set_seed(2026);                    // optional: from here the run repeats
random.between(1, 6);                     // 4
random.coin();                            // false
random.unit();                            // 0.625019
random.digits(8);                         // "86841331"
random.letters(8);                        // "yWEfZzNd"
random.text(8, "ABCDEFGHJKLMNPQRSTUVWXYZ23456789");   // "9SSJ6A6M"
random.betweenf(-1.0, 1.0);               // 0.705472
random.between(-10, 10);                  // -4
random.below(52);                         // 48, from 0 to 51
```

| Function | |
|---|---|
| `below(Int count) -> Int` | 0 to `count - 1`; **stops** when `count` is 0 or less |
| `between(Int low, Int high) -> Int` | `low` to `high`, both included; **stops** when `high < low`; the whole range of `Int` works |
| `next() -> Int` | the next 64 bits as they are: any `Int`, negative ones too |
| `unit() -> Float` | 0.0 to less than 1.0, in the 2^53 steps a `Float` has |
| `betweenf(Float low, Float high) -> Float` | between the two, whichever is the less |
| `coin() -> Bool` | true or false |
| `text(Int count, String alphabet) -> String` | `count` characters of the alphabet, each equally likely |
| `digits(Int count) -> String` | `count` of 0 to 9 |
| `letters(Int count) -> String` | `count` of a to z and A to Z |
| `pick[T](Ptr[collections.List[T]] items) -> T` | one element; **stops** when the list is empty |
| `pick_from[T](Ptr[generator.Generator] g, ...) -> T` | the same with a generator of your own |
| `shuffle[T](Ptr[collections.List[T]] items)` | Fisher–Yates: every order equally likely |
| `shuffle_by[T](Ptr[generator.Generator] g, ...)` | the same with a generator of your own |
| `set_seed(Int seed)` | starts the shared generator again: a run that repeats |
| `new_generator() -> Generator` | a generator of its own, seeded from the system |

The alphabet of `text()` may have any letters, also ones like `ç` or `ğ`: `text(6, "çğış")` has
six letters. A letter that is in the alphabet twice comes twice as often.

## Streams of your own

`random.generator` is a value like `Int` is: a copy is a stream of its own, and a function that
takes one without `Ptr` cannot move the stream of its caller.

```asmora
#use random.generator

generator.Generator dice = generator.Generator.make(7);   // the same numbers in every run
generator.Generator fresh = generator.Generator.make(0);  // 0 is an ordinary seed

io.println(dice.between(1, 6));
io.println(dice.next());
io.println(dice.below(100));
io.println(dice.unit());

generator.Generator other = dice;      // from here the two give the same numbers
```

| `Generator` | |
|---|---|
| `Generator.make(Int seed) -> Generator` | the stream of a seed, any `Int` |
| `next(self) -> Int` | the next 64 bits |
| `below(self, Int n) -> Int` | 0 to n - 1 |
| `between(self, Int low, Int high) -> Int` | low to high |
| `unit(self) -> Float` | 0.0 to less than 1.0 |
| `betweenf(self, Float low, Float high) -> Float` | between two Floats |
| `coin(self) -> Bool` | true or false |

The seed→numbers mapping is fixed by the algorithm, not by this package: `make(42)` gives
`1546998764402558742` today and in later versions. The test `tests/sequence.asmo` holds those
numbers, so a change that would break a program's saved seed fails the tests.

## The parts underneath

They are public because they are useful on their own, and because a library that hides its
engine cannot be checked from outside.

| Module | |
|---|---|
| `random.bits` | `shru(Int x, Int count)` — the logical shift that the `>>` operator of the language cannot do (it is arithmetic); `rotl`, `rotr` |
| `random.splitmix` | `SplitMix.make(Int seed)`, `next(self)`, `unit(self)` — the seeding function, usable as a small generator |
| `random.entropy` | `make() -> Int` — a seed from the clock, the process number, the folder and the arguments |

## What the numbers are, and what they are not

* **Not for secrets.** The seed comes from the millisecond clock, the process number and the
  environment; it is not a system random device, and Asmora has no call for one. Do not make
  passwords, keys or tokens with this for something that matters; the numbers are random enough
  for games, dice, sampling, shuffling, test data and simulations, and that is what the package is
  for.
* **Uniform, exactly.** `below()` and `between()` throw away the draws that would make some numbers
  a little more likely than others, and draw again. For a small range that almost never happens;
  for one of 2^62 numbers or more it can be every second time.
* **No `gaussian()`.** A normal distribution needs `log` and `cos`, and std.math has neither.
* **`unit()` is 2^-53 wide.** It never returns exactly 1.0.
* Every call of the shared generator moves one state; `random.next()` and `random.below()` are the
  same stream, in the order the program calls them.

## Tests

```
asmora test
```

Eight programs: the engine's own numbers, the ranges and their statistics, seeds from the system,
text with letters of any language, and the four mistakes that stop a program (`below(0)`, an empty range, an empty list, an empty
alphabet). Every test that prints something sets a seed first, so the expected output is the same
in every run.

## Requirements

Asmora 1.4.0 or later, Windows x64. The package is plain Asmora: no part of the compiler or of its
standard library is changed, and `#use random` is all a program needs.

## Licence

Apache License 2.0 with LLVM Exceptions, as Asmora itself: see `LICENSE`. You may use the package in
any program, also one that you sell.
