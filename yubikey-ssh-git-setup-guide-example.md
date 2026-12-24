# YubiKey & FIDO2 Security Key Setup Guide: Example (Linux VM, Git, GitHub, Google & Hardware)

This guide covers end-to-end setup for a **3-key hardware security workflow** using **FIDO2 Security Keys** across a Linux laptop, a Windows laptop (with Windows OpenSSH / MobaXterm), mobile devices (phone & iPad), and a remote RHEL / Oracle Linux 8 VM whose system OpenSSH is too old for `ed25519-sk` keys.

> **About this example:** The machines, key roles, file names and key comments below describe one working arrangement. Substitute your own; values in angle brackets (such as `<YOUR_VM_USERNAME>` and `<YOUR_GIT_EMAIL>`) are placeholders.

---

## 1. Hardware, Cables & USB Adapters

Standardizing on **three identical USB-A + NFC keys** (such as the **Yubico Security Key NFC**) gives you a crush-resistant, solid-body design that requires no protective flip case, works natively in USB-A ports, taps wirelessly via NFC on phones, and is **officially supported by Yubico** with simple USB-C-to-USB-A adapters on USB-C laptops and iPads.

### Example 3-Key Role Assignment
One possible arrangement: one key that travels with you, and one key dedicated to each laptop.

* **Key 1 (Portable / Mobile, iPad & Travel Carry): Yubico Security Key NFC (USB-A + NFC)**
  * Solid fiberglass-reinforced body resists bending on a keychain or in a pocket without needing a protective case.
  * Taps wirelessly via **NFC** on phones (Android/iPhone) and plugs into your **iPad's USB-C port** using a compact single-port USB-C-to-USB-A adapter.
  * Also serves as your emergency recovery/spare key for your Google and web accounts since it is enrolled alongside Keys 2 and 3.
* **Key 2 (Work Windows Laptop): Yubico Security Key NFC (USB-A + NFC)**
  * Stays dedicated to your Windows work laptop/dock (via a short USB-A desk extension cable or USB-C-to-USB-A adapter) for work logins and Git/GitHub SSH commit signing.
* **Key 3 (Personal Linux Laptop): Yubico Security Key NFC (USB-A + NFC)**
  * Stays dedicated to your personal Ubuntu laptop (via a short USB-A desk extension cable or USB-C-to-USB-A adapter) for personal logins and Git/GitHub SSH commit signing.
* **Labeling:** Mark each key physically (e.g., colored heat-shrink tubing, a dot of paint, or a small tag) as `Key-1`, `Key-2`, and `Key-3` so you know which credential to revoke in account settings if one is misplaced.

