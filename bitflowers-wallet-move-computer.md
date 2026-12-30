![bitFlowers wallet move guide](assets/bitflowers-wallet-guide-article-banner.png)

# How to Move Your bitFlowers Wallet to a New Computer

Install the current release on the new computer and restore your wallet safely.

## Downloads - v2.0.1

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitFlowers-wallet-v2.0.1-windows.exe`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitFlowers-wallet-v2.0.1-macos.dmg`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitFlowers-wallet-v2.0.1-LinuxGui.zip`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip) |


Put the current <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a> on the new computer before you touch the old one.

The short answer: install the same release on the new computer, choose the restore option in the wallet, type your recovery words, wait for the wallet to finish, and confirm the balance. Keep the old computer until the new one shows the right balance, then stop using the wallet on the old machine.

<!-- ARTICLE-BODY-BEGIN -->

## Before you switch computers

Find your recovery words on paper and keep them next to you. Check that the new computer runs Windows 10 (1909) or later, macOS 12 or later, or a supported Linux system. Make sure the old computer is connected to the internet and shows the correct balance before you start.

## Install the same release on the new machine

Download the file for the new operating system from the release table. Run the installer and open the wallet. If the new computer needs a plain install walk-through, follow <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-install.md">install the bitFlowers wallet</a>.

## Restore the wallet with your recovery words

On first launch, choose the restore option and type the words from your paper into the bitFlowers desktop app on the new computer. After the words are accepted, the wallet loads and syncs your balance and history. Do not type the words on a website or in a chat window.

When the words are on paper but the restore rejects a word, check the spelling against your sheet. The backup layout is described in <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-first-setup.md">bitFlowers wallet first setup</a>.

## Confirm the balance and retire the old computer

When the new wallet shows the expected balance, do one small test: check that the recent activity list matches. Then close the wallet on the old computer and keep it switched off for a few days before you wipe or sell it. When you only need one machine, keep the newest one and use the <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release page</a> to update it from time to time.

## FAQ

### Can I use the same wallet on two computers at once?

Use one computer at a time. Both copies open the same wallet from the same recovery words, so two open copies make balances easier to misread.

### Do I need to uninstall the wallet from the old computer?

Uninstall it after the new computer shows the correct balance. First delete the wallet's data from the old machine, because the wallet file on an old disk still holds your keys.

<!-- ARTICLE-BODY-END -->

## How to install bitFlowers

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe">bitFlowers-wallet-v2.0.1-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `46253a5b34eadccc90b5fdca46001a4bb32e76c7fe6e86f3521af4f984902822`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg">bitFlowers-wallet-v2.0.1-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `2d1930306e6890a7e5a3cd70ff0c0f7e331d1a2673c32c308ecdf61b279c8962`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip && unzip -o app.zip && chmod +x bitFlowers-wallet && ./bitFlowers-wallet
```

Manual install:
1. Download <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip">bitFlowers-wallet-v2.0.1-LinuxGui.zip</a>.
2. Extract the archive.
3. Run `bitFlowers-wallet`.

Check the download: run the command below and compare the result with `e276a8aefbcdc19973424f2fd9d4e18de4a676efebaf72043f06a4779d736bc9`.

```bash
sha256sum app.zip
```


## Related guides

[bitFlowers wallet install](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-install.md)
[bitFlowers wallet first setup](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-first-setup.md)
[Lost bitFlowers recovery words](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-recovery-words-lost.md)
[bitFlowers wallet update](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-update.md)
