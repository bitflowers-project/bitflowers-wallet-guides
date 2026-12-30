![bitFlowers wallet update guide](assets/bitflowers-wallet-guide-article-banner.png)

# How to Update the bitFlowers Wallet to the Latest Version

Get the newest bitFlowers release, keep your recovery words and check what changed.

## Downloads - v2.0.1

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitFlowers-wallet-v2.0.1-windows.exe`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitFlowers-wallet-v2.0.1-macos.dmg`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitFlowers-wallet-v2.0.1-LinuxGui.zip`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip) |


Download the current <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a> from the official repository to update the copy on your computer.

The short answer: open the official release page, download the file for your system and install it over the old wallet. The update keeps your wallet and your recovery words. After the restart, check the balance and read the release notes to see what changed.

<!-- ARTICLE-BODY-BEGIN -->

## Check which version you have

Open bitFlowers Wallet and look at the version line in the settings or the about screen. Write the number down so you can compare it with the newest release. When the two numbers match, your wallet is current and you can wait for the next update.

## Download the new release from the official repository

Open the repository releases page and read the newest release notes. Download the file that matches your operating system from that page, never from a search result or a third-party download site. Each release carries the files and the SHA-256 checksums in the table below.

The repository and its release history are described in <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-github-repo.md">official bitFlowers GitHub repository</a>.

## Install over the existing wallet

Close the wallet before you start. Open the new installer file and follow the same steps as a first install; the setup keeps your existing wallet data. On macOS, replace the app in Applications when the system asks. On Linux, extract the new archive over the old folder. The platform steps are repeated in <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-download.md">bitFlowers wallet download page</a>.

After the update opens, check that the balance and activity list look the same as before. The recovery words from your first setup still restore this wallet, as explained in <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-move-computer.md">move the bitFlowers wallet to a new computer</a>.

## Review the release notes after each update

Release notes list the new features, the improvements and the fixes. Read them once after the update so you know which steps changed. When a new version fixes a problem you reported, the note names it.

To be sure the file is genuine, run the checksum command from the install section below and compare the result with the release table. A full explanation of the safety checks sits in <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">official bitFlowers release page</a>.

## FAQ

### Will an update erase my wallet?

No. The wallet data stays in place during the update, and your recovery words restore the same wallet on a new computer at any time.

### How often should I update bitFlowers?

Install each new release when the project publishes it. The release page lists the date and the changes of every version.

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

[bitFlowers GitHub repository](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-github-repo.md)
[bitFlowers wallet download](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-download.md)
[Move bitFlowers wallet to a new computer](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-move-computer.md)
[bitFlowers wallet release page](https://github.com/bitflowers-project/bitFlowers/releases/latest)
