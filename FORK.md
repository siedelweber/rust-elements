# Fork record

This `patch-1f720fe9` branch is a linear series above upstream `1f720fe9d4e0570bd4dbc5b00f6bba768c7efb0c`.

## Carried series

- `2899a8aed9f1912467407e30a19e7aaf84815473` ports `src/` and `Cargo.toml` to bitcoin 0.33.0-beta and secp256k1-zkp 0.12.0, keeping one compatible set of git sources and updating the public script, PSET, pegin, error and zero-commitment surfaces.
- `b742146829bec1f5342740dc029546d3f6288b6a` pins zkp to its fixed-generator revision, avoiding a second source of its linked sys crate.
- `36719f33a5e91150c203fb5492a4187b9d24bc0a` pins secp and sys to one fork source, aligns the bitcoin and zkp pins, and maps typed parsing errors back to the existing public variants in `src/address.rs`, `src/confidential/nonce.rs` and `src/taproot.rs`.
- `2c5c968f8091bef7e6bc5e9119ef5ccac49d4a84` moves secret blinding factors into owned `SecretTweak` wrappers, borrows them at proof boundaries and removes implicit copies and formatting from secret-bearing types in `src/confidential/`, `src/blind.rs` and `src/schnorr.rs`.
- `de22a6034defcc19fdeb1555f8b9fb85d0bf24c2` erases scoped factor, message and nonce arrays after use and borrows retained secrets in blinding and PSET paths; `TxOut::unblind` erases the rewound opening message after parsing it.
- `d3829e738ed174a8a5bf313b177fb9ef5f1e534b` erases factor arithmetic and human-readable serialization temporaries without changing their wire values; `src/confidential/asset.rs` and `src/confidential/value.rs` hold the serialization paths.
- `18a37771e1dea2b008e752541afbac7aef7c614c` re-pins the bitcoin packages in `Cargo.toml` and `Cargo-recent.lock` to their series rebased on upstream master; no Rust source changes.
- `5e8630c8dd8fafcd00a69f7c49df13b6f3bd959f` moves the secp256k1, zkp and bitcoin source pins together to their current fork series, keeping one source per package in `Cargo.toml` and `Cargo-recent.lock`.

## Source and notices

This repository contains Rust sources and no bundled secp256k1 or zkp C tree; `Cargo.toml` pins the separate secp, zkp and rust-bitcoin forks at `8e970eb7d90277a67349b8e35c472e2c62da0973`, `616c6138d37163b409a67b36cf61f81573f966cc` and `e3cc0b028a6017e88b9eaeff6adabc51a672ecb5`, revisions on those forks' branches; the record each of those branches carries describes its sources and patches.

The root `LICENSE` and `Cargo.toml` state CC0-1.0; source-local notices remain with their files.

## Limits

The clears described here cover named local values on ordinary exits, not compiler-created copies or unwinding; returned secrets and serialized text belong to their callers.

`src/confidential/nonce.rs` consumes its SHA256d engine while hashing the Diffie-Hellman input, leaving that engine's buffered bytes outside the reachable erasure helper.
