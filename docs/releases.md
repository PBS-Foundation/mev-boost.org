---
sidebar_position: 17
title: Releases
keywords: [releases, changelog, versions, updates, v1.13-alpha1, v1.12, v1.11, v1.10, v1.9]
---

# Releases

Releases from now onward are published by the [PBS Foundation](https://github.com/PBS-Foundation/mev-boost/releases). [github.com/flashbots/mev-boost](https://github.com/flashbots/mev-boost) moved to the [PBS Foundation](https://github.com/PBS-Foundation/mev-boost).

## v1.13-alpha1

:::warning
This is an **alpha** for the Hoodi testnet. It adds support for the upcoming Glamsterdam upgrade (Gloas / ePBS). Do not run it on mainnet.
:::

- **Release**: [v1.13-alpha1](https://github.com/PBS-Foundation/mev-boost/releases/tag/v1.13-alpha1)
- **Docker Hub**: `pbsfndn/mev-boost:1.13a1`
- **GHCR**: `ghcr.io/pbs-foundation/mev-boost:1.13a1`
- **Full Changelog**: [v1.12.0...v1.13-alpha1](https://github.com/PBS-Foundation/mev-boost/compare/v1.12.0...v1.13-alpha1)

This is the first release published by the PBS Foundation, which now maintains MEV-Boost (previously `flashbots/mev-boost`). Images for earlier releases remain at `flashbots/mev-boost`.

### Features

- Support for the Gloas (ePBS) builder API: `getExecutionPayloadBid`, `submitBuilderPreferences`, and `submitSignedBeaconBlock` ([#914](https://github.com/PBS-Foundation/mev-boost/pull/914))
- A relay's `auth_data` defaults to its hostname. A custom value can be set per relay with `auth_data` in the YAML config. Every relay in a relay set needs a distinct `auth_data`.
- Legacy endpoints (`getHeader`, `getPayload`, `registerValidator`) are unchanged.

### Enhancements

- Repository moved to the PBS Foundation. Docker images are published to Docker Hub (`pbsfndn/mev-boost`) and GHCR (`ghcr.io/pbs-foundation/mev-boost`) ([#919](https://github.com/PBS-Foundation/mev-boost/pull/919))

## v1.12

- **Docker Image**: `flashbots/mev-boost:1.12`
- **Full Changelog**: [v1.11...v1.12](https://github.com/PBS-Foundation/mev-boost/compare/v1.11...v1.12)

**🚀 New Feature: Relay Multiplexing**

This release allows validators to be grouped into **mux groups**, each with their own relay set, timeouts, and timing game configurations via a global config file. This enables node operators running multiple validator sets to route `getHeader` requests to different relays per group.

### Example Configuration

```yaml
mux:
  - id: "lido"
    validator_pubkeys:
      - "0x8a1d7b..."
    timeout_get_header_ms: 900
    late_in_slot_time_ms: 1500
    relays:
      - url: https://0xpubkey@lido-relay.example.com
        enable_timing_games: true
          target_first_request_ms: 200
          frequency_get_header_ms: 100

  - id: "rocket-pool"
    validator_pubkeys:
      - "0x8d1d7b..."
    relays:
      - url: https://0xpubkey@rocketpool-relay.example.com
```

Docs and example config can be found [here](https://github.com/PBS-Foundation/mev-boost/blob/develop/config.example.yaml).

## v1.11

### Features

- **Timing games for bid optimization**: allows configuring timing games for `getHeader` calls to optimize bid selection ([#839](https://github.com/PBS-Foundation/mev-boost/pull/839))

### Enhancements

- Add `--log-color` flag for colored text output in logs ([#871](https://github.com/PBS-Foundation/mev-boost/pull/871))
- Update latency metrics from microseconds to milliseconds ([#877](https://github.com/PBS-Foundation/mev-boost/pull/877))

### Bug Fixes

- Metrics: use Prometheus-standard `le` (less than or equal) labels ([#876](https://github.com/PBS-Foundation/mev-boost/pull/876))

## v1.10

:::warning
This was a required update for the Fusaka upgrade (epoch [411392](https://github.com/ethereum/consensus-specs/pull/4689), Dec 3, 2025).
:::

**Docker Image**: [`flashbots/mev-boost:1.10`](https://hub.docker.com/layers/flashbots/mev-boost/1.10/images/sha256-2367b08cc5e9bc4d46c944d909326d985d6222228bfa4c1207afaeb2e1fdafe2)

### Features

- Support for the **Fusaka** release
- Support for the new [GetPayloadV2 API](https://github.com/ethereum/builder-specs/pull/123)
- Support for **Prometheus Metrics**
- Support for an [X-Timeout-Ms](https://github.com/ethereum/builder-specs/pull/131) header in `getHeader` requests

### Enhancements

- Update all dependencies to their latest versions
- Fix a bug with parsing custom genesis time
- Fallback to `getPayloadV1` API if the `getPayloadV2` API fails
- Add JSON Content-Type for relay `getPayload` if the relay doesn't support SSZ
- Change no-bid-found log level to debug

## v1.9

### Features

- Add support for the **Pectra** upgrade
- Add support for **SSZ encoded messages**
- Add support for **RISC-V** platforms

### Enhancements

- Build with Go 1.24
- Update all dependencies to their latest versions
- Split core functionality into more files for improved organization
- Add `HeaderDateMilliseconds` for improved request timing tracking
- Re-add support for past upgrades (Bellatrix and Capella)
- Remove support for relay monitors