### Cables & Adapters Checklist
* **Single-Port USB-C (Male) to USB-A (Female) Adapters:** Keep 2-3 compact, single-port adapters (such as Apple's USB-C to USB Adapter, Anker, Belkin, or Nonda mini adapters) for your USB-C laptops and iPad. *(Stick to simple single-port adapters rather than multi-port hubs, as Yubico notes multi-port hubs can occasionally interfere with WebAuthn enumeration on iPadOS.)*
* **Short USB-A Desk Extension Cables (1 ft to 3 ft, Male-to-Female):** Run one from each laptop/dock onto your desk so the gold capacitive touch contact is within easy reach without reaching behind a machine or KVM.

---

## 2. Setting Up a Standalone `ssh-keygen` (8.2+) on Your Remote Linux VM

An EL8 VM (RHEL / Oracle Linux 8) ships **OpenSSH 8.0p1**, which lacks `ed25519-sk` support (added in 8.2). Its Git only needs to be 2.34 or later for SSH commit signing (this example used 2.43.7). You do **not** need to touch the system `sshd` service or `/usr/bin/ssh-keygen`. Instead, compile a standalone `ssh-keygen` binary into `~/bin` and tell Git to use it.

### Step 1: Install Build Dependencies on the VM (RHEL / Oracle Linux 8)
```bash
sudo dnf install -y gcc make zlib-devel openssl-devel tar wget
```

### Step 2: Compile a Standalone `ssh-keygen` Binary
*(Note: Because the physical YubiKey stays plugged into your laptop and forwards signatures over `ssh-agent`, the VM's `ssh-keygen` does **not** need `libfido2` installed. It is only used for `-Y sign` and `-Y verify`; never generate `ed25519-sk` keys on the VM. That is done on each laptop in Section 3.)*

```bash
mkdir -p ~/src ~/bin
cd ~/src
wget https://cdn.openbsd.org/pub/OpenBSD/OpenSSH/portable/openssh-9.9p1.tar.gz
tar -xzf openssh-9.9p1.tar.gz
cd openssh-9.9p1

# Build with a clean PATH so the system gcc, ld, and OpenSSL are used
# (excludes Homebrew/Linuxbrew and conda toolchains if present)
CLEAN_PATH=$(echo "$PATH" | tr ':' '\n' | grep -v -e linuxbrew -e miniconda3 | paste -sd:)

PATH="$CLEAN_PATH" ./configure --without-openssl-header-check
PATH="$CLEAN_PATH" make ssh-keygen ssh-add

cp ssh-keygen ssh-add ~/bin/
chmod 755 ~/bin/ssh-keygen ~/bin/ssh-add
```
*(Note: `ssh-add` is built too because the VM's 8.0p1 `/usr/bin/ssh-add` predates the `sk-` key types and may not list your forwarded `sk-ssh-ed25519@openssh.com` key.)*

*(Note: Without `CLEAN_PATH`, `configure` can fail with `error: *** working libcrypto not found, check config.log` even though `openssl-devel` is installed. The cause is a Homebrew/Linuxbrew `ld` earlier in `PATH`: `gcc` uses it to link, and it cannot resolve the EL8 glibc `pthread_*` and `dl*` symbols that `/usr/lib64/libcrypto.so` needs, so the configure test program fails to link. A conda environment can add a second, mismatched OpenSSL to `PATH` as well. Adjust the `grep -v` patterns if your extra toolchains live elsewhere. If a previous `configure` failed, run `make distclean` before retrying.)*

### Step 3: Verify the Standalone Binaries
`ssh-keygen` has no version flag (`-V` is not a version option, and `-h` starts host key generation). Check for the `-Y` signing subcommands Git uses instead:
```bash
~/bin/ssh-keygen -? 2>&1 | grep -- '-Y sign'
# Should print: ssh-keygen -Y sign -f key_file -n namespace file ...
# (/usr/bin/ssh-keygen 8.0p1 prints nothing)

ldd ~/bin/ssh-keygen | grep libcrypto
# Should point to the system /lib64/libcrypto.so.1.1
```

---

## 3. Generating `ed25519-sk` Keys on Each Laptop

Generate a separate hardware-backed SSH keypair on **each laptop** using the key assigned to that laptop (**Key 3** on Personal Linux, **Key 2** on Work Windows). Never copy private key handles between machines.

### Option A: Personal Ubuntu Laptop (`OpenSSH 8.9p1` - Key 3)
1. Plug **Key 3** into your personal Ubuntu laptop (directly or via a USB-C-to-USB-A adapter).
2. Generate the keypair (omit `-O resident -O verify-required` if you also use Bitbucket Data Center, as certain Bitbucket versions require standard non-resident `ed25519-sk` key handles):
   ```bash
   ssh-keygen -t ed25519-sk -f ~/.ssh/id_ed25519_sk_personal -C "personal-laptop-key3"
   ```
3. When prompted, **touch the gold contact** on Key 3. Optionally set a passphrase on the local key handle file.
4. Load the key into your local `ssh-agent`:
   ```bash
   eval "$(ssh-agent -s)"
   ssh-add ~/.ssh/id_ed25519_sk_personal
   ```

### Option B: Windows Work Laptop (`OpenSSH 9.5` / `MobaXterm 10.x` - Key 2)
1. Plug **Key 2** into your Windows work laptop (directly or via a USB-C-to-USB-A adapter).
2. Open **PowerShell** (using Windows' native OpenSSH 9.5 ensures clean integration with Windows Security WebAuthn prompts) and run:
   ```powershell
   ssh-keygen -t ed25519-sk -f "$env:USERPROFILE\.ssh\id_ed25519_sk_work" -C "work-laptop-key2"
   ```
3. Touch **Key 2** when the **Windows Security** dialog appears.
4. Enable and start the Windows OpenSSH Authentication Agent service so keys persist across sessions:
   ```powershell
   Set-Service -Name ssh-agent -StartupType Automatic
   Start-Service ssh-agent
   ssh-add "$env:USERPROFILE\.ssh\id_ed25519_sk_work"
   ```
5. **If using MobaXterm:** MobaXterm uses its own SSH client and does **not** read `C:\Users\<you>\.ssh\config`, so `ForwardAgent yes` in that file has no effect on MobaXterm sessions.
   * In **Settings > Configuration > SSH**, set MobaXterm's SSH agent to the **Windows SSH agent**, so it uses the keys loaded with `ssh-add` above.
   * Enable agent forwarding **per session**: edit each saved session (right-click > **Edit session**) and turn on agent forwarding in its SSH settings. No MobaXterm restart is needed; open a new connection to test.
   * Verify on the VM with `~/bin/ssh-add -L | grep sk-ssh` (it should show `work-laptop-key2`). If nothing is forwarded, connect once with `ssh my-dev-vm` from PowerShell: if that works, the problem is the MobaXterm session setting, not the Windows agent.

---

## 4. Configuring SSH Agent Forwarding & ProxyJump to Your Remote VM

On **both** laptops, configure `~/.ssh/config` to forward your local `ssh-agent` to the remote VM so Git inside the VM can request signatures from the YubiKey on your desk.

### Direct Connection (Single Hop)
```sshconfig
Host my-dev-vm
    HostName <VM_IP_OR_HOSTNAME>
    User <YOUR_VM_USERNAME>
    ForwardAgent yes
```

### Multi-Hop Connection via `ProxyJump` (Bastion / Jump Host)
If you connect to your server VM through an intermediate bastion or jump host, place `ForwardAgent yes` on the **target VM** (and keep it off the jump host unless needed). `ProxyJump` tunnels the encrypted connection end-to-end so the jump host never sees your agent socket:

```sshconfig
Host bastion
    HostName <BASTION_IP_OR_HOSTNAME>
    User <BASTION_USERNAME>
    ForwardAgent no

Host my-dev-vm
    HostName <INTERNAL_VM_IP_OR_HOSTNAME>
    User <YOUR_VM_USERNAME>
    ProxyJump bastion
    ForwardAgent yes
```

*Security Note:* Only enable `ForwardAgent yes` on trusted hosts you control, never globally (`Host *`). Because `ed25519-sk` requires a physical finger tap for every signature, even a compromised remote host cannot silently use your key without your touch.

### Keep the Forwarded Agent in the VM's `~/.bashrc`
When you log in with agent forwarding, `sshd` sets `SSH_AUTH_SOCK` to the forwarded socket **before** `~/.bashrc` runs. Any startup code that starts or picks another agent (`eval $(ssh-agent)`, `ssh-find-agent -a`, `keychain`, and so on) silently replaces it, and `~/bin/ssh-add -L` on the VM then lists only VM keys.

Use an agent block like this in `~/.bashrc` on the VM. It keeps a live forwarded agent; otherwise it uses one dedicated local agent at a fixed path; and it loads VM-local keys only into that local agent:

```bash
if [ -n "$SSH_AUTH_SOCK" ] && [ -S "$SSH_AUTH_SOCK" ]; then
	_agent_forwarded=1   # keep the agent forwarded by this SSH login
else
	# use a dedicated local agent at a fixed path, not whatever socket
	# can be found (that may be another session's forwarded agent)
	export SSH_AUTH_SOCK=~/.ssh/agent-local.sock
	ssh-add -l > /dev/null 2>&1
	if [ $? -eq 2 ]; then   # 2 = no agent listening on the socket
		rm -f "$SSH_AUTH_SOCK"
		eval $(ssh-agent -a "$SSH_AUTH_SOCK") > /dev/null
	fi
fi

# load VM keys only into a local agent, never into a forwarded one
# (a forwarded Windows agent would store them persistently in the registry)
if [ -z "$_agent_forwarded" ]; then
	ssh-add ~/.ssh/<VM_KEY_1>
	ssh-add ~/.ssh/<VM_KEY_2>
fi
unset _agent_forwarded
```

* **Why not load VM keys into a forwarded agent:** `ssh-add` would add them to the **laptop's** agent. The Windows OpenSSH agent saves added keys in the registry, where they survive reboots, so copies of the VM's private keys would stay on the work laptop. To remove ones already there, run `ssh-add -d ~/.ssh/<VM_KEY_1> ...` on the VM while forwarded, then check with `ssh-add -L` in PowerShell.
* **Why a fixed local socket:** a "find any agent" helper can pick up **another session's** forwarded agent and load VM keys into that machine's agent.
* **Checking forwarded keys:** use `~/bin/ssh-add -L` on the VM; the VM's `/usr/bin/ssh-add` (8.0p1) may not list `sk-` keys. Each login that requests forwarding gets a `/tmp/ssh-*/agent.<pid>` socket; if your session has none, the client never asked for forwarding.
* **On the Linux laptop:** the same block works there; the desktop session's agent counts as an agent that is already running.

---

## 5. Configuring Git and GitHub for Commit Signing (GitHub Repos Only)

This setup uses YubiKey (SSH) signing **only in repositories with a GitHub remote**. All other repositories keep your existing signing setup (for example GPG). That includes Bitbucket Cloud, which does not accept `sk` keys.

| Piece | Job |
| :--- | :--- |
| `includeIf` lines in `~/.gitconfig` | Decide **whether** a repo uses SSH signing (GitHub remotes only). |
| `~/.gitconfig-github` | Holds the SSH signing settings. |
| `~/.ssh/git-signing-key.pub` | Decides **which** key signs: the YubiKey forwarded from the laptop you are on, refreshed by `~/.bashrc` at login. |
| `~/.ssh/allowed_signers` | Decides which keys are **trusted** when verifying signatures on the VM. |

### Step 1: Register Public Keys on GitHub & Bitbucket
Copy the contents of each laptop's `.pub` file (`cat ~/.ssh/id_ed25519_sk_*.pub`):

* **GitHub:**
  1. Go to **Settings > SSH and GPG keys > New SSH key**.
  2. Set **Key type** to **Signing Key** (add it a second time as **Authentication Key** if you also want to use the key for `git push`/`git pull` over SSH).
  3. Paste the `sk-ssh-ed25519@openssh.com ...` public key string and save (repeat for both Key 2 and Key 3).
  4. Make sure your Git author email (`git config user.email`) is a **verified** email on your GitHub account, or GitHub will not mark signed commits as Verified.
* **Bitbucket (Cloud & Data Center):**
  * **Bitbucket Cloud (`https://bitbucket.org`):** Does **not** accept `sk-ssh-ed25519@openssh.com` keys. **Personal settings > SSH keys > Add key** rejects the YubiKey public key (tested December 2026). Keep using a regular (non-`sk`) SSH key, or HTTPS with an app password or API token, for Bitbucket Cloud. Commits signed with the YubiKey key still carry valid SSH signatures that you can verify locally, but Bitbucket Cloud will not show them as verified.
  * **Bitbucket Data Center (8.15+):** Go to **Manage account > SSH keys > Add key**, paste the public key, and ensure it is enabled for commit signing.

### Step 2: Create `~/.gitconfig-github` on the VM
These settings apply only to GitHub repos (see Step 3). Use full paths:

```ini
# SSH commit signing with the forwarded YubiKey, for GitHub repos only.
# Loaded by includeIf in ~/.gitconfig; other repos keep their own signing setup.
# ~/.ssh/git-signing-key.pub is refreshed by ~/.bashrc from the forwarded agent.
[gpg]
	format = ssh
[gpg "ssh"]
	program = /home/<YOUR_VM_USERNAME>/bin/ssh-keygen
	allowedSignersFile = /home/<YOUR_VM_USERNAME>/.ssh/allowed_signers
[user]
	signingkey = /home/<YOUR_VM_USERNAME>/.ssh/git-signing-key.pub
```

### Step 3: Load It for GitHub Remotes Only (`~/.gitconfig`)
Add these lines at the **end** of `~/.gitconfig`, one `includeIf` per remote URL form you use:

```ini
# GitHub repos: SSH signing with the forwarded YubiKey (see ~/.gitconfig-github)
# must stay after [user] so it overrides user.signingkey
[includeIf "hasconfig:remote.*.url:https://github.com/**"]
	path = ~/.gitconfig-github
[includeIf "hasconfig:remote.*.url:git@github.com:*/**"]
	path = ~/.gitconfig-github
```

Make sure commit signing is turned on (skip this if `git config --global --get commit.gpgsign` already prints `true`):
```bash
git config --global commit.gpgsign true
```

* **Order matters:** Git uses the last value it reads, so the `includeIf` lines must come after your `[user]` section to override a GPG `user.signingkey` there.
* **SSH host aliases:** If you clone through an alias from `~/.ssh/config` (for example `<your-github-alias>:owner/repo.git`), add a matching `includeIf` with the pattern `<your-github-alias>:*/**`.
* **Use `*/**` after the colon, not `**`:** `**` only matches across `/` when it sits next to a slash, so `git@github.com:**` silently fails to match.
* **Requirements:** `hasconfig:remote.*.url:` needs Git 2.36 or later.
* **Check a repo:** inside a GitHub clone, `git config --show-origin gpg.format` should print `ssh` from `~/.gitconfig-github`. In a non-GitHub repo it should print nothing (or your previous setting).

### Step 4: Refresh the Signing Key File at Login (`~/.bashrc`)
Add this to `~/.bashrc` on the VM, **after** the agent block from Section 4:

```bash
# GitHub SSH commit signing: save the forwarded YubiKey public key
# where ~/.gitconfig-github expects it (Key 2 or Key 3, per laptop)
_sk_pub=$(~/bin/ssh-add -L 2>/dev/null | grep '^sk-ssh-ed25519@openssh.com ' | head -n 1)
if [ -n "$_sk_pub" ] && [ "$_sk_pub" != "$(cat ~/.ssh/git-signing-key.pub 2>/dev/null)" ]; then
	echo "$_sk_pub" > ~/.ssh/git-signing-key.pub
fi
unset _sk_pub
```

*(Why a file: Git refuses to sign with SSH when `user.signingkey` is blank (`error: user.signingKey needs to be set for ssh signing`), and the global `user.signingkey` stays your GPG key for other repos. Pointing GitHub repos at a file that each login rewrites means the key always matches the laptop you connected from. When no YubiKey is forwarded, the file is left alone.)*

### Step 5: Set Up `allowed_signers` for Local Signature Verification
The `.pub` files live on the laptops, so read each public key from the forwarded agent instead. Run this once from a VM session opened from **each** laptop:

```bash
~/bin/ssh-add -L | grep '^sk-ssh-ed25519@openssh.com ' | sed 's/^/<YOUR_GIT_EMAIL> namespaces="git" /' >> ~/.ssh/allowed_signers
chmod 600 ~/.ssh/allowed_signers
```

`cat ~/.ssh/allowed_signers` should then show two lines, ending in `personal-laptop-key3` and `work-laptop-key2`. `namespaces="git"` limits these keys to Git signatures. GitHub does not use this file; it checks the signing keys registered on your account (Step 1).

### Step 6: Test a Signed Commit on the VM
Test in a scratch repo **with a GitHub remote** (a repo without one uses your other signing setup):

```bash
cd $(mktemp -d) && git init -q && git remote add origin https://github.com/<YOUR_GITHUB_USER>/test.git
git commit --allow-empty -m "test signed commit"
# Touch Key 2 (Windows) or Key 3 (Linux) when prompted!
git log --show-signature -1
```

Expected:
```
Good "git" signature for <YOUR_GIT_EMAIL> with ED25519-SK key SHA256:...
```

Compare the fingerprint with `~/bin/ssh-keygen -lf ~/.ssh/git-signing-key.pub`. Then open a **new** VM session from the other laptop and repeat: the fingerprint should change to that laptop's key. GitHub's **Verified** badge appears once you push a signed commit to a real repository.

---

## 6. Setting Up Google Account, Phones & iPad MFA

Your security keys work out of the box for Google accounts, banks, password managers, and any site supporting **Passkeys** or **Security Keys (FIDO2/WebAuthn)**.

### Enrolling All 3 Keys on Your Google Account
1. On your laptop, sign in to [myaccount.google.com](https://myaccount.google.com) and navigate to **Security > How you sign in to Google**.
2. Select **Passkeys and security keys** (or **2-Step Verification > Add security key**).
3. Click **Create a passkey** or **Use another device > USB security key**.
4. Insert **Key 1**, touch the gold contact when prompted, and name it clearly (e.g., `Key-1 Portable Mobile/iPad`).
5. Immediately repeat the process for **Key 2** (`Key-2 Work Windows`) and **Key 3** (`Key-3 Personal Linux`).
6. *(Optional)* To enforce maximum phishing protection on Google, scroll down in **2-Step Verification** or **Google Advanced Protection Program** and enroll your keys - note that Advanced Protection requires at least two physical keys registered (which your 3-key setup exceeds).

### Using Key 1 on Phones vs. iPad
* **Android & iPhone (Tap via NFC - No Plugging Required):**
  * When signing into Google, a bank, or an app on your phone, choose **Use security key / Passkey on another device > NFC**.
  * Hold **Key 1** flat against the upper back (Android) or top edge (iPhone) for 1-2 seconds until the phone vibrates or chimes.
* **iPad (Plug In via Single-Port USB-C-to-USB-A Adapter):**
  * Apple does not include NFC hardware in any iPad model, so tapping will not work.
  * Connect **Key 1** into a simple **single-port USB-C male to USB-A female adapter**, plug it directly into the iPad's USB-C port (not the Magic Keyboard's power-only hinge port), and tap the gold capacitive sensor when prompted.
  * *Browser Note on iPadOS:* Apple restricts full FIDO2/WebAuthn hardware security key prompts primarily to **Safari** and native iOS/iPadOS login sheets. If a third-party browser (such as Brave) does not trigger the USB security key prompt on a specific site, complete that login in Safari.

### General Day-to-Day YubiKey Best Practices
* **Enroll all 3 keys in one sitting:** Whenever you add hardware 2FA to a bank, email provider, or cloud account, register **Key 1**, **Key 2**, and **Key 3** during the same session so every device has seamless login access and you always have multiple keys enrolled in case one is lost.
* **Set a FIDO2 PIN:** Use Chrome/Edge (`chrome://settings/securityKeys`) or the Yubico Authenticator desktop app to set a 6+ digit FIDO2 PIN on each key. Many passkey sites require a PIN plus physical touch.
* **Do not delete backup recovery codes:** Keep printed/offline recovery codes for critical accounts stored safely in case a site ever resets its WebAuthn configuration.

---

## 7. Quick Troubleshooting Checklist

If `git commit`, SSH authentication, or mobile login fails, work through these checks in order:

| Symptom / Error Message | Likely Cause | Fix |
| :--- | :--- | :--- |
| **`sign_and_send_pubkey: signing failed for ED25519-SK: agent refused operation`** | Wrong YubiKey plugged in (e.g., Key 2 vs. Key 3), key not added to local `ssh-agent`, or Windows/MobaXterm WebAuthn mismatch. | 1. Verify the matching YubiKey (**Key 3** on Linux, **Key 2** on Windows) is plugged into the active laptop.<br>2. Run `ssh-add -L` locally; if missing, run `ssh-add ~/.ssh/id_ed25519_sk_*`.<br>3. On Windows, ensure the Windows `ssh-agent` service is running. In MobaXterm, ensure the SSH agent is set to the **Windows SSH agent** and agent forwarding is enabled in that session's settings. |
| **`error: Load key "...": invalid format`** or **`unknown key type sk-ssh-ed25519`** on VM | Git is still calling the VM's old `/usr/bin/ssh-keygen` (8.0p1) instead of `~/bin/ssh-keygen`. | Inside the repo, run `git config --show-origin gpg.ssh.program` and confirm it returns `/home/<user>/bin/ssh-keygen` from `~/.gitconfig-github`. `~/bin/ssh-keygen -? 2>&1 | grep -- '-Y sign'` should print a usage line. |
| **`start_helper: helper "/usr/local/libexec/ssh-sk-helper" unusable: No such file or directory`** then **`Key enrollment failed`** | `ssh-keygen -t ed25519-sk` was run on the VM. The VM's `~/bin/ssh-keygen` is built without `libfido2` and no YubiKey is attached there. | Generate keys on the laptop with the YubiKey plugged in (Section 3), using that laptop's own `ssh-keygen`. |
| **Forwarded YubiKey key missing on the VM** (`~/bin/ssh-add -L` lists only VM keys) | Shell startup on the VM replaced the forwarded `SSH_AUTH_SOCK` (for example `eval $(ssh-agent)` or `ssh-find-agent -a` in `~/.bashrc`), or the client never requested forwarding. | Use the agent block from Section 4 in `~/.bashrc`. Run `ls /tmp/ssh-*/agent.*`: if your login created no socket, enable forwarding on the client (`ForwardAgent yes` for Windows/Linux OpenSSH; the per-session setting in MobaXterm, which ignores `~/.ssh/config`). |
| **`error: user.signingKey needs to be set for ssh signing`** in a GitHub repo | `~/.ssh/git-signing-key.pub` does not exist yet, because no YubiKey was forwarded when a shell last started. | Log in from a laptop with its YubiKey loaded in the agent, open a new shell, and check `cat ~/.ssh/git-signing-key.pub`. |
| **GitHub repo commits are still signed with GPG** (or not with the YubiKey) | The repo's remote URL does not match any `includeIf` pattern in `~/.gitconfig`. | Run `git remote -v` and `git config --show-origin gpg.format` in the repo. Add an `includeIf` for that URL form, using `*/**` after the colon (Section 5, Step 3). |
| **Signing fails with `agent refused operation` after switching laptops** | `~/.ssh/git-signing-key.pub` still holds the other laptop's key (for example in a shell opened before you switched laptops). | Open a new shell so `~/.bashrc` refreshes the file. Compare `~/bin/ssh-keygen -lf ~/.ssh/git-signing-key.pub` with `~/bin/ssh-add -l`. |
| **`ssh-keygen: Cannot download internal provider` or `libfido2` missing** on local Ubuntu | `libfido2-1` library is missing on the local Linux laptop where Key 3 is plugged in. | Run `sudo apt update && sudo apt install -y libfido2-1` on the local Ubuntu laptop (not needed on the remote VM). |
| **YubiKey blinks, then times out during `git commit`** | Physical touch prompt timed out (usually ~15-30 seconds) or Windows Security popup appeared behind another window. | Re-run `git commit`, watch for the flashing gold ring on the YubiKey (or Windows Security taskbar flash), and tap promptly. |
| **Security key not detected on iPad** | Trying to tap via NFC (unsupported on iPad), plugged into the Magic Keyboard's power-only port, using a multi-port hub, or using a non-Safari browser. | Connect **Key 1** via a single-port USB-C-to-USB-A adapter directly into the **iPad's own USB-C port** and sign in using **Safari**. |
| **Google: `We weren't able to save your changes. Return to your account settings, and try again.`** after touching a new key, or the new key gets `This security device doesn't look familiar` at sign-in | A stale or broken passkey already on the account (for example, a duplicate Windows Hello passkey left behind after Windows recreated its own) makes the save fail. The touch succeeds, but Google never stores the new key. "Try it out" can still pass using a different authenticator. | 1. In **myaccount.google.com > Security > Passkeys and security keys**, delete stale or duplicate entries (keep at least one working key or passkey so you are not locked out).<br>2. Unplug all keys, open the page fresh, and re-enter your password.<br>3. Plug in **one** key, enroll it, and name it immediately.<br>4. Sign out and sign in with that key before enrolling the next one. |
| **`git log --show-signature` reports `No signature` or `Good "git" signature with UNVERIFIED key`** | Public key is missing from `~/.ssh/allowed_signers` on the VM. | Append `<email> namespaces="git" <sk-ssh-ed25519 pubkey>` to `~/.ssh/allowed_signers` (Section 5, Step 5) and verify that `git config --show-origin gpg.ssh.allowedSignersFile`, run inside the repo, points to it. |
| **`configure: error: *** working libcrypto not found`** while building `ssh-keygen` on the VM | A Homebrew/Linuxbrew `ld` (or a conda toolchain) earlier in `PATH` cannot link against the system `libcrypto.so`, even with `openssl-devel` installed. | Run `make distclean`, then repeat `configure` and `make` with `PATH="$CLEAN_PATH"` as shown in Section 2, Step 2. The real linker error is in `config.log`. |
