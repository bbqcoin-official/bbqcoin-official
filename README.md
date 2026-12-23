![BBQCoin Wallet account](assets/bbqcoin-wallet-profile-banner.png)

# BBQCoin Wallet

A non-custodial desktop wallet for the BBQCoin (BQC) network, with guides and developer tools on one account.

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v0.10.4.1

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`BBQCoin-wallet-v0.10.4.1-windows.exe`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`BBQCoin-wallet-v0.10.4.1-macos.dmg`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`BBQCoin-wallet-v0.10.4.1-linux.zip`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip) |


> One account for the wallet, the step-by-step guides and the developer libraries.

## What this account and its wallet provide

This is the official GitHub account of BBQCoin Wallet, the desktop wallet for the BBQCoin (BQC) network. The main repository holds the app for Windows, macOS and Linux, the release files and the source code. Three more repositories give builders the tools they need for the network: a Rust client for the node RPC interface, TypeScript utilities for ordinals work and a TypeScript library for building BBQCoin transactions.

The wallet is non-custodial. It creates your keys on your computer, stores them in a wallet file with a local password and shows a 12-word recovery phrase once for you to write on paper. It holds BQC and adds a built-in swap for BTC and USDT, from 0.0005 to 2.0 BTC and from 20 to 50,000 USDT per order. USDT is supported on Ethereum (ERC-20) and Tron (TRC-20).

Three guide repositories hold the how-to articles. The wallet guides cover download, install, backup, restore, updates and fixes for sync, balance and startup problems. The swap guides cover fees, limits, rate modes, slippage, order statuses, refunds and country availability. The security guides cover checksum checks, scam reports, recovery phrase safety and the history of the coin. Every release publishes the three installers with their SHA-256 values, so you can verify a file before you run it.

## Guides by need

| Need | Repository | Start with |
| --- | --- | --- |
| Download, install and fix the desktop app | [BBQCoin-wallet](https://github.com/bbqcoin-official/BBQCoin-wallet) | [BBQCoin Wallet download guide](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-download.md) |
| Create, restore or update a wallet | [bbqcoin-wallet-guides](https://github.com/bbqcoin-official/bbqcoin-wallet-guides) | [Create a new BBQCoin Wallet](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-create.md) |
| Swap BQC with BTC and USDT | [bbqcoin-swap-guides](https://github.com/bbqcoin-official/bbqcoin-swap-guides) | [Use the built-in wallet swap](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-wallet-swap.md) |
| Safety, scams and recovery phrase | [bbqcoin-security-guides](https://github.com/bbqcoin-official/bbqcoin-security-guides) | [Is BBQCoin Wallet safe and legit](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-wallet-safe-legit.md) |
| Read chain data from a node in Rust | [rust-bbqcoincore-rpc](https://github.com/bbqcoin-official/rust-bbqcoincore-rpc) | [Connect with the JSON-RPC client](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-developer-tools.md) |
| Ordinals and inscription utilities | [bbqcoin-ord-utils](https://github.com/bbqcoin-official/bbqcoin-ord-utils) | [Use the ordinals utilities](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-developer-tools.md) |
| Build BBQCoin transactions in JavaScript | [bbqcoinjs-lib](https://github.com/bbqcoin-official/bbqcoinjs-lib) | [Build transaction code](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-developer-tools.md) |
| Check a BQC payment on the public chain | [bbqcoin-wallet-guides](https://github.com/bbqcoin-official/bbqcoin-wallet-guides) | [Look up a transaction on the block explorer](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-block-explorer.md) |

## Popular questions

### Where do I download BBQCoin Wallet?

Open the release page of the BBQCoin-wallet repository and pick the file for Windows, macOS or Linux. The [download guide](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-download.md) shows the exact file names and how to compare the SHA-256 value before you open the file.

### Is BBQCoin Wallet a real project or a copycat?

The real project is the bbqcoin-official account on GitHub, and the coin is BQC on its own Scrypt proof-of-work network. The [identity guide](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-which-coin.md) explains how to tell the 2012 coin apart from tokens and games that borrow the name.

### Which guides explain the swap step by step?

Start with the [swap guide](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-wallet-swap.md) for the order form, then read the fees page for the 0.5% service fee, the network fee and the spread. If an order is waiting on confirmations, the [pending swap guide](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-swap-pending.md) explains each status.

### How do I keep my recovery phrase safe?

Write the 12 words on paper in order and keep the paper offline. The [recovery phrase guide](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-recovery-phrase-safety.md) explains what the words control and what to do if they are ever exposed.

### Where do I report a fake app or a security bug?

Send fake app reports to support@bbqcoin.io and security bugs to security@bbqcoin.io. The [report guide](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-fake-app-report.md) lists the details to include with each report.

## How the pieces fit together

Start with the wallet release and the guides for your first install. When the app is open and your 12 words are on paper, the swap guides cover the built-in exchange and the security guides cover the checks that keep a copycat away. Developers move to the three libraries once the wallet works, and each library page explains the real scope of that repository. The guide repositories hold one article per task, so you can open a single page and start from the first sentence without reading a whole manual. Every page links back to the release page for the newest installer files.

## Repositories

- [BBQCoin-wallet](https://github.com/bbqcoin-official/BBQCoin-wallet) is the main repository: the non-custodial desktop wallet for Windows, macOS and Linux, with its release files, SHA-256 values and source code.
- [bbqcoin-official](https://github.com/bbqcoin-official/bbqcoin-official) is this profile repository, which introduces the account and points to the guides.
- [bbqcoin-wallet-guides](https://github.com/bbqcoin-official/bbqcoin-wallet-guides) holds 19 step-by-step guides on download, install, wallet setup, verifying files, updating and fixing sync, balance, startup and connection problems.
- [bbqcoin-swap-guides](https://github.com/bbqcoin-official/bbqcoin-swap-guides) holds 12 guides on the built-in swap: pairs and limits, fees, BTC and USDT orders, rate modes, slippage, pending orders, refunds, cancellation and country availability.
- [bbqcoin-security-guides](https://github.com/bbqcoin-official/bbqcoin-security-guides) holds 9 guides on checksum checks, scam warnings, fake app reports, support contact, recovery phrase safety, the open source code, press facts, the identity of the coin and its history since 2012.
- [rust-bbqcoincore-rpc](https://github.com/bbqcoin-official/rust-bbqcoincore-rpc) is a Rust client for the BBQCoin Core JSON-RPC interface, used by services that read chain data from their own node.
- [bbqcoin-ord-utils](https://github.com/bbqcoin-official/bbqcoin-ord-utils) is a TypeScript library with ordinals and inscription utilities for the BBQCoin network.
- [bbqcoinjs-lib](https://github.com/bbqcoin-official/bbqcoinjs-lib) is a TypeScript library that builds BBQCoin transactions and applications for node.js and browsers.
