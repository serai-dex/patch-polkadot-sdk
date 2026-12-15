# Fixes for the `polkadot-sdk`

- `core-futures`: Patches `futures` to not have its default features (`std`)
  enabled, fixing no-`std` builds of `sp-core`.

- `sc-basic-authorship`: Has `sc-basic-authorship` check if an extrinsic was
  mandatory before checking if resources were exhausted. Then, if a mandatory
  extrinsic is ever flagged as exhausting resources, it panics as intended
  instead of being dropped as if non-mandatory.

- `tracing-subscriber-ansi-colors`: Enables ANSI color codes in
  `tracing-subscriber`, without having to pin to an old version.

- `useless_deprecated`: Allows a `useless_deprecated` instance which causes a
  compilation error by default. While the deprecation noticed could be removed,
  or 'fixed' by moving it, this is the path of least resistance.
