![bitFlowers wallet review guide](assets/bitflowers-wallet-guide-article-banner.png)

# bitFlowers Wallet Review: Safety Official Download and Risk

How the bitFlowers wallet works, what it protects, and which risks stay with you.

## Downloads - v2.0.1

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitFlowers-wallet-v2.0.1-windows.exe`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitFlowers-wallet-v2.0.1-macos.dmg`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitFlowers-wallet-v2.0.1-LinuxGui.zip`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip) |


Start from the official <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a> when you install or reinstall the wallet.

The short answer: bitFlowers Wallet is an official open-source desktop wallet from the bitflowers-project account. It is self-custody, so your recovery words stay on your computer and on paper, and the project never asks for them. Each download is checked with a SHA-256 checksum. Two risks stay with you: losing the recovery words and sending to a wrong address.

<!-- ARTICLE-BODY-BEGIN -->

## Open source and official releases

The source code, the releases and the checksums are public in the bitFlowers repository on the bitflowers-project account. Anyone can read the code and compare every release file with the published SHA-256 value. The repository guide is <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-github-repo.md">official bitFlowers GitHub repository</a>.

## Self-custody: who holds the keys

The wallet runs on your computer and keeps the keys there. No account, no login server and no custody sit between you and the funds. That protects you from account freezes and service shutdowns. It also means a lost paper backup cannot be reset by anyone, as explained in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-who-holds-gift.md">who holds a bitFlowers gift</a>.

## Checks that protect your download

Download only from the release page, then run the checksum command from the install section below and compare the two strings. When they match, the file is identical to the one the project built. The platform files and the checksum table are on the <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-download.md">bitFlowers wallet download page</a>.

## Risks that stay with the user

Three risks need your own care. Recovery words on paper can be lost, so store a second copy in another place. A blockchain send is final, so check the address and the network before you confirm. Fake gift offers, fake wallet pages and requests for recovery words are common, so read the warning signs in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-scam-check.md">bitFlowers gift scam check</a>.

## What bitFlowers never asks

The project never asks for recovery words, private keys or a fee to release a gift or a token. Any message that does is not from bitFlowers. Report it and close it, and keep the official <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release page</a> as your only download source.

## FAQ

### Is bitFlowers a legitimate project?

Yes. bitFlowers Wallet is open source, the releases are public on the official account and every file carries a SHA-256 checksum.

### Is there a risk I could lose money?

Yes. Key loss, a wrong address on a send and a scam message are real risks, and self-custody puts the first two in your hands. The guides in this hub cover each one.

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
[Who holds a bitFlowers gift](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-who-holds-gift.md)
[bitFlowers wallet download](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-download.md)
[bitFlowers gift scam check](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-scam-check.md)
