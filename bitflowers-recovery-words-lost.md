![bitFlowers recovery words guide](assets/bitflowers-wallet-guide-article-banner.png)

# What to Do If You Lose Your bitFlowers Recovery Words

What you can check first, and why a self-custody wallet cannot reset lost words.

## Downloads - v2.0.1

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitFlowers-wallet-v2.0.1-windows.exe`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitFlowers-wallet-v2.0.1-macos.dmg`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitFlowers-wallet-v2.0.1-LinuxGui.zip`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip) |


Reinstall the current <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a> first if the app itself is damaged or missing on your computer.

The short answer: if the wallet is still open on any computer, back it up again at once. If the recovery words are gone and no wallet holds the keys, nobody can restore the funds, including the bitFlowers team. There is no password reset in a self-custody wallet. Act fast while a wallet is still open.

<!-- ARTICLE-BODY-BEGIN -->

## Check the wallet that is still open

If bitFlowers Wallet still opens on your computer, you still control the funds. Create a new backup of the words from the wallet settings right now and write them on paper. Then send the balance to a fresh wallet that you back up correctly. Speed matters here, so do the backup before anything else.

Open the wallet with the <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a> from the official repository if the program itself does not start.

## Look for the paper copy you stored offline

Search the places where you keep important documents: a safe, a folder, a desk drawer, a family file. Recovery words are often written on a folded sheet or in a notebook. Ask the people who watched you set up the wallet. Never send the words to anyone who offers to help, because an honest helper never needs them.

## Restore on a new computer inside the official wallet

When you find the paper copy, install the wallet on the new computer and choose the restore option. Type the words only into the official bitFlowers desktop app on your own machine. Step-by-step restore help sits in <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-move-computer.md">move the bitFlowers wallet to a new computer</a>.

## Rule out a wallet fault before you assume loss

A wallet that will not open or will not sync is not the same as lost words. Check the connection, restart the app and read the fault checklist in <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-not-working.md">bitFlowers wallet not working</a>. When the app starts and asks for recovery words, the problem is the words, not the software.

## Start a fresh wallet when the words are gone

When no copy exists and no wallet opens, create a new wallet and write the new recovery words on paper immediately. Follow the full backup at <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-first-setup.md">bitFlowers wallet first setup</a>. From then on, keep a second copy in another location.

## FAQ

### Can bitFlowers support recover my wallet for me?

No. bitFlowers Wallet keeps the keys on your computer, so the team has no access to your funds and no way to reset your words.

### Someone online offered to restore my wallet for a fee. Is that real?

No. That offer is a scam. Anyone who asks for your recovery words or a fee to unlock a wallet takes your funds.

### I shared my recovery words by mistake. What now?

Create a new wallet at once, move all funds to it and write down the new words on paper. Treat the old wallet as public.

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

[bitFlowers wallet first setup](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-first-setup.md)
[Move bitFlowers wallet to a new computer](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-move-computer.md)
[bitFlowers wallet not working](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-not-working.md)
[bitFlowers gift scam check](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-scam-check.md)
