<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/2a126fac-1adf-4213-87c2-8128c0923a0f">
    <img src="https://github.com/user-attachments/assets/652902bc-0535-4db7-a315-08615803b48a" alt="Kyrbeis logo: a stone pillar with three carved lines, a chisel and an amber wax seal on its capstone" width="140" height="202">
  </picture>
  <br>
  Kyrbeis digests
</h1>

<p align="center"><b>The public copy of every Kyrbeis digest, kept outside the database so nobody can quietly rewrite history.</b></p>

<p align="center"><a href="LICENSE"><img src="https://img.shields.io/badge/data-CC0%201.0-2a55bd?style=flat-square" alt="CC0 1.0"></a> <a href="https://github.com/alienx5499/Kyrbeis"><img src="https://img.shields.io/badge/written%20by-Kyrbeis-14161c?style=flat-square" alt="Written by Kyrbeis"></a> <a href="https://opentimestamps.org"><img src="https://img.shields.io/badge/anchored%20with-OpenTimestamps-e0a43a?style=flat-square" alt="Anchored with OpenTimestamps"></a></p>

- **Kyrbeis:** https://github.com/alienx5499/Kyrbeis
- **Live site:** https://kyrbeis.vercel.app
- **API:** https://kyrbeis.onrender.com
- **Video (under 3 minutes):** https://youtu.be/FoizhpcAelg

[Kyrbeis](https://github.com/alienx5499/Kyrbeis) is a tamper-evident ledger built with Kiro for Kiroween 2026. Every digest its API issues is written to Postgres and to this repository. A digest is the root of the ledger's RFC 6962 Merkle tree at a given size.

Because this copy lives outside the database, even someone with full access to Postgres cannot change history without it showing here. Kyrbeis's `verify` compares the database with this mirror on every run, and each digest is also anchored in a Bitcoin block through OpenTimestamps. To hide an edit, someone would have to change all three, and the Bitcoin one cannot be changed.

The Kyrbeis API writes to this repository on its own. Nothing here is edited by hand.

![An illustrated quarry town map: Agent Witness, Invoice Trail and kyrbeis-mcp feed kyrbeis-api, which writes to the kyrbeis-ledger pillar and Postgres; kyrbeis-anchoring carries seals to OpenTimestamps and Bitcoin; kyrbeis-mirror copies to a public git mirror; kyrbeis-verification checks it all](https://github.com/user-attachments/assets/875477c1-3d9d-4f2b-8c84-6961b6902909)

<p align="center"><i>This repository is the public git mirror in the map: kyrbeis-mirror writes here.</i></p>

## What is in here

Each ledger has one file and one folder, both named by the ledger's id:

| Path | What it holds |
|---|---|
| `<ledger-id>.jsonl` | One line per digest, in the order they were issued |
| `<ledger-id>/<tree_size>.ots` | The OpenTimestamps receipt for the digest at that tree size |

Each line of a `.jsonl` file looks like this:

```json
{"ledger":"dc730062-3e0a-4fc3-a62b-5f1fa626527d","digest_id":"a6c4bb5a-d365-4cc6-9ae0-30ef8391007a","tree_size":7,"root":"cd26d26b...","issued_at":"2026-11-20T20:32:45Z"}
```

| Field | Meaning |
|---|---|
| `ledger` | The ledger id |
| `digest_id` | The digest's id in the Kyrbeis API |
| `tree_size` | How many revisions the Merkle tree covered |
| `root` | The Merkle root, hex encoded |
| `issued_at` | When the digest was issued, in UTC |

## Check it yourself

Compare a line here with what the live API reports for the same ledger:

```sh
curl -s https://kyrbeis.onrender.com/ledgers/<ledger-id>/digests
```

Check a receipt against Bitcoin with the [OpenTimestamps client](https://github.com/opentimestamps/opentimestamps-client). Each receipt stamps the digest's root:

```sh
ots verify -d <root> <ledger-id>/<tree_size>.ots
```

The [Kyrbeis README](https://github.com/alienx5499/Kyrbeis#check-it-yourself) walks through the full check: the digests, an inclusion proof, the Bitcoin anchor and a complete verification.

## License

The data in this repository is dedicated to the public domain under [CC0 1.0](LICENSE).
