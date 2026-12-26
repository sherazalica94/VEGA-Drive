<p align="center"><img src="VEGA-Drive.png" width="84" alt="VEGA Drive logo"></p>

<h1 align="center">VEGA Drive Beta 0.1.4</h1>

<p align="center"><strong>Open a folder from another Windows PC as a read-only drive in File Explorer.</strong></p>

<p align="center"><a href="https://github.com/sherazalica94/VEGA-Drive/releases/download/v0.1.4-beta/VEGA-Drive-Setup.exe"><strong>Download for Windows x64</strong></a> · <a href="#copy-your-first-file">Quick start</a> · <a href="#roman-urdu">Roman Urdu</a> · <a href="#beta-feedback">Send feedback</a></p>

Choose a folder on one computer and send a private invite. The recipient can browse the folder under **This PC** and copy individual files. The original files stay on the sender’s computer. Both PCs must be online during a remote transfer.

## Download for Windows

**Windows 10 and 11 · 64-bit (x64) · Beta 0.1.4**

[Download setup (.exe)](https://github.com/sherazalica94/VEGA-Drive/releases/download/v0.1.4-beta/VEGA-Drive-Setup.exe) · [Download ZIP](https://github.com/sherazalica94/VEGA-Drive/releases/download/v0.1.4-beta/VEGA-Drive-Beta-0.1.4-Windows-x64.zip) · [SHA-256 checksums](https://github.com/sherazalica94/VEGA-Drive/releases/download/v0.1.4-beta/SHA256SUMS.txt) · [Release notes](https://github.com/sherazalica94/VEGA-Drive/releases/tag/v0.1.4-beta)

**Updating from Beta 0.1.1, 0.1.2 or 0.1.3** — Choose **Updates → Check & install now** or wait for the automatic check at startup or every six hours. Once installed, finish any transfers, exit VEGA Drive and reopen it. Beta 0.1.0 requires a manual upgrade.

**Starting with this setup and future in-app updates**, choose **Close & reopen** when you see **Update successful**. Choose **Later** to finish working first. Click **Updated** to return to the restart dialog. Restarting ends temporary sessions. Saved connections will try to reconnect.

Install the same version on both PCs. If you choose the ZIP, extract it first. This repository contains the user guide and screenshots. The application source is private.

> [!IMPORTANT]
> This beta is unsigned. Windows installation, drive mounting and live Tailscale invitations still need testing. Tests simulated browser launches and Windows restart calls. If Windows blocks the installer, keep security protections enabled. Report the warning without sharing personal details. Test with a non-sensitive sample folder first.

## Tailscale invites

**No Tailscale API token is needed.** If the receiving PC can already reach the sender, go straight to [Copy your first file](#copy-your-first-file).

1. On the sending PC, select **Tailscale → Invite code → Share this PC**. On the official [Machines page](https://console.tailscale.com/admin/machines), find this PC. Choose **… → Share → Copy invite link → Copy share link**. Leave the reusable link option off and send the full link privately.
2. On the receiving PC, copy the link. Choose **Tailscale → Invite code → Paste**. **Accept** opens the official page in your browser. Verify the sender and confirm on Tailscale. **Decline** removes the invitation locally without sending a reply or revoking the link.
3. Share the folder using a separate VEGA Drive code. **Paste → Accept** checks a folder code inside the app. Once verified, choose **Connect drive** to mount it.

Sharing a PC can expose other services allowed by network rules. Both sides need a Tailscale role that permits sharing or acceptance. [Review Tailscale sharing permissions](https://tailscale.com/docs/features/sharing). Use **Invite member** only if the person should join your network. It opens the [Users page](https://console.tailscale.com/admin/users). Stopping a folder share leaves Tailscale permissions unchanged.

**Upgrading from 0.1.3?** VEGA Drive removes the old token file from this PC. If you issued a token solely for VEGA Drive, revoke it separately in Tailscale Keys.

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

Alag networks par **Tailscale → Invite code → Share this PC** dabayein. Tailscale ki website par apne PC ke saamne **… → Share → Copy invite link → Copy share link** chunein. Link private message mein bhejein. Doosre PC par **Tailscale → Invite code → Paste → Accept** dabayein aur browser mein Tailscale par confirm karein. **Decline** sirf app mein paste kiya hua link hata deta hai. API token ki zaroorat nahi hai.

Pehle PC par **Share folder** mein sample folder chunein. **1 hour** select karke **Start sharing → Copy invite** dabayein. Code sirf doosre shakhs ko private message mein bhejein.

Doosre PC par **Connect drive → Paste → Check link → Connect drive** dabayein. **This PC** mein nayi drive khol kar file apne local folder mein copy karein. Kaam khatam hone par pehle PC se sharing band karein.

## Beta feedback

[Open a new issue](https://github.com/sherazalica94/VEGA-Drive/issues/new) for a setup problem, a bug or a feature request. Mention your Windows version, connection type, the step you tried, and what happened. Please remove tokens, invite codes, personal details, file names and network addresses from screenshots.

For a sensitive issue, follow the [security reporting guide](SECURITY.md). See the [release history](https://github.com/sherazalica94/VEGA-Drive/releases) for test coverage and known limitations.
