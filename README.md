# derive-counters

Rust derive macro that generates counter methods for the numeric and atomic fields of a struct.

Methods generated for each field:

| Method                | Does                 |
| --------------------- | -------------------- |
| `inc_<field>()`       | Adds one             |
| `dec_<field>()`       | Subtracts one        |
| `add_<field>(amount)` | Adds the amount      |
| `sub_<field>(amount)` | Subtracts the amount |
| `set_<field>(value)`  | Sets the value       |
| `get_<field>()`       | Returns the value    |

| Field type | Receiver    | Types                                                                                                   |
| ---------- | ----------- | ------------------------------------------------------------------------------------------------------- |
| Atomic     | `&self`     | `AtomicU8` to `AtomicU64`, `AtomicUsize`, `AtomicI8` to `AtomicI64`, `AtomicIsize`, `AtomicU128` and `AtomicI128` from `portable-atomic`, `AtomicF32` and `AtomicF64` from `atomic_float` |
| Numeric    | `&mut self` | `u8` to `u128`, `usize`, `i8` to `i128`, `isize`, `f32`, `f64`                                          |

Atomic methods use relaxed ordering. Other field types get no methods.

Integer methods saturate: `dec_` on 0 stays 0.

## Install

```toml
[dependencies]
derive-counters = { git = "https://github.com/dinhani/rust-derive-counters", tag = "v0.1.0" }
```

## Usage

```rust
use std::sync::atomic::AtomicU64;

use derive_counters::Counters;

#[derive(Default, Counters)]
struct Totals {
    scanned: AtomicU64,
    failed: AtomicU64,
    saved: AtomicU64,
}

let totals = Totals::default();
totals.inc_scanned();
totals.add_saved(1024);
println!("{}", totals.get_saved());
```

## Groups

`#[counters(group(name = <name>))]` adds a field to a group. Repeat it to add the field to more groups.

Each group gets `inc_group_<name>`, `dec_group_<name>`, `add_group_<name>`, `sub_group_<name>` and `set_group_<name>`, which update every counter in the group.

A group needs two or more counters of the same type.

```rust
#[derive(Default, Counters)]
struct Totals {
    #[counters(group(name = scans))]
    scanned: AtomicU64,
    #[counters(group(name = scans))]
    platform_scanned: AtomicU64,
}

totals.inc_group_scans();
// get_scanned() == 1, get_platform_scanned() == 1
```
