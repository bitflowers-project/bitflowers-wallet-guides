![bitFlowers wallet help guide](assets/bitflowers-wallet-guide-article-banner.png)

# Where to Get bitFlowers Help and Support

The official support route and the details that bring a faster answer.

## Downloads - v2.0.1

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitFlowers-wallet-v2.0.1-windows.exe`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitFlowers-wallet-v2.0.1-macos.dmg`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitFlowers-wallet-v2.0.1-LinuxGui.zip`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip) |


Check that you run the current <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a> before you send a help request.

The short answer: the official help route is the issue tracker on the bitFlowers repository under the bitflowers-project account. Send your wallet version, your operating system, the exact error text and the gift reference. Never send recovery words, private keys or screenshots that show them.

<!-- ARTICLE-BODY-BEGIN -->

## Use the issue tracker on the official repository

Open the repository on GitHub and go to its issues tab. Search the closed issues first, because most problems already have an answer there. When you open a new issue, write one problem per issue. The repository and its help tab are described in <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-github-repo.md">official bitFlowers GitHub repository</a>.

## Fix common problems before you post

Three problems cover most tickets. A gift that will not claim has its own error-by-error checklist in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-not-claiming-fix.md">bitFlowers gift not claiming fix</a>.

A transfer that stays pending has its own steps in <a href="https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-transfer-pending-fix.md">bitFlowers transfer pending fix</a>.

A wallet that will not open or connect has its own fixes in <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-not-working.md">bitFlowers wallet not working</a>.

## Details that get a faster answer

Add four facts to every issue: the wallet version from the about screen, your operating system and its version, the full error text as it appears, and the gift reference from your record when the issue concerns a gift. A clear issue with those facts gets triaged faster.

## Download the current release first

Support replies often start with one step: install the newest file from the <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release page</a>. The fix for many reports is already inside that release.

## Keep your keys out of the ticket

Never paste recovery words, a private key or a full screenshot of the wallet screen into an issue, a comment or a private message. The project never needs them and never asks for them. When someone contacts you first and offers help in a direct message, treat it as a scam.

## FAQ

### What is the response time for support?

The project answers issues in the public tracker. Read the open issues first and add your details to a matching one.

### Can support recover my funds?

No. Self-custody means only your recovery words control the wallet, and the project has no way to move your funds.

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
[bitFlowers wallet not working](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-not-working.md)
[bitFlowers gift not claiming fix](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-not-claiming-fix.md)
[bitFlowers transfer pending fix](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-transfer-pending-fix.md)
