# yubikey-setup

An example guide for using FIDO2 security keys (such as the Yubico Security Key NFC) for SSH, Git commit signing and web account sign-in across several machines.

See [yubikey-ssh-git-setup-guide-example.md](yubikey-ssh-git-setup-guide-example.md).

## What it covers

- A 3-key arrangement: one travel/recovery key, and one key dedicated to each laptop.
- Generating hardware-backed `ed25519-sk` SSH keys on Linux and Windows (Windows OpenSSH and MobaXterm).
- SSH agent forwarding to a remote Linux VM, including a `~/.bashrc` agent block that keeps the forwarded agent instead of replacing it.
- Building a standalone `ssh-keygen` / `ssh-add` (OpenSSH 9.9p1) on an EL8 VM whose system OpenSSH (8.0p1) predates `sk` keys, without touching the system `sshd`.
- SSH commit signing for **GitHub repositories only**, using `includeIf "hasconfig:remote.*.url:..."`, while other repositories keep their existing (for example GPG) signing.
- Enrolling all three keys on a Google account, and using them on phones (NFC) and iPad (USB-C).
- A troubleshooting table built from problems actually hit during setup.

## Notes

- Bitbucket Cloud does not accept `sk-ssh-ed25519@openssh.com` keys (tested December 2026), so the guide keeps regular SSH keys and GPG signing for Bitbucket.
- Machine names, key roles and file names are examples; values in angle brackets are placeholders.
- Code blocks are written to be copied from the raw Markdown, so characters inside them are not escaped for rendered viewers.

## License

[MIT](LICENSE)

