![bitFlowers wallet install guide](assets/bitflowers-wallet-guide-article-banner.png)

# How to Install the bitFlowers Wallet on Windows, macOS and Linux

Install the official bitFlowers desktop wallet and start it for the first time.

## Downloads - v2.0.1

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitFlowers-wallet-v2.0.1-windows.exe`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitFlowers-wallet-v2.0.1-macos.dmg`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitFlowers-wallet-v2.0.1-LinuxGui.zip`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip) |


Install the current <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a> before you follow the steps on this page.

The short answer: install bitFlowers Wallet from the official release file for your system. On Windows run the .exe file, on macOS drag the app from the .dmg file into Applications, and on Linux extract the .zip archive and start the program inside it. Then open the wallet and write down your recovery words before you use it.

<!-- ARTICLE-BODY-BEGIN -->

## Install on Windows

Open the downloaded bitFlowers-wallet installer file. If Windows SmartScreen shows a warning for a new app, choose More info, then Run anyway. Follow the setup steps and leave the launch box ticked. The wallet opens with a green flower icon and the bitFlowers name. The file you need is on the <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-download.md">bitFlowers wallet download page</a> for Windows.

Keep the installer file on disk until you finish setup, in case you need to run it again.

## Install on macOS

Open the downloaded .dmg disk image. Drag the bitFlowers app into the Applications folder. The first time you start it, right-click the app and choose Open, then confirm. After that you start it the normal way from Applications or Spotlight.

## Install on Linux

Extract the Linux archive into your home folder. Open the extracted folder and start the bitFlowers program inside it. The archive holds the full desktop app, so keep the folder together when you move or copy it.

## Open the wallet for the first time

The first launch creates or restores your wallet. Choose the create option, then write your recovery words on paper and keep them offline. The exact backup steps are in <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-first-setup.md">bitFlowers wallet first setup</a>.

Check the platform list and system requirements when a computer runs an older operating system. The supported systems for each release file are listed in <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-platforms.md">bitFlowers wallet supported platforms</a>.

## Keep the installation current

Each new release keeps your wallet and your recovery words. Install the newest file from the <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release page</a> over the old one when the project publishes an update.

## FAQ

### Do I need an account to install bitFlowers?

No. bitFlowers Wallet is a self-custody desktop wallet. It runs locally on your computer and shows your recovery words only on your screen.

### How long does installation take?

Installation takes a few minutes. Add the time you need to write down your recovery words and to store them safely.

### The installer will not open on my computer. What now?

Check that you downloaded the file for your operating system from the official release table, then run it again. The fixes for common startup problems are in <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-not-working.md">bitFlowers wallet not working</a>.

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
[bitFlowers wallet first setup](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-first-setup.md)
[bitFlowers wallet supported platforms](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-platforms.md)
[bitFlowers wallet update](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-update.md)
