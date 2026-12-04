# Ferestre 0.1.32

Syncs the `Chipi-Chapa-Corp/ferestre` fork with upstream Ferestre 0.1.30 and
updates the bundled `Chipi-Chapa-Corp/xodus` client. Pairs with upstream
runtime `11.0.20261202.1`.

- Fixes HTTP 401 `InvalidDeviceToken` errors when refreshing the Xbox library
  or acquiring Store licenses on accounts issued `delegationcompact` device
  tickets (from `icex/xodus` `fix/store-device-ticket`, Refs
  [`icex/ferestre#56`](https://github.com/icex/ferestre/issues/56)).
- Requires a usable STS credential before saving an Xbox sign-in so an
  incomplete sign-in cannot be stored (from
  [`icex/xodus#3`](https://github.com/icex/xodus/pull/3)).
- Turns fsync off (`PROTON_NO_FSYNC=1`) when the runtime cannot open
  `/dev/ntsync`, preventing .NET games from closing at launch on systems
  without ntsync (from
  [`icex/ferestre#59`](https://github.com/icex/ferestre/pull/59)).
- Preserves the RuneScape: Dragonwilds generated recipe and prefix across
  runs and updates runtime pins for XUser device association registration
  (from [`icex/ferestre#54`](https://github.com/icex/ferestre/pull/54) and
  [`icex/ferestre#55`](https://github.com/icex/ferestre/pull/55)).
- Keeps the OpenSSL-compatible XAL / pure-Rust Secret Service keyring and
  pipelined parallel range download changes in `Chipi-Chapa-Corp/xodus`.

Chipi-Chapa-Corp signs this launcher release. Runtime and neural rendering
packages continue to use upstream Ferestre releases and signatures.
