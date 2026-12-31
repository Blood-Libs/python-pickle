# Changelog

All notable changes to `python_pickle` (`Blood-Libs/python-pickle`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Opcode Constants (`consts.blood`):**
  - Full Python Pickle v0, v1, v2, v3, v4, and v5 opcode definitions (`PROTO`, `FRAME`, `STOP`,
    `MARK`, `POP`, `POP_MARK`, `DUP`, singletons, numeric opcodes, string/bytes/bytearray opcodes,
    container opcodes, memo opcodes, and guarded global/object opcodes).
- **Value Model, Error Taxonomy & Options (`value.blood`):**
  - `Value` supporting `None`, `Bool`, `I64`, `BigInt(Vec<u8>)` (canonical minimal signed
    two's-complement little-endian bytes), `F64`, `Bytes`, `String`, `List`, `Tuple`, `Set`,
    `FrozenSet`, and order-preserving `Dict(Vec<DictItem>)`.
  - Zero-allocation `@derive(Copy, Eq, Show)` `PickleError` (`UnexpectedEof`, `InvalidOpcode`,
    `UnsupportedProtocol`, `StackUnderflow`, `MissingMark`, `InvalidMemoIndex`, `InvalidUtf8`,
    `InvalidInt`, `InvalidFloat`, `RecursionLimit`, `UnsupportedGlobal`, `TrailingBytes`,
    `MemoryLimit`).
  - Configurable `DeOptions` (`max_stack`, `max_memo`, `max_items`, `max_bytes`, `max_depth`,
    `strict_trailing`, `decode_strings`, `allow_safe_builtins`) and `SerOptions`.
- **Safe Stack-Based Pickle VM (`de.blood`):**
  - Complete Protocol 0–5 decoder (`from_slice`, `from_slice_with_options`, reusable `DecodeStream`
    with `decode_slice`, `decode_next`, `reset_memo`, and `last_protocol`).
  - Direct `[u8]` slice reading, flat value stack + `marks: Vec<u64>` index stack, O(1) contiguous
    memo table with automatic sparse `Map` fallback, and zero-copy move materialization for
    unshared memo slots.
  - Strict anti-RCE guard rejecting arbitrary globals and all object construction opcodes
    (`BUILD`, `NEWOBJ`, `NEWOBJ_EX`, `INST`, `OBJ`), plus full anti-pickle-bomb defenses against
    exponential `MEMOIZE` DAGs and self-referential cycles.
- **Pickle Binary Serializer (`ser.blood`):**
  - `to_vec`, `to_vec_with_options`, `to_bytes`, `to_bytes_with_options` supporting Protocols 2, 3,
    4 (with exact 8-byte LE `FRAME` length backpatching), and 5, compact opcode selection, batched
    `APPENDS`/`SETITEMS`/`ADDITEMS`, and optional string memoization.
- **Verification Suite (`de_tests.blood`, `ser_and_property_tests.blood`):**
  - 39 tests covering all 6 protocols (`v0..v5`), every opcode family, shared memo DAGs & late
    mutation, multi-object `DecodeStream`, anti-RCE rejection, exponential `MEMOIZE` pickle bombs,
    self-referential cycles, all anti-DoS limits, Protocol 2/3/4/5 round-trips, and `std.Tape`
    property-based round-trip and zero-trap fuzz suites.
