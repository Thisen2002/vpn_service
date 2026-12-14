# VPS Setup Log

A running record of setting up my VPS for secure remote access to my Raspberry Pi.

## 2026-12-14

### Bought the VPS
- Provider: InterServer
- Default login: root account with a password

### Decision: security first, then access
- The VPS is on the public internet from the moment it boots, and bots start scanning it right away.
- So the server gets locked down before any services are made reachable.

### SSH login: key + password (both required)
- Only my laptop is set up for now. The Pi will be added later.

Steps:
1. Generate a key on the laptop:
   ```bash
   ssh-keygen -t ed25519
   ```
   (No passphrase on the key for now. It can be added later with `ssh-keygen -p -f ~/.ssh/id_ed25519`.)
2. Copy the public key to the VPS:
   ```bash
   ssh-copy-id root@VPS_IP
   ```
3. Edit `/etc/ssh/sshd_config` on the VPS (`nano /etc/ssh/sshd_config`):
   ```
   PubkeyAuthentication yes
   PasswordAuthentication yes
   AuthenticationMethods publickey,password
   ```
   `AuthenticationMethods` is not in the file by default; it was added at the bottom.
4. Checked `/etc/ssh/sshd_config.d/` for overrides. It contains `50-cloud-init.conf` (created by cloud-init on first boot) with `PasswordAuthentication yes`, which matches, so no change was needed.
5. Validate the config and restart SSH:
   ```bash
   sshd -t
   systemctl restart ssh
   ```
6. Tested the login from a new terminal while keeping the current session open.

Result:
- Laptop: connects (key + password).
- Tablet (no key): refused. Works as intended.

Notes:
- Back up `~/.ssh/id_ed25519`. If it's lost, SSH access is lost, and the only way back in is InterServer's web console.
- To add the Pi later, generate a key on it and append its public key to `~/.ssh/authorized_keys` on the VPS.
- Still to do: change the default root password with `passwd`.

### Optional: swap
- Swap (part of the SSD used as overflow memory) can be added with a swap file. It prevents out-of-memory crashes but is much slower than real RAM.

### Reaching the laptop through the VPS (reverse SSH tunnel)
Idea: the VPS is the "door". The laptop (Ubuntu) connects out to the VPS and keeps a tunnel open; from the VPS, port 2222 leads back to the laptop's SSH.

1. Laptop SSH server: `openssh-server` was already installed. On newer Ubuntu, `ssh.socket` listens on port 22 and starts the service on demand, so `ssh.service` showing "inactive" is normal. Checked with `ssh localhost`.
2. Problem: the VPS requires key + password, but a tunnel that starts on its own can't type a password.
   Fix: a separate, locked-down `tunnel` user on the VPS that logs in with a key only and can do nothing but hold the tunnel.
3. Dedicated tunnel key on the laptop (no passphrase, so it can start unattended):
   ```bash
   ssh-keygen -t ed25519 -f ~/.ssh/vps_tunnel -N ""
   ```
4. On the VPS, create the user:
   ```bash
   adduser --disabled-password --gecos "" tunnel
   usermod -s /usr/sbin/nologin tunnel
   mkdir -p /home/tunnel/.ssh
   nano /home/tunnel/.ssh/authorized_keys
   chown -R tunnel:tunnel /home/tunnel/.ssh
   chmod 700 /home/tunnel/.ssh
   chmod 600 /home/tunnel/.ssh/authorized_keys
   ```
   The key line in `authorized_keys` is restricted to only opening port 2222:
   ```
   restrict,port-forwarding,permitlisten="localhost:2222" ssh-ed25519 AAAA...
   ```
5. At the bottom of `/etc/ssh/sshd_config` on the VPS:
   ```
   Match User tunnel
       AuthenticationMethods publickey
       PasswordAuthentication no
       AllowTcpForwarding remote
       PermitTTY no
       X11Forwarding no
   ```
   Then `sshd -t` and `systemctl restart ssh`.
6. Start the tunnel from the laptop (it shows nothing and keeps running; that's expected because of `-N`):
   ```bash
   ssh -i ~/.ssh/vps_tunnel -N -R 2222:localhost:22 tunnel@VPS_IP
   ```
7. Test from the VPS:
   ```bash
   ssh -p 2222 LAPTOP_USER@localhost
   ```
   The first try gave "Connection refused" because the tunnel wasn't running at that moment. With the tunnel command kept running, it worked.

Result: the laptop is reachable through the VPS.

Security notes:
- Port 2222 is only open inside the VPS (localhost), not to the internet.
- Traffic between the devices and the VPS is encrypted by SSH.
- Weak spot: the laptop's SSH still accepts passwords (from the VPS side and from the local Wi-Fi). Planned fix: key-only login on the laptop (`PasswordAuthentication no`).

Decision: no auto-start on boot for now. The tunnel is started by hand (step 6) only when needed, and closed with Ctrl+C.

## Next
- (to be added)
