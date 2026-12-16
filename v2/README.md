# zkLogin v2 ceremony

This folder is the public record of the trusted-setup ceremony for the zkLogin v2 circuit.
The ceremony made the Groth16 proving key and verification key of that circuit.

The ceremony ran on Sui mainnet from 2026-11-16 to 2026-12-16. It accepted 105 contributions.
A final beacon from Sui randomness ended it. The audit of the closed ceremony passed.
The final keys are secure if at least one contributor was honest.

Start here:

- Operators of a zkLogin prover: [Download the keys](#download-the-keys).
- Contributors: [Find your contribution](#find-your-contribution).
- Auditors: [Verify the ceremony](#verify-the-ceremony).

The code, the contributor instructions, and the audit tool are in
[MystenLabs/groth16-ceremony](https://github.com/MystenLabs/groth16-ceremony).

## Download the keys

The verification key is [`zkLogin-v2.vkey.json`](./zkLogin-v2.vkey.json) in this folder.

The proving key, `zkLogin-v2.zkey`, has a size of 2.8 GB. It is on Walrus, not in this repository.

1. Install and configure the Walrus CLI. [Download](./phase1/README.md#download) on the phase-1 page shows how.
   Use the Walrus CLI. The public aggregator does not serve files of this size.
2. Download the key:

   ```sh
   walrus --context mainnet read -MPuskZ1g0e8TQKvkc9HeVsn8_mA9pdHSVMD7xfWPck --out zkLogin-v2.zkey
   ```

3. Compute the hash of the key. It must be equal to the `b2sum` in [Final keys](#final-keys).

   ```sh
   b2sum zkLogin-v2.zkey
   ```

   macOS has no `b2sum`. On macOS, run `shasum -a 256 zkLogin-v2.zkey`. Compare the result with the `sha256`.

### Final keys

| Item | `zkLogin-v2.zkey` | `zkLogin-v2.vkey.json` |
| --- | --- | --- |
| Size (bytes) | 2,809,090,685 | 3,160 |
| `sha256` | `08e31378edd902b2ac272c8aab7a3571da9a30930c1ae0aef92944cd87f12681` | `43f9fd0eb679ff4aa8cfa9fe5a1b1cacdad0c4c9da808d0f74c4b71bddd502d2` |
| `b2sum` | `e8d9654a0834367e1b3dc2757ac77abefa186547b8f5b534f98a5a76895504dd673f4c5511d60b0d2d503fe6fdf08b4be0d841c2449c2ec8855f12a5380084e3` | `25bfc262ee0a900c18c344d745d9fc1e9ca97bf199ecc78a615a6e088004dd9d3a8348360d40da77bf4b3befa7a606848016795de69a50025cac7c05990c975b` |
| Walrus blob ID | `-MPuskZ1g0e8TQKvkc9HeVsn8_mA9pdHSVMD7xfWPck` | `4IovHg5wXWmmWRdKVI-DMnqN75m0gTn6lBpcwk-Oa0Q` |
| SharedBlob object ID | `0x2d43965eb6c4e157f8abcae87be0a1352ce6078fb6f82a774274f928deb82407` | `0xb8ec16b494f5d92ebd66f10035419262beb15489aa13eac8ab07d848874b1e47` |

A SharedBlob is a shared Sui object that holds a Walrus blob. Any person can fund it.
Any person can also extend its storage. The ceremony object records the two SharedBlob object IDs.
Walrus stores each ceremony file until at least 2028-10-03 (Walrus epoch 93).

## Verify the ceremony

There are three checks. The first two checks are fast. The third check repeats the full verification of the ceremony.

### Find your contribution

Your receipt file gives your contribution hash in `contributionHash`.
Find it in [`contributors.tsv`](./contributors.tsv). In this folder, run:

```sh
grep <your contribution hash> contributors.tsv
```

The [ceremony object](#ceremony) on Sui has the same hash in its `chain` field.
[Find your hash on-chain](https://github.com/MystenLabs/groth16-ceremony/blob/main/ceremonies/zklogin-v2/README.md#find-your-hash-on-chain)
shows how to check it in a Sui explorer.

### Check a file

[`files.tsv`](./files.tsv) gives the size and the hashes of each ceremony file.
It also gives the Walrus blob ID and the SharedBlob object ID of each file.

1. Download a file:

   ```sh
   walrus --context mainnet read <walrus_blob_id> --out <name>
   ```

2. Calculate the `b2sum` of the file. Compare it with the row of the file.
3. Calculate the blob ID of the file. It must be equal to the `walrus_blob_id` in the row.
   With `--n-shards 1000`, this needs no network connection. Mainnet has 1000 shards.

   ```sh
   walrus --context mainnet blob-id --n-shards 1000 <name>
   ```

### Run the full audit

The audit tool in [MystenLabs/groth16-ceremony](https://github.com/MystenLabs/groth16-ceremony) reads the ceremony object on Sui.
It downloads each file from Walrus. It checks the full chain of contributions against the R1CS and the phase-1 file.
[Verify a ceremony](https://github.com/MystenLabs/groth16-ceremony/blob/main/docs/verify-a-ceremony.md) describes each check.

You need Node.js 22, 24, or 26, Git, and the [Walrus CLI](./phase1/README.md#download).
Use a machine with 48 GB or more of memory and 25 GB of free disk space.
At its peak, the audit used 38 GB of memory. It used 21 GB of disk space.
On a server with a fast network connection, the audit took 80 minutes.

```sh
git clone https://github.com/MystenLabs/groth16-ceremony.git
cd groth16-ceremony
npm --prefix coordinator ci
NODE_OPTIONS=--max-old-space-size=65536 node coordinator/src/audit.js zklogin-v2
```

The check of the final proving key needs a large heap. `NODE_OPTIONS` sets the heap limit to 64 GiB.
Without it, the audit uses a limit of 16 GiB. The audit then stops with a heap error.

The last line of the output must be `audit OK (106 accepted contributions)`.
The 106 entries are the 105 contributions and the final beacon.
The audit also prints the `b2sum` of the final keys. They must be equal to the values in [Final keys](#final-keys).

## Ceremony facts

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
| Seal transaction | `J5nSFrBb6hmPvPwmXn1yF1wHB9qKPfN8RQXNypDF8q4r`. It recorded the final keys on-chain. It closed the ceremony. |

### Inputs

The organizer fixed these values before the ceremony started.

| Item | Value |
| --- | --- |
| Circuit | zkLogin v2, built with `circom --O2`. It has 1,997,333 constraints. |
| R1CS `sha256` | `e7d9cb1336140b231d07235fee157403f3932b51fb4a1017a750fd284c3d894d` |
| R1CS `b2sum` | `bc8cdc434586a667aca8f5ab7c11ee14ece87e231570c43845a1cb0a8d82b268ed5dff1388f642476ad6c94c2f1451419e0a93ea57b8eb187163702f14af142f` |
| Phase 1 | Contribution `0086` of the Perpetual Powers of Tau. Drand round 6440000 is its final beacon. We prepared it at 2^28 and cut it to 2^21. Its chain has 67 contributions. See [`phase1/`](./phase1/README.md). |
| Phase 1 file | `ppot_0086_21.ptau`, Walrus blob ID `8V0atXFR_OLyOzdVtLQ9IN6H88PQmgE9YgSD7BbeqIE` |
| Phase 1 `b2sum` | `c9972d6f19100faad8382a585dac7fed6090320228c1bb0e64e32cc5689c340e4e8aeb4790eb1297649de83a798b4cebe624d9da4e74fa94d8767c4047c12a62` |

## Files in this folder

| File | Content |
| --- | --- |
| `README.md` | This page |
| `phase1/` | How we made the phase-1 file, its hashes, and how to download and check it |
| `zkLogin-v2.vkey.json` | The final verification key |
| `contributors.tsv` | One row for each entry of the chain. Row 106 is the final beacon. |
| `files.tsv` | One row for each ceremony file on Walrus |

The columns of `contributors.tsv` are:

- `index`: the position in the chain, from 1 to 106.
- `name`: the name that the contributor gave.
- `address`: the Sui address that submitted the contribution.
- `contribution_hash`: the contribution hash in hexadecimal.
- `time_utc`: the on-chain time of the entry.

The `contribution_hash` of row 106 is the hash of the beacon contribution. It is not the beacon value.
The beacon value is in [Ceremony](#ceremony).

The columns of `files.tsv` are `name`, `size` (in bytes), `sha256`, `b2sum`, `walrus_blob_id`, and `shared_blob_id`.
`params-NNN.p2c` holds the compressed phase-2 parameters after entry NNN of the chain.
`params-000.p2c` holds the start parameters. `params-106.p2c` holds the final parameters.
The start-of-phase-2 transaction records the SharedBlob of `params-000.p2c`.

## Acknowledgement

We thank all contributors. These are the names that the contributors gave, in alphabetical order.
One contributor stayed anonymous.

```text
01node (01NODE)
0xAN (Nodes.Guru)
0xzoz (TPT)
Adrian Hamelink
Aftermath
Alberto Sonnino (Mysten Labs & UCL)
Aniket Kate (Mysten Labs)
anon-xrjz
ApeStake
Astro-Stakers
Asymmetric Research
BartestneT
benriva
Blockscope
BlockVision
Brendan J (Sui Foundation)
Brightlystake Ltd
Bucket Protocol
Chainbase
ChainIDE
Chainode Tech
Coinage x DAIC
ContributionDAO
Damir S (MystenLabs)
Dario Russi (Mysten Labs)
Deepak
DSRV
Encapsulate
Ethan (Haedal Protocol)
Everstake (Everstake, Inc)
Fan Zhang (Yale University)
Forbole
Foteini (George Mason University and Mysten Labs)
FP Validated (Four Pillars)
Gabe Perez
Galaxy Digital
Geo (Cetus)
George Digkas (MystenLabs)
GiveRep
H2O Nodes
HashKey Cloud
Hossein Khoshtaghaza (Republic)
iBriz.ai
James
Jin (B-Harvest)
JJ
John Naulty (Mysten Labs)
Jonas Lindstroem
jvo (Mysten Labs)
jw (Mysten Labs)
Karl Wuest (Mysten Labs)
Karrier One
KiligLab
Kushal Babel
Lefteris Kokoris-Kogias (Mysten Labs)
Lofi The Yeti
Luganodes
Luke (Mysten Labs)
LumiWave
m3diumrare (proofgroup)
Maddy Asnaashari (Mysten Labs)
Mahdi
Markus
Miso Labs
Moonlet
MRGN
Natsai
Nelrann (BigBrain Labs)
Nico (MIDL.dev)
Node (Shinlabs)
Nodeinfra
NODERS
NodeXpert
Omnistake
P-OPS Team
P2P.ORG
Peeranha
Petr (Ruby Nodes)
Philip Glazman
Philipp Jovanovic (University College London)
ProStaking
QuantNode
Scallop
SDL (Staking Defense League)
Siddharth Sharma (Mysten Labs)
smiz (Mysten)
Stakely
Staketab
Stakin by The Tie
StakingCabin
Stardust Staking
Stefanos Chaliasos (zksecurity)
Studio Mirai
Suiet
Swyke
SynergyNodes
t2000
Theodore (Mysten Labs)
Tom Harbert (Mysten Labs)
Triton One
TrustedPoint
Vincagame (n1stake)
Yan Ji (Chainlink Labs)
ZKV
```
