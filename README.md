![Aurora Wallet desktop wallet for Auroracoin](assets/aurora-wallet-desktop-app-banner.png)

# Aurora Wallet desktop wallet for Auroracoin (AUR)

Send, receive and secure AUR on Windows, macOS and Linux with the official self-custody desktop client.

<p align="center"><a href="https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/blob/HEAD/COPYING"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - 2026.08.1.0

<p align="center"><a href="https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`aurora-wallet-v2026.08.1.0.exe`](https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`aurora-wallet-v2026.08.1.0.dmg`](https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`aurora-wallet-v2026.08.1.0.zip`](https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.zip) |

## SHA-256 checksums
<!-- SHA256-BEGIN -->
| File | SHA-256 |
| --- | --- |
| [`aurora-wallet-v2026.08.1.0.exe`](https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.exe) | `f9fdc62a9566b61a1dae689b5aaa1a2df3fcb3e0270a5d2d4bd32e937b924049` |
| [`aurora-wallet-v2026.08.1.0.dmg`](https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.dmg) | `2c0fd3f9a9c7ff4df8d10621be1b9284262b4a32109887768c259bc3fb5699f9` |
| [`aurora-wallet-v2026.08.1.0.zip`](https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.zip) | `fcf7350d8f38256031aa2060bded8898f71cae2cd9613d19fdc0c3e37267717a` |
<!-- SHA256-END -->


> Aurora Wallet keeps your keys on your own machine and gives you a recovery phrase that restores your Auroracoin on any compatible install.

## What Aurora Wallet gives you

Aurora Wallet is the desktop client of the Auroracoin network. It stores your private keys locally, signs every transaction on your computer and talks to the Auroracoin peer network directly, so no company holds your balance on your behalf. The application runs on Windows, macOS and Linux from one release, with the same screens, the same wallet format and the same recovery standard on each platform.

The wallet is built around a BIP-39 recovery phrase of 12 or 24 words. That phrase derives your addresses through the BIP-44 path m/44'/85'/0'/0/i, which means a new installation of Aurora Wallet recovers the same addresses, the same balance and the same history without copying files between machines. Alongside the phrase, the wallet imports legacy `wallet.dat` files, WIF private keys and paper wallet keys, so holdings from the early years of Auroracoin move into the modern client instead of staying stranded in old software.

Everyday use is deliberately plain. You create receiving addresses with QR codes, keep an address book of the people and services you pay, encrypt the wallet file with a password and follow each transaction from broadcast to confirmation in the history view. The application runs on mainnet and shows the block height, the peer count and the sync state at the bottom of the window, so you always know whether the number in front of you is current.

The project is open source under the MIT license and maintained by the Auroracoin Foundation in Iceland. The source of this repository is the same code that builds the installers published on the release page, and the SHA-256 values in the table above let you prove that the file you downloaded is the file the Foundation built.

## Wallet tasks, start to finish

