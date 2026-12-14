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

## Next
- (to be added)
