---
sidebar_position: 2
title: How It Works
keywords: [PBS, proposer-builder separation, MEV, architecture, block flow, design]
---

# How MEV-Boost Works

## Background

MEV is a centralizing force on Ethereum. Unattended, the competition for MEV opportunities leads to consensus security instability and permissioned communication infrastructure between traders and block producers. This erodes neutrality, transparency, decentralization, and permissionlessness.

Proposer/block-builder separation (PBS) was initially proposed by Ethereum researchers as a response to the risk that MEV poses to decentralization of consensus networks. They have suggested that uncontrolled MEV extraction promotes economies of scale which are centralizing in nature, and complicate decentralized pooling.

The Gloas fork enshrines [proposer/builder separation](https://ethresear.ch/t/two-slot-proposer-builder-separation/10980) in the Ethereum protocol itself (ePBS) to further harden its trust model. MEV-Boost keeps working after Gloas, see [After Gloas (ePBS)](#after-gloas-epbs).

Read more in [Why run MEV-Boost?](https://writings.flashbots.net/writings/why-run-mevboost/) and in the [Frequently Asked Questions](https://github.com/PBS-Foundation/mev-boost/wiki/Frequently-Asked-Questions).

## What is MEV-Boost?

`mev-boost` is open source middleware run by validators to access a competitive block-building market. MEV-Boost is an initial implementation of [proposer-builder separation (PBS)](https://ethresear.ch/t/proposer-block-builder-separation-friendly-fee-market-designs/9725) for proof-of-stake (PoS) Ethereum.

With MEV-Boost, validators can access blocks from a marketplace of builders. Builders produce blocks containing transaction orderflow and a fee for the block proposing validator. Separating the role of proposers from block builders promotes greater competition, decentralization, and censorship-resistance for Ethereum.

## Architecture

PoS node operators must run three pieces of software: a **validator client**, a **consensus client**, and an **execution client**. MEV-Boost is a sidecar for the beacon node — a separate piece of open source software, which queries and outsources block-building to a network of builders.

![MEV-Boost Integration Overview](/img/mev-boost-integration-overview.png)

### Block Flow

1. **Block builders** prepare full blocks, optimizing for MEV extraction and fair distribution of rewards. They submit their blocks to relays.
2. **Relays** aggregate blocks from multiple builders in order to select the block with the highest fees.
3. **MEV-Boost** can be configured by a validator to connect to multiple relays.
4. The **consensus layer client** of a validator proposes the most profitable block received from MEV-Boost to the Ethereum network for attestation and block inclusion.

### Block Proposal Flow

```mermaid
flowchart LR
    B[Builders] -->|submitBlock| R[Relays]
    R -->|bids| MB[MEV-Boost]
    MB -->|best header| CL[Consensus Client]
    CL -->|signed blinded block| MB
    MB -->|signed blinded block| R
    R -->|full payload| MB
    MB -->|full payload| CL
    CL -->|broadcast| N((Ethereum Network))
```

### Sequence Diagram

```mermaid
sequenceDiagram
    participant CL as Consensus Client
    participant MB as MEV-Boost
    participant R as Relays
    participant B as Builders

    Note over CL,B: 1. Validator Startup
    CL->>MB: registerValidator
    MB->>R: registerValidator

    Note over CL,B: 2. Wait for Slot
    B->>R: submitBlock (with bid)
    CL->>MB: getHeader
    MB->>R: getHeader (to all relays)
    R-->>MB: bid responses
    MB->>MB: verify & select best bid
    MB-->>CL: best execution payload header

    Note over CL,B: 3. Block Proposal
    CL->>CL: sign header
    CL->>MB: submitBlindedBlock
    MB->>R: submitBlindedBlock
    R->>R: validate signature
    R-->>MB: full execution payload
    MB-->>CL: full block
    CL->>CL: broadcast block
```

### After Gloas (ePBS)

The flow above is the pre-Gloas builder API. From the Gloas fork, the proposer commits to a builder's signed execution payload bid in its beacon block, and the winning builder reveals the payload afterwards:

1. The **validator client** lists a builder entry per relay, each pointing at MEV-Boost with that relay's `auth_data`.
2. The **beacon node** sends one bid request per entry. **MEV-Boost** checks the proposer's signature and forwards each request to the one relay whose `auth_data` matches.
3. The **beacon node** compares the bids, signs a block committing to the best one, and sends it back. MEV-Boost passes the signed block to the relays, and the winning builder reveals the payload.

```mermaid
flowchart LR
    CL[Consensus Client] -->|bid request per relay| MB[MEV-Boost]
    MB -->|matched by auth_data| R[Relay]
    R -->|signed bid| MB
    MB -->|signed bid| CL
    CL -->|signed beacon block| MB
    MB -->|signed beacon block| Rs[All relays]
    CL -->|broadcast| N((Ethereum Network))
```

See [Gloas (ePBS)](./gloas) for setup and details.

## Who Can Run MEV-Boost?

MEV-Boost is a piece of software that any PoS Ethereum node operator (including solo validators) can run as part of their Beacon Client software. It is compatible with any Ethereum consensus client.

See also:
- [MEV-Boost Docker images](https://hub.docker.com/r/flashbots/mev-boost) through v1.12. Newer images are published at [pbsfndn/mev-boost](https://hub.docker.com/r/pbsfndn/mev-boost).
- [MEV-Boost Wiki](https://github.com/PBS-Foundation/mev-boost/wiki)
- [Builder API Specification](https://ethereum.github.io/builder-specs)

## Security

A MEV-Boost security assessment was conducted on 2022-06-20 by [lotusbumi](https://github.com/lotusbumi). There is an active bug bounty program with rewards up to **$25,000 USD** for critical vulnerabilities. See the [Security & Bug Bounty](./security) page for full details.

## API

MEV-Boost implements the latest [Builder Specification](https://github.com/ethereum/builder-specs), including the Gloas (ePBS) endpoints. See the [API Reference](./api-reference) for endpoint documentation and request flow diagrams.
