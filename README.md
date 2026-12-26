<p align="center"><img src="VEGA-Drive.png" width="84" alt="VEGA Drive logo"></p>

<h1 align="center">VEGA Drive Beta 0.1.3</h1>

<p align="center"><strong>Open a folder from another Windows PC as a read-only drive in File Explorer.</strong></p>

<p align="center"><a href="https://github.com/sherazalica94/VEGA-Drive/releases/download/v0.1.3-beta/VEGA-Drive-Setup.exe"><strong>Download for Windows x64</strong></a> · <a href="#copy-your-first-file">Quick start</a> · <a href="#roman-urdu">Roman Urdu</a> · <a href="#beta-feedback">Send feedback</a></p>

Choose a folder on one computer and send a private invite. The recipient can browse the folder under **This PC** and copy individual files. The original files stay on the sender’s computer. Both PCs must be online during a remote transfer.

## Download for Windows

**Windows 10 and 11 · 64-bit (x64) · Beta 0.1.3**

[Download setup (.exe)](https://github.com/sherazalica94/VEGA-Drive/releases/download/v0.1.3-beta/VEGA-Drive-Setup.exe) · [Download ZIP](https://github.com/sherazalica94/VEGA-Drive/releases/download/v0.1.3-beta/VEGA-Drive-Beta-0.1.3-Windows-x64.zip) · [SHA-256 checksums](https://github.com/sherazalica94/VEGA-Drive/releases/download/v0.1.3-beta/SHA256SUMS.txt) · [Release notes](https://github.com/sherazalica94/VEGA-Drive/releases/tag/v0.1.3-beta)

**Updating from Beta 0.1.1 or 0.1.2** — Choose **Updates → Check & install now** or wait for the automatic check at startup or every six hours. Once installed, finish any transfers, exit VEGA Drive and reopen it. Beta 0.1.0 requires a manual upgrade.

Install the same version on both PCs. If you choose the ZIP, extract it first. This repository contains the user guide and screenshots. The application source is private.

> [!IMPORTANT]
> This beta is unsigned. Windows installation, drive mounting and live Tailscale invitations still need testing. Tests used simulated Tailscale API replies. If Windows blocks the installer, keep security protections enabled. Report the warning without sharing personal details. Test with a non-sensitive sample folder first.

## Tailscale invites

If both PCs can already reach each other, skip to [Copy your first file](#copy-your-first-file). A VEGA Drive folder invite works without an API token.

To connect separate Tailscale networks, open **Tailscale → Invite code** on each PC. Check the PC name and network before you continue.

1. **First use** — Each person performing an API action needs their own personal API access token from [Tailscale Keys](https://console.tailscale.com/admin/settings/keys). Choose **Paste token** in VEGA Drive. Saving the token with Windows protection is optional. Replace it when it expires. Never send the token to another person.
2. **Sending PC** — Select **Share this PC → Generate & copy**, confirm and send the one-time link privately. Sharing may grant access to other permitted services on that PC. Exit node access stays off.
3. **Receiving PC** — Select **Accept PC invite → Paste link**, then confirm **Accept PC invite**. After Tailscale confirms, use the separate folder invite below.

**Invite member** creates a link to join the network as a Member. The recipient signs in with Tailscale. Membership can allow access to more devices. Check network rules and plan limits first. Stopping folder sharing leaves Tailscale permissions unchanged.

## Connection and transfer status

Choose **Tailscale → Open Tailscale** to open the installed Windows client from VEGA Drive. The two computer icons show the sender and receiver. A private address appears when a device name is unavailable. A moving document indicates file activity, including previews. **Idle** means the computers are still connected with no recent file reads.

*These screenshots show the earlier Beta 0.1.0 interface.*

| Setup on both PCs | Connect on the receiving PC |
| :---: | :---: |
| ![Setup with optional Tailscale access and desktop shortcut](Setup.png) | ![Connect a drive using a private invite and an available drive letter](Connect.png) |

## Choose your connection

| Where are the PCs? | What to do |
| --- | --- |
| Same trusted Wi-Fi or Ethernet network | Turn off **Remote access with Tailscale** during setup. The PCs must be able to reach one another. |
| Different locations | Enable **Remote access with Tailscale** and use a shared Tailscale network or [share the sending PC](#tailscale-invites). Check the access rules. Remote transfers use internet data and depend on the available upload and download speeds. |

Setup checks for **Python 3.13 x64 with Tk**, **rclone** and **WinFsp**. It can install missing components with WinGet after approval. Internet access is needed for these downloads. The app uses English controls. This page also includes a Roman Urdu guide.

## Copy your first file

1. **Run setup on both PCs.** Choose **Install & open**, then try **Test drive**. This local test uses a temporary sample file on one PC.
2. On the sending PC, choose **Share folder → Browse**, select a folder with one sample file, choose the correct private network and select **1 hour**. Click **Start sharing** and confirm.
3. On the sending PC, click **Copy invite**. Send the code privately to the intended person. Anyone with the code and network access could read the entire folder, including subfolders and hidden files.
4. On the receiving PC, select **Connect drive → Paste → Check link**. Once the link is verified, select **Connect drive → Open drive**. In **This PC**, look for `R:` or another available drive letter.
5. On the receiving PC, copy the file to a local folder and open the copy. The shared drive is read-only.
6. On the sending PC, choose **Stop sharing** when finished. For a saved connection, **Stop & forget** on the sender stops sharing and clears automatic startup.

Keep both PCs awake, signed in and running VEGA Drive while copying. A disconnected drive may reconnect, but an interrupted file copy needs to be checked and restarted manually.

## Sharing controls

- **Temporary invites** last 1, 4, 12 or 24 hours. Closing the sender’s app ends the session.
- **Auto at sign-in** keeps a saved share available across sign-ins. Use this only for a trusted recipient. The receiving PC can reconnect at sign-in.
- **Read-only SFTP** lets a recipient browse and copy the selected folder. Keep private files outside that folder. Avoid sharing a folder with links, junctions or cloud placeholders.

## Roman Urdu

Dono PCs par setup ke baad **Test drive** chalayein. Ek hi Wi-Fi par Tailscale ka option band kar sakte hain. Agar dono PCs pehle se ek hi Tailscale network par hain, seedha folder share karein.

Alag networks par **Tailscale → Invite code** kholein. Dono users apne account ka API token apne PC par set karein. Token kisi ko na bhejein. Pehle PC par **Share this PC → Generate & copy** dabayein aur sirf link private message mein bhejein. Doosre PC par **Accept PC invite → Paste link** se link accept karein. Ab folder ka alag code banayein.

Pehle PC par **Share folder** mein sample folder chunein. **1 hour** select karke **Start sharing → Copy invite** dabayein. Code sirf doosre shakhs ko private message mein bhejein.

Doosre PC par **Connect drive → Paste → Check link → Connect drive** dabayein. **This PC** mein nayi drive khol kar file apne local folder mein copy karein. Kaam khatam hone par pehle PC se sharing band karein.

## Beta feedback

[Open a new issue](https://github.com/sherazalica94/VEGA-Drive/issues/new) for a setup problem, a bug or a feature request. Mention your Windows version, connection type, the step you tried, and what happened. Please remove tokens, invite codes, personal details, file names and network addresses from screenshots.

For a sensitive issue, follow the [security reporting guide](SECURITY.md). See the [release history](https://github.com/sherazalica94/VEGA-Drive/releases) for test coverage and known limitations.
