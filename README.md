# rattle-aeskw

RFC 3394 `AES-128/192/256-KW` & RFC 5649 `AES-KWP` key wrap with padding (verified against RFC 3394 §4.1 & RFC 5649 §6 vectors) — part of the `PraxisGrove` Pure-Rattle extended standard library (`rattle-stdx`).

## Targets

- `//rattle_aeskw`: Pure-Rattle library targeting `x86_64-linux`.
- `//rattle_aeskw_test`: Production-grade unit test suite.
- `formal/src/Lib.antt`: Mechanized AnTT formal verification suite (checked by both `antt` fast kernel and `antt-core` Aeneas-proved kernel).

## License

Apache-2.0
