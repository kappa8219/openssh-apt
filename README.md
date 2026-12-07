# openssh-apt

APT repository with **OpenSSH 10.6p2** (Debian `1:10.6p2`, rebuilt for **Ubuntu 26.04 "resolute"**),
built and signed automatically by GitHub Actions and served from GitHub Pages.

- **Repo URL:** `https://kappa8219.github.io/openssh-apt/`
- **Suite / component / arch:** `stable` / `main` / `amd64`
- **Packages:** `openssh-client`, `openssh-server`, `openssh-sftp-server`, `openssh-common`, `ssh`, ...
- **Signing key:** [`keyring.asc`](keyring.asc) (fingerprint `E83513A960F63B6CCFACD56EFF445914BDA334DF`)

## Use it on an Ubuntu 26.04 host

```bash
# 1. trust the repo signing key
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://kappa8219.github.io/openssh-apt/keyring.asc | sudo tee /etc/apt/keyrings/openssh-apt.asc > /dev/null

# 2. add the source (deb822 format)
sudo tee /etc/apt/sources.list.d/openssh-apt.sources <<'EOF'
Types: deb
URIs: https://kappa8219.github.io/openssh-apt/
Suites: stable
Components: main
Architectures: amd64
Signed-By: /etc/apt/keyrings/openssh-apt.asc
EOF

# 3. install / upgrade
sudo apt update
sudo apt install openssh-client openssh-server
```

Verify what you get before installing:

```bash
apt policy openssh-server   # should show 1:10.6p2-... from the openssh-apt source
```

## Safety notes

- When upgrading `openssh-server` on a remote host, **keep an existing SSH/console session open**,
  run `sudo sshd -t`, and confirm a **new** login works before closing the old session.
- `1:10.6p2-...` is higher than Ubuntu's `1:10.2p1-2ubuntu3.x`, so `apt upgrade` will switch to these
  packages and Ubuntu's `resolute-security` OpenSSH updates will no longer apply to that host.
  Watch upstream OpenSSH / Debian security advisories and bump `OPENSSH_DSC` in the workflow.
- Debian's packaging ships the systemd `ssh.socket` / `Type=notify` integration, so Ubuntu's
  socket-activated `ssh.service` keeps working with the rebuilt binaries.
- Test in a VM/container before pointing production hosts at the repo.

## How it works

`.github/workflows/build-openssh.yml` runs in an `ubuntu:26.04` container and:

1. downloads Debian's **signed** `openssh_10.6p2-1~bpo13+1.dsc` from `deb.debian.org` and verifies
   it with `debian-archive-keyring` (`dget` + `gpgv`),
2. `apt-get build-dep` + `dpkg-buildpackage -us -uc -b` to produce `.deb`s against resolute libraries,
3. assembles `pool/` + `dists/stable/` with `dpkg-scanpackages` and `apt-ftparchive`,
4. signs `Release` into `InRelease` and `Release.gpg` with the repo key held in the Actions secrets
   `GPG_PRIVATE_KEY` / `GPG_PASSPHRASE`,
5. publishes the repo to GitHub Pages (`https://kappa8219.github.io/openssh-apt/`).

The `.deb`s are also kept as a workflow artifact (`openssh-10.6-debs`) for 30 days.

### Shipping a new OpenSSH release

Update `OPENSSH_DSC` (and `OPENSSH_SRC_DIR` if the upstream version changes) at the top of
`.github/workflows/build-openssh.yml`, picking the `.dsc` from
<https://deb.debian.org/debian/pool/main/o/openssh/>, then push to `main` or run the workflow
manually (*Actions → Build OpenSSH APT repo → Run workflow*).

## Security model

- The private key exists **only** as the `GPG_PRIVATE_KEY` repo secret; the public key is
  `keyring.asc` in this repo and served at `/keyring.asc`.
- Anyone with write access to this repo (or who can steal the secrets) can sign packages that
  subscribed hosts will trust. Keep the repo protected, enable 2FA, and audit Actions runs.
- Clients verify signatures via `Signed-By`, so a compromised Pages deploy alone cannot push
  unsigned metadata.
