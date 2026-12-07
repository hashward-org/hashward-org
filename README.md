<img src="assets/banner.png" alt="Hashward" width="100%">

**Quantum-safe vaults on Robinhood Chain.** Funds and admin rights that answer only to hash-based Lamport one-time keys, which a quantum computer can't forge. Live on mainnet, every contract verified.

[Website](https://www.hashward.org) · [Evidence](https://www.hashward.org/evidence) · [Developers](https://www.hashward.org/developers) · [Limitations](https://www.hashward.org/limitations) · [X](https://x.com/hashwardorg)

### Repositories

| | |
| --- | --- |
| [hashward-contracts](https://github.com/hashward-org/hashward-contracts) | Vaults, vault v2, admin controllers and agent accounts, in Solidity with Foundry tests |
| [hashward-sdk](https://github.com/hashward-org/hashward-sdk) | TypeScript library and `hashward` command line: send, queue, verify any signature |
| [lamport-keccak](https://github.com/hashward-org/lamport-keccak) | The signature scheme: specification, reference implementations, test vectors |
| [pq-chain-tracker](https://github.com/hashward-org/pq-chain-tracker) | Where 22 blockchains stand on post-quantum signatures, every entry sourced |

### What's live

- **Vault** and **vault v2**: daily allowances, a public queue for big moves, guardians, batch sends, sign-in to apps
- **Admin controller**: a contract's owner rights behind one-time keys, every privileged call waiting in public
- **Agent accounts**: an AI agent spends inside an exact allowlist, caps and an expiry set by a Lamport key
- **Contract inspector**: who can change any contract on 7 networks, followed to the key at the end
- **Exposure scan** and the **Q-Day Tripwire**

Unaudited: every vault holds at most 0.1 ETH until an outside review. Security reports: [private advisory](https://github.com/hashward-org/hashward-contracts/security/advisories/new).
