# Release history

## VEGA Drive Beta 0.1.0

**Windows x64 · Tag `v0.1.0-beta`**

This beta focuses on copying files between two trusted PCs through Windows File Explorer.

- Choose a local folder and issue a temporary or saved invite.
- Check a link before opening a read-only drive under **This PC**.
- Use a trusted LAN or connect remote PCs through Tailscale.
- Reconnect a saved drive at Windows sign-in and revoke saved sharing from the sender.
- Try **Test drive** before sharing with a second computer.

### Verification

The compiled application modules passed 23 automated checks on Linux, including a local SFTP copy of a 128 MiB test file with a matching checksum, read-only access, invite validation and saved-session recovery. The Windows installer and the five x64 modules were inspected for version, architecture, contents and import compatibility.

### Known limitations

The installer is unsigned. Live Windows installation, Windows credential protection, the WinFsp drive mount and a transfer between two real Windows computers still need verification for this build. Setup can require internet access and administrator approval for third-party components. One active share or connection is supported per Windows user session. A file copy interrupted by a disconnect may need to be restarted.
