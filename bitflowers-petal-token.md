![bitFlowers PETAL token guide](assets/bitflowers-wallet-guide-article-banner.png)

# What Is PETAL? The bitFlowers Token Explained

What PETAL is, how it relates to the wallet, and how to handle it safely.

## Downloads - v2.0.1

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitFlowers-wallet-v2.0.1-windows.exe`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitFlowers-wallet-v2.0.1-macos.dmg`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitFlowers-wallet-v2.0.1-LinuxGui.zip`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip) |


Use the current <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a> when you view or manage PETAL inside the wallet.

The short answer: PETAL is the bitFlowers project token. You manage it inside the bitFlowers desktop wallet next to your Bitcoin and USDT. Treat any message that offers free PETAL, an airdrop or a fee to release tokens as a scam, because genuine bitFlowers messages never ask for your recovery words or an upfront payment.

<!-- ARTICLE-BODY-BEGIN -->

## Where PETAL sits in the bitFlowers wallet

PETAL belongs to the bitFlowers project and appears in the same desktop app as the rest of your holdings. The wallet holds the keys on your computer, so the token follows the same self-custody rules as Bitcoin and USDT. Read what that means at <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-who-holds-gift.md">who holds a bitFlowers gift</a>.

## Send and receive PETAL carefully

A token transfer is final once you confirm it. Check the receiving address and the network on the confirmation screen before you press send, and make a small test transfer the first time you send to a new address. The full pre-send checklist sits in <a href="https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-confirm-before-send.md">check before you confirm a crypto send</a>.

## Fake token offers and giveaways

Scammers copy token names and send messages that promise free PETAL for a small fee or for your recovery words. The project never asks for recovery words, private keys or an upfront fee, and there is no claim that needs them. Learn the signs in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-scam-check.md">bitFlowers gift scam check</a>.

## Check the official project source

The bitflowers-project account and its bitFlowers repository are the official source for the wallet, its releases and its checksums. When a post, a video or a message describes a PETAL feature you cannot find in the official app, treat it as unconfirmed until the repository lists it. The repository guide is <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-github-repo.md">official bitFlowers GitHub repository</a>.

## Review the project risk position

PETAL is a project token, not a bank deposit. Read the plain-language risk notes in <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-review-safety.md">bitFlowers wallet safety review</a> before you hold or send it.

Open the release notes and check the official <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release page</a> for the current app.

## FAQ

### Is PETAL the same as Bitcoin?

No. PETAL is the bitFlowers project token. Bitcoin is a separate network that the wallet also supports for sends and gifts.

### Do I need PETAL to send a bitFlowers gift?

No. bitFlowers gifts are sent in Bitcoin and USDT from the wallet.

### Can PETAL be converted to cash?

The wallet shows and transfers PETAL. Check the official repository for the current list of supported operations before you plan a conversion.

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

[bitFlowers wallet safety review](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-review-safety.md)
[Who holds a bitFlowers gift](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-who-holds-gift.md)
[bitFlowers gift scam check](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-scam-check.md)
[bitFlowers GitHub repository](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-github-repo.md)
