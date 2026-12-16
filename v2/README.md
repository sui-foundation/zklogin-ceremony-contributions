# zkLogin v2 ceremony

This folder is the public record of the trusted-setup ceremony for the zkLogin v2 circuit.

**Status: the ceremony closed on 2026-12-16. The audit of the closed ceremony passed. The files `ceremony.json`, `contributors.tsv`, `files.tsv`, and `audit.log` are not in this folder yet.**

The ceremony ran on Sui mainnet. Each file is stored on Walrus.
The code, the contributor instructions, and the audit tool are in
[MystenLabs/groth16-ceremony](https://github.com/MystenLabs/groth16-ceremony).

## What this folder will contain

| File | Content |
| --- | --- |
| `README.md` | This page: the summary of the ceremony and how to verify it |
| `phase1/` | How the phase-1 file was made from the Perpetual Powers of Tau, its hashes, and how to download and verify it |
| `ceremony.json` | The network, the package ID, the ceremony object ID, and the transaction digests |
| `contributors.tsv` | One row for each accepted contribution: index, name, address, contribution hash, Walrus blob ID, time |
| `files.tsv` | One row for each ceremony file: name, size, `sha256`, `b2sum`, Walrus blob ID |
| `zkLogin-v2.vkey.json` | The final verification key |
| `audit.log` | The output of the audit of the closed ceremony |

The large files are not copied into this repository. `files.tsv` gives the Walrus blob ID and the hashes of each one.

## Inputs

These values were fixed before the ceremony started.

| Item | Value |
| --- | --- |
| Circuit | zkLogin v2, built with `circom --O2`. It has 1,997,333 constraints. |
| R1CS `sha256` | `e7d9cb1336140b231d07235fee157403f3932b51fb4a1017a750fd284c3d894d` |
| R1CS `b2sum` | `bc8cdc434586a667aca8f5ab7c11ee14ece87e231570c43845a1cb0a8d82b268ed5dff1388f642476ad6c94c2f1451419e0a93ea57b8eb187163702f14af142f` |
| Phase 1 | Contribution `0086` of the Perpetual Powers of Tau, with drand round 6440000 as the final beacon, prepared at 2^28 and truncated to 2^21. Its chain has 67 contributions. See [`phase1/`](./phase1/README.md). |
| Phase 1 file | `ppot_0086_21.ptau`, Walrus blob ID `8V0atXFR_OLyOzdVtLQ9IN6H88PQmgE9YgSD7BbeqIE` |
| Phase 1 `b2sum` | `c9972d6f19100faad8382a585dac7fed6090320228c1bb0e64e32cc5689c340e4e8aeb4790eb1297649de83a798b4cebe624d9da4e74fa94d8767c4047c12a62` |

## Result

### Final keys

| Item | `zkLogin-v2.zkey` | `zkLogin-v2.vkey.json` |
| --- | --- | --- |
| Size (bytes) | 2,809,090,685 | 3,160 |
| `sha256` | `08e31378edd902b2ac272c8aab7a3571da9a30930c1ae0aef92944cd87f12681` | `43f9fd0eb679ff4aa8cfa9fe5a1b1cacdad0c4c9da808d0f74c4b71bddd502d2` |
| `b2sum` | `e8d9654a0834367e1b3dc2757ac77abefa186547b8f5b534f98a5a76895504dd673f4c5511d60b0d2d503fe6fdf08b4be0d841c2449c2ec8855f12a5380084e3` | `25bfc262ee0a900c18c344d745d9fc1e9ca97bf199ecc78a615a6e088004dd9d3a8348360d40da77bf4b3befa7a606848016795de69a50025cac7c05990c975b` |
| Walrus blob ID | `-MPuskZ1g0e8TQKvkc9HeVsn8_mA9pdHSVMD7xfWPck` | `4IovHg5wXWmmWRdKVI-DMnqN75m0gTn6lBpcwk-Oa0Q` |
| SharedBlob object ID | `0x2d43965eb6c4e157f8abcae87be0a1352ce6078fb6f82a774274f928deb82407` | `0xb8ec16b494f5d92ebd66f10035419262beb15489aa13eac8ab07d848874b1e47` |

A SharedBlob is a shared Sui object that holds a Walrus blob. Any person can fund it and extend its storage.
The ceremony object records the two SharedBlob object IDs. The audit of the closed ceremony printed the same `b2sum` values.

The proving key, `zkLogin-v2.zkey`, is not in this repository. Download it from Walrus with the Walrus CLI.
[Download](./phase1/README.md#download) on the phase-1 page shows how to install and configure the CLI.
Then compare the `b2sum` of the file with the value in the table.

```sh
walrus --context mainnet read -MPuskZ1g0e8TQKvkc9HeVsn8_mA9pdHSVMD7xfWPck --out zkLogin-v2.zkey
b2sum zkLogin-v2.zkey
```

### Ceremony

| Item | Value |
| --- | --- |
| Network | Sui mainnet |
| Move package | `0x59c61edc0603f301b0295a5d2a9ace510bd26df2c4ca64c8dc91aecc75d08a28` |
| Ceremony object | `0xed7a3922c4eb8c7efa4392b5918118ef73f865a362a54d1260c0cbbc83e6bb71` |
| Accepted contributions | 105, from 2026-11-16 to 2026-12-14 |
| Final beacon | `6001137452c8b80f16111e13a2999f6a8f7616cf94a644ede29020d126c96723`. Sui randomness drew it on-chain on 2026-12-16. It is entry 106 of the chain. |
| Creation transaction | `6jLd6BtH6TAN5KHgeQ1ZUUkCo5U58neUuSyoyLvPV3ew` |
| Start of phase 2 | `E1f9tCyu9vmqLGgDAgP35NVsqeYWm8aVmWZRbsHfUNuq` |
| Final beacon transaction | `AJrjcGdc781pm5UA6rn2P6sgKt9r9DZBZCYDvTSj3ue7` |
| Seal transaction | `J5nSFrBb6hmPvPwmXn1yF1wHB9qKPfN8RQXNypDF8q4r`. It published the final keys and closed the ceremony. |

## How to verify

The audit tool in [MystenLabs/groth16-ceremony](https://github.com/MystenLabs/groth16-ceremony) reads the ceremony object on Sui.
It downloads each file from Walrus. It checks the full chain of contributions against the R1CS and the phase-1 file.
[Verify a ceremony](https://github.com/MystenLabs/groth16-ceremony/blob/main/docs/verify-a-ceremony.md) describes each check.

You need Node.js 22, 24, or 26, Git, and the Walrus CLI.
[Download](./phase1/README.md#download) on the phase-1 page shows how to install and configure the CLI.
The audit needs 48 GB of memory and 30 GB of free disk space. It takes about 2 hours.

```sh
git clone https://github.com/MystenLabs/groth16-ceremony.git
cd groth16-ceremony
npm --prefix coordinator ci
NODE_OPTIONS=--max-old-space-size=65536 node coordinator/src/audit.js zklogin-v2
```

The check of the final proving key needs a large heap. `NODE_OPTIONS` sets the heap limit to 64 GiB.
Without it, the audit uses a limit of 16 GiB, and it stops with a heap error.

The last line of the output must be `audit OK (106 accepted contributions)`.
The 106 entries are the 105 contributions and the final beacon.
The audit also prints the `b2sum` of the final keys. They must be equal to the values in the table above.
