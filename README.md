# `python_pickle` (`Blood-Libs/python-pickle`)

Pure Blood (`v0.0.26`) safe stack-based virtual machine and serializer for **Python Pickle Protocols v0, v1, v2, v3, v4, and v5** — inspired by [`birkenfeld/serde-pickle`](https://github.com/birkenfeld/serde-pickle) `1.2.0`.

- **Zero arbitrary code execution (anti-RCE):** rejects arbitrary `GLOBAL`/`STACK_GLOBAL`/`REDUCE` and unconditionally blocks `BUILD`, `NEWOBJ`, `NEWOBJ_EX`, `INST`, and `OBJ` with `PickleError.UnsupportedGlobal`.
- **Anti-pickle-bomb DoS defenses:** configurable `max_stack`, `max_memo`, `max_items`, `max_bytes`, `max_depth`, and cycle detection stop exponential `MEMOIZE` DAG bombs, self-referential structures, and sparse `LONG_BINPUT` memory amplification.
- **Zero capabilities (`caps: []`), `0 unsafe`, `0 extern service`, zero external dependencies (`std` only).**
- **Universal targets:** Native LLVM (`x86_64`), BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).

## Modules

| Module | Scope |
|---|---|
| `consts.blood` | Complete Python Pickle v0–v5 opcode constants (`OP_PROTO`, `OP_FRAME`, `OP_MEMOIZE`, `OP_LONG1`/`OP_LONG4`, `OP_BYTEARRAY8`, etc.) |
| `value.blood` | `Value` (`None`, `Bool`, `I64`, `BigInt`, `F64`, `Bytes`, `String`, `List`, `Tuple`, `Set`, `FrozenSet`, `Dict`), `DictItem`, zero-alloc `@derive(Copy, Eq, Show)` `PickleError`, `DeOptions`, `SerOptions`, structural `Eq`, and ergonomic accessors |
| `de.blood` | Stack-based Pickle VM (`from_slice`, `from_slice_with_options`, reusable `DecodeStream` with `decode_slice`, `decode_next`, `reset_memo`, `last_protocol`) over direct `[u8]` slices, flat stack + `marks: Vec<u64>`, contiguous O(1) memo table with sparse `Map` fallback, and zero-copy move materialization |
| `ser.blood` | Binary serializer (`to_vec`, `to_vec_with_options`, `to_bytes`, `to_bytes_with_options`) for Protocols 2, 3, 4, and 5 with compact integer/string/tuple opcode selection, exact Protocol 4/5 `FRAME` length backpatching, and optional string memoization |

## Feature Parity vs. `serde-pickle 1.2.0`

| Capability | `serde-pickle 1.2.0` (Rust) | `python_pickle v0.1.0` (Blood) |
|---|---|---|
| Decode Protocols v0, v1, v2, v3, v4, v5 | Full | Full (`from_slice`, `DecodeStream`) |
| Encode Protocols v2, v3, v4 (with `FRAME`), v5 | v2 and v3 only | v2, v3, v4 (exact `FRAME`), and v5 |
| Arbitrary-precision integers (`LONG`, `LONG1`, `LONG4`) | `Value::I64` / `Value::Int(BigInt)` | `Value.I64` / `Value.BigInt(Vec<u8>)` (identical minimal 2's-comp LE) |
| `MEMOIZE` / `BINPUT` / `LONG_BINPUT` / `PUT` + `GET*` | `BTreeMap<u32, ...>` | Contiguous O(1) `Vec` + automatic sparse `Map` fallback |
| Anti-RCE guard & strict data-only mode | Allowlist + silent stand-ins | Strict allowlist (optional `strict_no_globals()`), rejects `BUILD`/`NEWOBJ*`/`INST`/`OBJ` |
| Anti-pickle-bomb DoS bounds (`max_items`/`max_bytes`/`max_stack`/`max_memo`/`max_depth`) | None | Built-in (`DeOptions`) |
| Optional string deduplication on encode | No | Built-in (`SerOptions.memoize_strings`) |
| Freestanding `wasm32-unknown-unknown` (`0` host imports) | Yes | Yes (`caps: []`, `0 unsafe`) |

## Quick Usage

### Decode Any Protocol (v0–v5) Safely

```blood
let wire: Vec<u8> = python_pickle.to_vec(
    .Dict([
        python_pickle.DictItem.new(.String("epoch"), .I64(12i64)),
        python_pickle.DictItem.new(.String("loss"), .F64(0.125f64)),
        python_pickle.DictItem.new(.String("ok"), .Bool(true)),
    ]),
    4u8,
)?
let val: python_pickle.Value = python_pickle.from_slice(wire.view_of())?
```

### Reusable `DecodeStream` & Custom Anti-DoS Limits

```blood
let opts: python_pickle.DeOptions = python_pickle.DeOptions {
    max_stack: 512u64,
    max_memo: 4096u64,
    max_items: 50_000u64,
    max_bytes: 4_194_304u64,
    allow_safe_builtins: false,
}
let vm: python_pickle.DecodeStream = python_pickle.DecodeStream.new(opts)
let v: python_pickle.Value = vm.decode_slice(payload)?
```

## Verification

```sh
blood check
blood lint
blood test --engine vm
blood test --engine native
```

## License

MIT — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
