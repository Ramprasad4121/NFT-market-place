# NFT Marketplace

<!-- <div align="center">
  <a href="https://github.com/Ramprasad4121/NFT-market-place">
    <img src="docs/images/nft-banner.png" alt="NFT Marketplace Banner" width="600" height="300"> <!-- Add your banner image here -->
  <!-- </a>
</div> --> 

<div align="center">
  Decentralized NFT Marketplace with Raffle & VRF
  <br />
  <a href="#about"><strong>Explore the demo »</strong></a>
  <br />
  <br />
  <a href="https://github.com/Ramprasad4121/NFT-market-place/issues/new?assignees=&labels=bug&template=01_BUG_REPORT.md&title=bug%3A+">Report a Bug</a>
  ·
  <a href="https://github.com/Ramprasad4121/NFT-market-place/issues/new?assignees=&labels=enhancement&template=02_FEATURE_REQUEST.md&title=feat%3A+">Request a Feature</a>
  ·
  <a href="https://github.com/Ramprasad4121/NFT-market-place/issues/new?assignees=&labels=question&template=04_SUPPORT_QUESTION.md&title=support%3A+">Ask a Question</a>
</div>

<div align="center">
<br />

[![Solidity](https://img.shields.io/badge/Solidity-^0.8.20-blue)](https://soliditylang.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green)](LICENSE)



</div>

<details open="open">
<summary>Table of Contents</summary>

- [NFT Marketplace](#nft-marketplace)
  - [About](#about)
    - [Built With](#built-with)
  - [Getting Started](#getting-started)
    - [Prerequisites](#prerequisites)
    - [Installation](#installation)
  - [Usage](#usage)
    - [Local Dev](#local-dev)
    - [Testnet (Sepolia)](#testnet-sepolia)
    - [Testing](#testing)
    - [Interactions](#interactions)
  - [Roadmap](#roadmap)
  - [Support](#support)
  - [Project Assistance](#project-assistance)
  - [Contributing](#contributing)
  - [Authors \& Contributors](#authors--contributors)
  - [Security](#security)
  - [License](#license)
  - [Acknowledgements](#acknowledgements)

</details>

---

## About

A secure, decentralized NFT marketplace on Ethereum, built with Foundry. Supports minting IPFS/SVG NFTs, buying/selling, and raffle mechanics with Chainlink VRF for fair randomness. Enables tokenization of digital assets with seamless testnet deployment.

Why this? To demonstrate full-stack NFT dApp development: contracts, testing, and Chainlink integration.

<!-- <details>
<summary>Screenshots</summary>
<br>

|                               Local Deployment Console                               |                               Raffle Interaction                               |
| :-------------------------------------------------------------------: | :--------------------------------------------------------------------: |
| <img src="docs/images/deploy-local.png" title="Anvil Deployment" width="100%"> | <img src="docs/images/raffle-enter.png" title="Enter Raffle" width="100%"> |

> Add screenshots of `make deploy`, raffle entry, and test coverage.

</details> -->

### Built With

- [Foundry](https://book.getfoundry.sh/) – Forge, Cast, Anvil
- [OpenZeppelin Contracts](https://github.com/OpenZeppelin/openzeppelin-contracts) – ERC-721/1155 base
- Solidity ^0.8.0
- [Chainlink VRF](https://docs.chain.link/vrf) – Randomness
- [Make](https://www.gnu.org/software/make/) – Automation
- IPFS/Alchemy for metadata

## Getting Started

### Prerequisites

- Git (`git --version`)
- Foundry (`curl -L https://foundry.paradigm.xyz | bash && foundryup`; `forge --version`)
- MetaMask/Alchemy for testnet

### Installation

1. Clone:
   ```bash
   git clone https://github.com/Ramprasad4121/NFT-market-place.git
   cd NFT-market-place
   ```

2. Install:
   ```bash
   forge install
   forge build
   ```

3. Setup `.env` from `.env.example` (add `SEPOLIA_RPC_URL`, `PRIVATE_KEY`, `ETHERSCAN_API_KEY`).

## Usage

### Local Dev

- Anvil: `make anvil`
- Deploy IPFS NFT: `make deploy`
- Deploy SVG NFT: `make deploySvg`

### Testnet (Sepolia)

1. Fund: [faucets.chain.link](https://faucets.chain.link/)
2. Deploy: `make deploy ARGS="--network sepolia"`
3. VRF Sub: `make createSubscription ARGS="--network sepolia"`
4. Verify: Set `ETHERSCAN_API_KEY`; auto-verifies.

### Testing

- Unit: `forge test`
- Forked: `forge test --fork-url $SEPOLIA_RPC_URL`
- Coverage: `forge coverage --report lcov`

### Interactions

- Enter Raffle: `cast send <CONTRACT> "enterRaffle()" --value 0.1ether --private-key $PRIVATE_KEY --rpc-url $SEPOLIA_RPC_URL`
- Base64 Encode: `echo "data:image/svg+xml;base64,$(base64 -i ./images/dynamicNft/happy.svg)"`

Other: `forge fmt`, `forge snapshot`, `make clean`

## Roadmap

[Open issues](https://github.com/Ramprasad4121/NFT-market-place/issues).

- Enhancements: Multicall, royalties
- Bugs: Vote with 👍

Future: Frontend integration, mainnet support.

## Support

- [Issues](https://github.com/Ramprasad4121/NFT-market-place/issues/new?assignees=&labels=question&template=04_SUPPORT_QUESTION.md&title=support%3A+)
- [Discussions](https://github.com/Ramprasad4121/NFT-market-place/discussions)
- Twitter: [@0xramprasad](https://twitter.com/0xramprasad)

## Project Assistance

- ⭐ [Star](https://github.com/Ramprasad4121/NFT-market-place)
- Tweet: "#NFT #Solidity Marketplace"
- Blog: [Dev.to](https://dev.to/)

## Contributing

Fork, branch (`git checkout -b feature/xyz`), commit, PR. See [CONTRIBUTING.md](docs/CONTRIBUTING.md).

## Authors & Contributors

- [Ramprasad4121](https://github.com/Ramprasad4121)

[Contributors](https://github.com/Ramprasad4121/NFT-market-place/contributors)

## Security

Audited base contracts; review before prod. Report: [SECURITY.md](docs/SECURITY.md). "As is."

## License

MIT License. See [LICENSE](LICENSE).

## Acknowledgements

- [Chainlink](https://chain.link/)
- [Foundry](https://getfoundry.sh/)
- OpenZeppelin, Ethereum community.