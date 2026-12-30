![Netko Wallet desktop wallet](assets/netko-wallet-download-staking-sync-safe-bootstrap-app-banner.png)

# Netko Wallet Desktop Wallet for NETKO: Download, Sync and Stake

Official self-custodial desktop wallet for Netko (NETKO) on Windows, macOS and Linux.

<p align="center"><a href="https://github.com/netko-project/netko-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |

## SHA-256 checksums
<!-- SHA256-BEGIN -->
| File | SHA-256 |
| --- | --- |
| [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) | `fab85bacfb02dc4b89fb00e03f96ea058c460ac90621836bf84d05116d5bce5d` |
| [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) | `827fba1b241bbdc233b0380fad3c729b72833f5df615e9f10f3de5335259bd7d` |
| [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) | `d6e8d4ce0d7243f0bb87fbccba32480a01111edeea2a06f7341ebc93c62f75da` |
<!-- SHA256-END -->


> Self-custody keys, a full Netko node and Proof-of-Stake staking in one desktop application.

## What Netko Wallet Solves for NETKO Holders

Netko Wallet is the official desktop client for the Netko coin (NETKO). It keeps your private keys in a local wallet.dat file, runs a full node that syncs the Netko blockchain to the current tip, and signs every transfer on your own computer. There is no account, no cloud login and no custodian between you and your coins. The wallet ships for Windows, macOS and Linux under the MIT License, and the full source code is published in this repository for review. Netko launched in 2017 with no premine and no ICO, and the wallet follows the network rules for both proof-of-work and proof-of-stake blocks.

The current release line is v1.0.0.4. It includes fixes for an encryption and decryption freeze, for the staking subsidy math after block 900,000, and for a crash tied to debug=creation. Every package on the release page carries a SHA-256 value so you can confirm the file you downloaded before you run it. The wallet is a desktop application only; there is no browser wallet and no hardware wallet support in the current product.

## Core Tasks: Install, Sync, Back Up and Stake

- **Get the program.** Follow the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md">Netko Wallet download guide</a> to pick the Windows .exe, the macOS .dmg or the Linux .zip archive, then compare its SHA-256 value with the table above.
- **Create and protect the wallet.** The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-setup.md">Netko Wallet setup walkthrough</a> covers first launch, wallet encryption and your first receiving address.
- **Reach the chain tip.** Read the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-not-syncing.md">Netko Wallet sync repair guide</a> when peers stay at zero or the block height stops moving.
- **Keep the keys safe.** The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-backup.md">Netko Wallet backup guide</a> shows how to save wallet.dat to two offline drives and refresh the copy after each change.
- **Earn protocol rewards.** The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-staking.md">Netko Wallet staking guide</a> explains the staking-only unlock, coin maturity and the 0.25 NETKO block subsidy that applies after block 900,000.
- **Move to a new computer.** The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-restore.md">Netko Wallet restore guide</a> puts an old wallet.dat back in service on the current release.

## Common Problems and Quick Fixes.

| Symptom | First fix |
| --- | --- |
| Wallet shows 0 active connections | Install the current release, then follow the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-0-active-connections.md">Netko Wallet peer connection fix</a>. |
| Sync stalls at one block | Use the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-stuck-at-same-block.md">stuck block recovery steps</a> and compare height with peers. |
| Encryption window freezes | The current release fixes the freeze; see the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-freezes-when-encrypting.md">encryption freeze guide</a>. |
| Staking shows no rewards | Check sync and unlock state with the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-not-staking.md">staking fix guide</a>. |
| Antivirus flags the installer | Confirm the hash with the <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-checksum.md">Netko Wallet checksum guide</a>. |

## Questions People Ask

### Is Netko Wallet free to use?
Yes. Netko Wallet is open-source software under the MIT License. Download it from the release page in this repository and install it on your own computer.

### Where are my keys stored?
Your private keys live in wallet.dat inside the local Netko data directory. The data folder is %APPDATA%\Netko\ on Windows, ~/Library/Application Support/Netko/ on macOS and ~/.netko/ on Linux. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-backup.md">Netko Wallet backup guide</a> explains how to copy the file safely.

### Can I recover a forgotten passphrase?
No. The passphrase protects the encrypted wallet on your disk and cannot be reset or recovered. Keep the passphrase in a separate place from your wallet.dat backups so one loss does not take both.

### Does the wallet stake NETKO automatically?
Staking runs while the wallet is synced, open and unlocked for staking only. Rewards follow the network rules, which pay 0.25 NETKO per block plus transaction fees after block 900,000.

### Is there a mobile or web wallet?
The desktop application is the supported product for Windows, macOS and Linux. Mobile development is active work, and the desktop wallet remains the place to hold keys, back up wallet.dat and stake.

## About and License

Netko Wallet is the official self-custodial desktop wallet for the Netko coin (NETKO), published by the netko-project account on GitHub. The source code is open under the MIT License in this repository; read the LICENSE file for the full terms. Release files are verified against the SHA-256 values on this page and on the release page. The codebase has no third-party security audit, so hash checks, wallet encryption and offline backups are the controls to rely on.

For more help, start with the <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/what-is-netko-wallet.md">Netko Wallet overview</a>, browse the <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-wallet-github.md">official Netko Wallet repositories</a> or open the release page for the current build.

## How to install Netko Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe">netko-wallet-v1.0.0.4-win.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `fab85bacfb02dc4b89fb00e03f96ea058c460ac90621836bf84d05116d5bce5d`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg">netko-wallet-v1.0.0.4-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `827fba1b241bbdc233b0380fad3c729b72833f5df615e9f10f3de5335259bd7d`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip && unzip -o app.zip && chmod +x netko-qt && ./netko-qt
```

Manual install:
1. Download <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip">netko-wallet-v1.0.0.4-linux.zip</a>.
2. Extract the archive.
3. Run `netko-qt`.

Check the download: run the command below and compare the result with `d6e8d4ce0d7243f0bb87fbccba32480a01111edeea2a06f7341ebc93c62f75da`.

```bash
sha256sum app.zip
```