Install on [Windows](https://github.com/aurora-coin/aurora-wallet-docs/blob/HEAD/docs/03-install-windows.md), [macOS](https://github.com/aurora-coin/aurora-wallet-docs/blob/HEAD/docs/04-install-macos.md) or [Linux](https://github.com/aurora-coin/aurora-wallet-docs/blob/HEAD/docs/05-install-linux.md) and the wallet opens on a short first-run wizard that creates the phrase and asks where the data directory lives.

Set up the first run in [Aurora Wallet first-run setup](https://github.com/aurora-coin/aurora-wallet-docs/blob/HEAD/docs/02-first-run-setup.md), then write the phrase on paper before any funds arrive.

Take payments with [receiving addresses and QR codes](https://github.com/aurora-coin/aurora-wallet-docs/blob/HEAD/docs/31-receiving-addresses-qr.md); each press of Receive produces a fresh address from the same phrase.

Protect the balance with [backup best practice](https://github.com/aurora-coin/aurora-wallet-docs/blob/HEAD/docs/33-backup-best-practice.md) and [password encryption](https://github.com/aurora-coin/aurora-wallet-docs/blob/HEAD/docs/34-password-encryption.md).

Recover older holdings with [import a wallet.dat](https://github.com/aurora-coin/aurora-wallet-docs/blob/HEAD/docs/22-import-wallet-dat.md), [sweep a paper wallet](https://github.com/aurora-coin/aurora-wallet-docs/blob/HEAD/docs/23-sweep-paper-wallet.md) or [import a WIF private key](https://github.com/aurora-coin/aurora-wallet-docs/blob/HEAD/docs/26-import-private-key-wif.md).

Move a whole machine with [recovery phrase restore](https://github.com/aurora-coin/aurora-wallet-docs/blob/HEAD/docs/25-recovery-phrase-bip39.md), or leave the old client behind with [migrate from Auroracoin Core](https://github.com/aurora-coin/aurora-wallet-docs/blob/HEAD/docs/27-migrate-from-auroracoin-core.md).

## Common problems and quick fixes.

A wallet that sits at the same percentage is a connection or database problem, not a balance problem; [wallet not syncing](https://github.com/aurora-coin/aurora-wallet-docs/blob/HEAD/docs/11-wallet-not-syncing.md) covers the order of fixes.

When the window shows no peers at all, [no peers connection](https://github.com/aurora-coin/aurora-wallet-docs/blob/HEAD/docs/12-no-peers-connection.md) walks through firewall rules and peer discovery.

A balance that reads zero while a block explorer shows coins comes from an unfinished sync or the wrong chain; start with [zero balance](https://github.com/aurora-coin/aurora-wallet-docs/blob/HEAD/docs/13-zero-balance.md).

A blue Windows warning is a reputation prompt, not a virus report; [Windows Defender and SmartScreen](https://github.com/aurora-coin/aurora-wallet-docs/blob/HEAD/docs/18-windows-defender-smartscreen.md) explains the two clicks that let a verified installer run.

macOS shows the same kind of prompt under a different name; [macOS Gatekeeper](https://github.com/aurora-coin/aurora-wallet-docs/blob/HEAD/docs/19-macos-gatekeeper.md) covers the System Settings approval.

A transfer that stays at zero confirmations needs patience before a second attempt; [pending transaction](https://github.com/aurora-coin/aurora-wallet-docs/blob/HEAD/docs/16-pending-transaction.md) explains how to check the broadcast safely.

## Questions people ask

### Do I need to run a full node to use Aurora Wallet?

No. The wallet connects to the Auroracoin peer network and keeps its own copy of the chain data, so it verifies what it shows you without a separate server. Machines with a small disk benefit from pointing the data directory at a larger drive during the first run.

### What happens if I lose this computer?

Your balance lives on the Auroracoin blockchain. The 12 or 24 words you wrote down rebuild every key on a new machine, which is why the phrase is the only backup that matters.

### Can I keep using an old wallet.dat file?

Yes. The wallet imports a legacy `wallet.dat`, reads its keys and moves the balance into the phrase-backed wallet. The original file stays untouched as a fallback until you delete it yourself.

### Is the Linux download an installer?

No. The Linux build ships as a compressed archive that contains the `aurora-wallet` binary. Unpack it, mark the file executable and start it, as the Linux install guide shows step by step.

## How to install Aurora Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.exe">aurora-wallet-v2026.08.1.0.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `f9fdc62a9566b61a1dae689b5aaa1a2df3fcb3e0270a5d2d4bd32e937b924049`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.dmg">aurora-wallet-v2026.08.1.0.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `2c0fd3f9a9c7ff4df8d10621be1b9284262b4a32109887768c259bc3fb5699f9`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.zip && unzip -o app.zip && chmod +x aurora-wallet && ./aurora-wallet
```

Manual install:
1. Download <a href="https://github.com/aurora-coin/Auroracoin-Wallet-Desktop/releases/latest/download/aurora-wallet-v2026.08.1.0.zip">aurora-wallet-v2026.08.1.0.zip</a>.
2. Extract the archive.
3. Run `aurora-wallet`.

Check the download: run the command below and compare the result with `fcf7350d8f38256031aa2060bded8898f71cae2cd9613d19fdc0c3e37267717a`.

```bash
sha256sum app.zip
```


## About and license

Aurora Wallet is developed by the Auroracoin Foundation in Iceland and published as open source under the MIT license. Guides, troubleshooting and recovery articles live in the aurora-wallet-docs repository, and every release, installer and checksum is published on the releases page of this repository.
