![bitFlowers wallet platforms guide](assets/bitflowers-wallet-guide-article-banner.png)

# bitFlowers Wallet App: Supported Platforms and Requirements

Which computers run the bitFlowers desktop wallet, and which release file each one needs.

## Downloads - v2.0.1

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitFlowers-wallet-v2.0.1-windows.exe`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitFlowers-wallet-v2.0.1-macos.dmg`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitFlowers-wallet-v2.0.1-LinuxGui.zip`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip) |


Install the current <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a> for the computer you plan to use.

The short answer: bitFlowers Wallet is a desktop app for Windows 10 (1909) or later 64-bit, macOS 12 or later, and x64 Linux such as Ubuntu 20.04 or later. The release table gives one file per system: an .exe installer for Windows, a .dmg disk image for macOS and a .zip archive for Linux.

<!-- ARTICLE-BODY-BEGIN -->

## Desktop only: the three supported systems

bitFlowers Wallet runs as a full application on Windows, macOS and Linux. Gifting, claiming, the swap and recovery words all sit inside that desktop app. A gift recipient who only needs to claim a gift opens the gift link and uses the claim page in a browser, as described in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-claim-gift.md">claim a bitFlowers gift</a>.

## Windows requirements

Windows 10 build 1909 or later on a 64-bit system runs the wallet. Download the .exe installer from the release table, open it and finish the setup steps. The first start shows the green flower icon and asks you to create or restore a wallet.

## macOS requirements

macOS 12 or later runs the wallet from the .dmg disk image. Open the image, drag the app into Applications and right-click the app on first launch to choose Open. After that the wallet starts from Launchpad.

## Linux requirements and the archive

The Linux file is a .zip archive for x64 systems such as Ubuntu 20.04 or later. Extract the archive into your home folder, keep the folder whole and start the bitFlowers program inside it. The file names and checksums for all three systems are listed on the <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-download.md">bitFlowers wallet download page</a>.

## Install steps for each system

Each system has its own short install walk-through with the exact file for that platform. Follow the matching part of <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-install.md">install the bitFlowers wallet</a> and finish with the recovery words backup.

## Check the release before a new computer

When you buy a newer computer with a current operating system, install the newest file from the <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release page</a> and restore your existing wallet from paper words.

## FAQ

### Is there a bitFlowers mobile app?

The wallet is a desktop app for Windows, macOS and Linux. Recipients claim a gift from the gift link in a phone or computer browser.

### Does the wallet run on Chromebooks?

ChromeOS is not a supported system. Use a Windows, macOS or Linux computer for the wallet.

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

[bitFlowers wallet download](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-download.md)
[bitFlowers wallet install](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-install.md)
[Claim a bitFlowers gift](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-claim-gift.md)
[bitFlowers wallet safety review](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-review-safety.md)
