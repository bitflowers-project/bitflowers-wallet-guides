![bitFlowers wallet fix guide](assets/bitflowers-wallet-guide-article-banner.png)

# bitFlowers Wallet Not Working: Fixes for Sync and Connection Errors

Work through the fixes in order, from the release file to the network and the disk.

## Downloads - v2.0.1

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitFlowers-wallet-v2.0.1-windows.exe`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitFlowers-wallet-v2.0.1-macos.dmg`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitFlowers-wallet-v2.0.1-LinuxGui.zip`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip) |


Reinstall the current <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a> over the old version as the first fix.

The short answer: install the current release, restart the wallet and the computer, check the internet connection and the system clock, then allow the app through your firewall. These steps clear most sync and connection errors. When the wallet still fails, a clean reinstall from the official release keeps your wallet because your recovery words are on paper.

<!-- ARTICLE-BODY-BEGIN -->

## Install the current release first

Close the wallet, download the file for your system and install it over the old version. An outdated build is the most common cause of a wallet that will not connect. Keep the installer file until the wallet opens cleanly.

Install the official file from the <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release page</a> for your operating system.

## Restart the wallet and check the basics

Close the wallet from the menu, then start it again. If the window stays empty, restart the computer and open the wallet once more. Check the date and time on your system and switch on automatic time, because a wrong clock stops secure connections. The update steps sit in <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-update.md">update the bitFlowers wallet</a>.

## Clear a stuck sync or connection

Check that other sites load in your browser. If they do, the problem sits with the wallet connection: switch off any VPN once and try again, and allow bitFlowers through the Windows firewall or the macOS security prompt. When a transfer is the item that stays pending, the separate checklist is in <a href="https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-transfer-pending-fix.md">bitFlowers transfer pending fix</a>.

A wallet that keeps stopping at the same screen needs a clean reinstall. Write your recovery words on paper first, then install the release again.

## Reinstall without losing your wallet

Uninstall bitFlowers from your computer, then run the installer from the release page again. On first launch choose the restore option and type your recovery words into the official desktop app. The wallet returns with the same balance and history. The backup layout is described in <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-first-setup.md">bitFlowers wallet first setup</a>.

## Ask for help with the right details

When the fixes do not solve it, open an issue on the official repository and add the wallet version, your operating system and the exact error text. The official route is listed in <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-help-support.md">bitFlowers wallet help and support</a>. Never add your recovery words to a ticket, a screenshot or a chat message.

## FAQ

### Why does the wallet show no connection?

A wrong system clock, a firewall block or an outdated release stops the connection. Work through the three fixes above in order.

### Is my money lost when the wallet will not open?

No. Your funds sit on the blockchain, not inside the app. When the app opens again or you restore the wallet from your paper words, the balance returns.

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

[bitFlowers wallet update](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-update.md)
[bitFlowers wallet first setup](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-first-setup.md)
[bitFlowers transfer pending fix](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-transfer-pending-fix.md)
[bitFlowers wallet help and support](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-help-support.md)
