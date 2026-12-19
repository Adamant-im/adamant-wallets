# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

## [2.8.0] - 2026-12-19

### Added

- Added optional `minVersion` to the OpenAPI `Service` schema
- Added IP fallback `167.86.99.198` for the `dschubba.adm.im` node
- Added IP fallback `159.69.31.136` for the `bid.adamant.im` node
- Added IP fallback `46.4.37.157` for the `lake.adamant.im` node

### Changed

- Raised the minimum ADAMANT Node API version to `0.10.0` for mainnet, testnet, and Tor nodes (from `0.8.0` for mainnet and Tor and from `0.9.0` for testnet), so ADAMANT apps use only nodes that support `includeDirectTransfers` chat queries and typed WebSocket subscriptions
- Set the minimum IPFS service API version to `0.1.0` for mainnet, testnet, and Tor `ipfsNode` services
- Updated the endless node IP fallback to `169.58.72.175`
- Updated the testnode1 IP fallback to `167.86.99.198`
- Updated the testnode3 IP fallback to `167.86.113.240`
- Moved the `bid.adamant.im` node to a new host (`159.69.31.136`); its URL is unchanged
- Moved the `sunshine.adamant.im` node, which `sunshine.bbry.org` proxies, to a new host (`195.26.255.137`); the `sunshine.bbry.org` URL and its `alt_ip` are unchanged
- Moved the `ipfs1test.adamant.im` IPFS test node to a new host (`195.26.255.137`); its URL is unchanged
- Moved the `lake.adamant.im` node and its Tor endpoint to the ADAMANT node on `46.4.37.157`
- The `ethnode2.bbry.org` proxy now forwards to `ethnode3.adamant.im`; its URL and `alt_ip` are unchanged
- Marked the remaining Ethereum Tor node (`rekynxik…onion`) as having an index
- Moved the `ipfs6.adamant.business` IPFS node and its Tor endpoint to a new host (`195.201.242.108`); its URL is unchanged and its `alt_ip` is now `http://195.201.242.108:44100`
- Moved the `dashnode1.adamant.im` Dash node and its Tor endpoint to a new host (`195.201.242.108`); its URL is unchanged and its `alt_ip` is now `http://195.201.242.108:44101`; the `dashnode1.bbry.org` proxy forwards to the new host
- Moved the `info2.adm.im` rates service and its Tor endpoint to a new host (`195.26.255.137`); its URL is unchanged and its `alt_ip` is now `http://195.26.255.137:33088`
- Moved the `tauri.adm.im` node and its Tor endpoint to the ADAMANT node on `169.58.146.140`; its URL is unchanged and its `alt_ip` is now `http://169.58.146.140:36666`
- Moved the `ipfs2test.adamant.im` IPFS test node to a new host (`62.72.43.66`); its URL is unchanged
- Moved the `tegmine.adm.im` node to the ADAMANT node on `147.93.131.80`; its URL is unchanged and its new `alt_ip` is `http://147.93.131.80:36666`

### Removed

- Removed retired `dashnode2.bbry.org` and `currencyinfo2.bbry.org` proxy endpoints
- Removed the retired `ethnode2.adamant.im` Ethereum node and indexer and its Tor endpoint (`jpbrp6xa…onion`)
- Removed the retired `btcnode1.adamant.im` Bitcoin node and indexer and its Tor endpoint (`cc6ibzkf…onion`)
- Removed the retired `node2.blockchain2fa.io` ADAMANT node
- Removed the retired `dashnode2.adamant.im` Dash node and its Tor endpoint (`eq2blda4…onion`)
- Removed the retired `lake.bbry.org` ADAMANT node proxy and the `currencyinfo1.bbry.org` rates proxy
- Removed the retired Tor3 ADM node (`37g5to…onion`)
- Removed the ADAMANT testnet node `http://81.0.247.181:36667` because its public API returns `API access denied`

## [2.7.0] - 2026-08-01

### Changed

- Updated Bitcoin node and indexer IP fallbacks for the new `btcnode1` host
- Updated Dogecoin node and indexer IP fallbacks for the migrated `dogenode2` host
- Added deterministic node and service endpoint validation to the repository validation suite
- Updated Prettier and lint-staged to their latest compatible releases
- Updated the pinned pnpm version from 10.11.0 to 11.18.0

### Removed

- Removed retired `btcnode1.bbry.org`, `dogenode2.bbry.org`, `ethnode3.bbry.org`, and `ipfs6.bbry.org` proxy endpoints

## [2.6.0] - 2026-06-27

### Added

