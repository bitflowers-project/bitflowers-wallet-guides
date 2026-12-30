![bitFlowers wallet download guide](assets/bitflowers-wallet-guide-article-banner.png)

# bitFlowers Wallet Download for Windows, macOS and Linux

Get the official bitFlowers desktop wallet and check the file before you install.

## Downloads - v2.0.1

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitFlowers-wallet-v2.0.1-windows.exe`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitFlowers-wallet-v2.0.1-macos.dmg`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitFlowers-wallet-v2.0.1-LinuxGui.zip`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip) |


Install the current <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a> for your computer before you follow any guide here.

The short answer: download bitFlowers Wallet from the official GitHub release page of the bitflowers-project account. Choose the file for Windows, macOS or Linux, check its SHA-256 value against the release table, then open the file to install. Every guide in this hub starts from that release, because it contains the gifting flow, the built-in swap and the fixes described on this site.

<!-- ARTICLE-BODY-BEGIN -->

## Match the release file to your computer

The release table lists three files: a Windows installer with the .exe ending, a macOS disk image with the .dmg ending and a Linux archive with the .zip ending. Download only the file that matches your operating system. The full list sits on the <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">official bitFlowers release page</a> together with the checksums.

Windows 10 (1909) or later 64-bit, macOS 12 or later and x64 Ubuntu 20.04 or later cover the supported systems. The Linux archive needs one extra step, because you extract it before you start the program inside it.

## Verify the checksum before you install

Each file has a SHA-256 value on the release page. Run the checksum command from the install section below and compare the two strings. When they match, the file is identical to the one the project published. The safety guide explains the checks in more detail at <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-review-safety.md">bitFlowers wallet safety review</a>.

## Run the installer step by step

On Windows, open the downloaded file. If SmartScreen appears, choose More info, then Run anyway. Finish the setup steps and start bitFlowers from the Start menu. On macOS, open the disk image, drag the app to Applications and right-click the app on first launch to choose Open. On Linux, extract the archive and start the program inside the folder.

The full walk-through for each system is in <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-install.md">install the bitFlowers wallet</a>.

When the wallet first opens, write down your recovery words and store them offline before you send or claim anything. The setup guide covers that step at <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-first-setup.md">bitFlowers wallet first setup</a>.

## Confirm you have the official build

The bitflowers-project account and its bitFlowers repository are the only official source. The repository page lists every release, every checksum and the source code, as described in <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-github-repo.md">official bitFlowers GitHub repository</a>. Ignore copies offered by other download sites.

## FAQ

### Is the bitFlowers wallet free to download?

Yes. The desktop wallet is free to download and install from the official release page.

### Can I install bitFlowers on a phone?

bitFlowers Wallet runs on Windows, macOS and Linux. A gift recipient who only needs to claim a gift opens the gift link and uses the claim page in a browser on a phone or computer.

### Which file do I need on a Mac?

Download the macOS disk image file from the release table. It installs on macOS 12 or later.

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

[Install the bitFlowers wallet](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-install.md)
[bitFlowers wallet first setup](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-first-setup.md)
[bitFlowers wallet safety review](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-review-safety.md)
[bitFlowers GitHub repository](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-github-repo.md)