- Added ADAMANT testnet metadata with dedicated testnet nodes, explorers, services, health checks, minimum API version, and node time correction
- Added service descriptions and endpoint groups for ADAMANT info services, IPFS nodes, Bitcoin indexers, Dogecoin indexers, and Ethereum indexers
- Added DOGE indexer metadata and Tor DOGE indexer endpoints
- Added Tor metadata for additional ADAMANT Currencyinfo services and node links
- Added `displayName` metadata for nodes and services
- Added `balanceCheckInterval`, `balanceCheckIntervalNewAccount`, and `balanceValidInterval` metadata and schema documentation
- Added message sending timeout metadata and schema documentation.
- Added `increasedGasPricePercent` metadata for higher-priority Bitcoin and Ethereum-like transfers
- Added Klayr metadata, nodes, services, and icons during the dev branch history
- Added ADAMANT AI agent operating instructions and markdownlint configuration

### Changed

- Updated ADAMANT, Bitcoin, Dogecoin, Ethereum, IPFS, and Currencyinfo node and service endpoint lists
- Updated alternative IP fallbacks for ADAMANT, Dogecoin, IPFS, and service endpoints
- Increased Ethereum `cryptoTransferDecimals` from `6` to `8`
- Increased service health check thresholds for IPFS and rates-info services
- Changed default visibility and ordinal levels for multiple assets, including ERC20 tokens
- Refined Bitcoin, Dogecoin, ADAMANT, Klayr, and service metadata structures to align with the current `services` object model
- Updated README and OpenAPI schema coverage for current wallet metadata fields

### Fixed

- Fixed DOGE address regex so it no longer accepts `|` as a valid first character
- Fixed the DAI GitHub link
- Fixed the Ethereum GT token override name
- Fixed Bitcoin explorer links and Tor Bitcoin node path metadata
- Fixed DOGE icon assets, including light mode and restored face variants
- Fixed MANA and Klayr icon assets
- Fixed service structure issues in Klayr Tor metadata
- Fixed missing `/api` path in Dogecoin indexer fallback metadata
- Fixed duplicate and incorrectly named ADAMANT testnet node metadata
- Fixed info service on-screen update interval metadata

### Removed

- Removed deprecated Stably USD (`USDS`) metadata and icon assets
- Removed unavailable `tauri.bbry.org`, `endless.bbry.org`, and `debate.bbry.org` ADM proxy nodes
- Removed Lisk metadata and support during the transition to Klayr
- Removed Klayr support later in the dev branch history
- Removed unavailable or deprecated ADAMANT, Bitcoin, Dogecoin, Ethereum, IPFS, Klayr, and proxy endpoints
- Removed deprecated IPFS Onion URL metadata

## [2.5.0] - 2024-04-29

- Added new ADM nodes: `phecda.adm.im`, `tegmine.adm.im`, `tauri.adm.im`, `dschubba.adm.im`
- Removed `ethnode1.adamant.im`
- Updated FLOKI icon

## [2.4.0] - 2024-03-13

- Listed new token: FLOKI
- Fixed `defaultOrdinalLevel` for GT, STORJ, and XCN

## [2.3.0] - 2024-01-25

- Rollback full list of LSK nodes
- Added health check constants
- Added `ethnode3.adamant.im`
- Listed new tokens: STORJ, GT

## [2.2.0] - 2023-12-19

- Updated ADM node version to `v0.8.0`
- Increased `defaultFee` to `0.00164` LSK
- Added `dashnode2`, `lisknode5` and `liskservice5`
- Removed temporarily `lisknode3`, `lisknode4`, `liskservice3` and `liskservice4` until v4 upgrade

## [2.1.0] - 2023-11-02

- Listed Flux with ordinal level 90
- Listed Swarm with ordinal level 95

## [2.0.1] - 2023-10-25

### Changed

- Updated ADAMANT `minNodeVersion` from `v0.7.0` to `v0.8.0`

## [2.0.0] - 2023-10-24

### Added

- SCALE coin to the main tokens list with ordinal level 94.

- Minimal supported node API version

  ```jsonc
  {
    "minNodeVersion": "0.8.0", // Optional.
    // ...
  }
  ```

- Tor nodes

  ```jsonc
  {
    // Optional. Tor configuration if a project uses Tor
    // It follows the same structure as the root properties
    // Currently supported props are described below:
    "tor": {
      "website": "http://abc.onion",
      "explorer": "http://xyz.onion",
      "explorerTx": "http://xyz.onion/tx/${ID}",
      "explorerAddress": "http://xyz.onion/address/${ID}",
      "nodes": [/*...*/],
      "services": {/*...*/},
      "links": [/*...*/],
    },
  }
  ```

### Changed

- `services` have been replaced with `serviceNodes`.

  Before:

  ```jsonc
  {
    "serviceNodes": [{ "url": "https://example.com" }],
  }
  ```

  After:

  ```jsonc
  {
    "services": {
      "infoService": [
        // Optional.
        { "url": "https://example.com" },
      ],
      "lskService": [
        // Optional.
        { "url": "https://example.com" },
      ],
      // Other possible services...
    },
  }
  ```
