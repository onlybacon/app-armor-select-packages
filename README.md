# AppArmor for select programs only (apparmor-only-mine)

Use **AppArmor** to confine just the few programs you choose, typically the ones that talk to strangers on the internet, like torrent and peer-to-peer clients, **without** turning on the hundreds of profiles your distribution ships.

This repo has:

- **`apparmor-only-mine`**: a script, plus a pacman hook, that keeps every packaged AppArmor profile switched off and only your own profiles active, even after package updates.
- **Example profiles** for **qBittorrent** and **Nicotine+** (Soulseek) that limit them to their own settings and your download folders.

## Why this exists

A torrent or Soulseek client spends all day exchanging data with unknown peers. If one were ever exploited through a malicious peer or file, the attacker would get everything your user account can reach: passwords, SSH keys, browser data, email, startup files.

AppArmor can fence a program into a short list of folders, but turning it on the usual way also activates every profile that comes with your packages. On my Arch install that meant 148 profiles, including ones for Xorg, the lock screen's password checker and the NVIDIA driver helper. Any of those could break something in a confusing way. I only wanted the two risky programs confined, so:

- every packaged profile is disabled with a link in `/etc/apparmor.d/disable/`
- your own profiles are named with a prefix (`mine.` by default) and always stay active
- a pacman hook re-runs the script whenever an update adds or changes profiles

## What the example profiles allow

| | qBittorrent (`mine.qbittorrent`) | Nicotine+ (`mine.nicotine`) |
| --- | --- | --- |
| Read + write | Its settings, data and cache; your torrent folders (`@{TORRENT_DIRS}`) | Its settings, data and cache; your download, incomplete and shared folders (`@{SOULSEEK_DIRS}`) |
| Read only | `.torrent` files in `~/Downloads`; system libraries, fonts, themes | System libraries, Python, fonts, themes |
| Network | Allowed (including the interface details needed to bind it to a VPN interface) | Same |
| Always denied | `~/.ssh`, `~/.gnupg`; writing to `~/.local/bin`, autostart, `~/.config/systemd`, `.bashrc`, `.profile` | Same |
| Everything else in your home | Not allowed | Not allowed |

AppArmor controls **files**, not which network interface is used. If you bind a client to a VPN interface in its settings, keep doing that.

## Requirements

- **Arch Linux** (or Arch-based) for the pacman hook. The script itself works on any distribution; elsewhere, run it after updates yourself.
- **apparmor**: `sudo pacman -S apparmor`
- AppArmor turned on at boot (step 1 below)
- The profiles use AppArmor 4 syntax (`abi <abi/4.0>`)

## Setup

**1. Turn on AppArmor at boot.** Add this to your kernel command line:

```
lsm=landlock,lockdown,yama,integrity,apparmor,bpf
```

- **systemd-boot with unified kernel images:** append it to the line in `/etc/kernel/cmdline`, then `sudo mkinitcpio -P`
- **systemd-boot with entries:** append it to the `options` line in `/boot/loader/entries/*.conf`
- **GRUB:** add it to `GRUB_CMDLINE_LINUX_DEFAULT` in `/etc/default/grub`, then `sudo grub-mkconfig -o /boot/grub/grub.cfg`

Keep a backup of the file you edit, so you can undo it.

**2. Install the script and hook, and disable the packaged profiles**

```bash
sudo install -Dm 755 apparmor-only-mine /usr/local/sbin/apparmor-only-mine
sudo install -Dm 644 apparmor-only-mine.hook /etc/pacman.d/hooks/apparmor-only-mine.hook
sudo apparmor-only-mine
```

To use a different prefix for your profiles, create `/etc/apparmor-only-mine.conf` with `PREFIX="yourprefix."` first.

**3. Add your profiles.** Copy the examples you need and **edit the folder setting at the top** of each (`@{TORRENT_DIRS}` or `@{SOULSEEK_DIRS}`):

```bash
sudo install -Dm 644 profiles/mine.qbittorrent /etc/apparmor.d/mine.qbittorrent
sudo install -Dm 644 profiles/mine.nicotine    /etc/apparmor.d/mine.nicotine
sudo nano /etc/apparmor.d/mine.qbittorrent
sudo apparmor_parser -QT /etc/apparmor.d/mine.qbittorrent    # syntax check, loads nothing
```

**4. Enable and reboot**

```bash
sudo systemctl enable apparmor
sudo reboot
```

**5. Check it after the reboot**

```bash
aa-enabled                                   # Yes
sudo aa-status | head -8                     # only your mine.* profiles loaded
ps -eo label,comm | grep -iE 'qbittorrent|nicotine'   # mine.qbittorrent (complain) …
```

## Usage: from complain mode to enforce mode

The example profiles start in **complain mode**: nothing is blocked; anything outside the rules is only logged. Use the program normally for a week, then see what it would have been blocked from doing:

```bash
sudo grep 'profile="mine.qbittorrent"' /var/log/audit/audit.log \
  | grep -oE 'operation="[^"]+"|name="[^"]+"|requested_mask="[^"]+"' \
  | paste - - - | sort | uniq -c | sort -rn | head -30
```

(Without auditd running, the same messages are in `journalctl -k | grep apparmor`.)

- Legitimate needs (a folder you forgot, a theme file): add a rule to `/etc/apparmor.d/local/mine.qbittorrent`, then reload with `sudo apparmor_parser -r /etc/apparmor.d/mine.qbittorrent`.
- When the log is quiet: `sudo aa-enforce mine.qbittorrent`. Back to log-only: `sudo aa-complain mine.qbittorrent`.

## Maintenance

- **New download or shared folder?** Add it to the `@{…}` line at the top of the profile (or a rule in `local/`), reload the profile, or the program will be blocked from it in enforce mode.
- **Package updates** that add profiles are handled by the pacman hook automatically. Run `sudo apparmor-only-mine` by hand on other distributions.
- **Writing a profile for another program:** start from one of the examples, name the file `mine.<program>`, set the program path after `profile mine.<program>`, start in complain mode, and follow the steps above.
- **Turning AppArmor off completely:** remove the `lsm=` addition from your kernel command line (rebuild images or GRUB config as in step 1), and reboot.

## Troubleshooting

- **`aa-enabled` says No:** the kernel command line change didn't take effect. Check with `cat /proc/cmdline`.
- **The program won't start or can't save files** in enforce mode: switch back to complain mode (`sudo aa-complain mine.<program>`), check the log as above, add what's missing.
- **A packaged profile is active anyway:** run `sudo apparmor-only-mine` and `sudo systemctl reload apparmor`.
- **Syntax errors after editing:** `sudo apparmor_parser -QT /etc/apparmor.d/mine.<program>` shows the line.

## Files

| Path | Contents |
| --- | --- |
| `/usr/local/sbin/apparmor-only-mine` | The script |
| `/etc/pacman.d/hooks/apparmor-only-mine.hook` | Re-runs it after package updates |
| `/etc/apparmor-only-mine.conf` | Optional: `PREFIX` for your profiles |
| `/etc/apparmor.d/mine.*` | Your profiles |
| `/etc/apparmor.d/local/mine.*` | Your additions to them |
| `/etc/apparmor.d/disable/` | Links that switch packaged profiles off |

## About this code

- **Written with Claude**, Anthropic's AI assistant, for my own Arch Linux machine, then tested and used there before being shared.
- **Personal details have been removed:** my usernames, email addresses, passwords and API keys are not in these files. Anything that needs your own details (email address, user name, folders, keys) is a setting you fill in yourself.
- Read the script before running it, as you should with any script from the internet, especially one that runs as root.

## License

GPL-3.0-or-later. See `LICENSE`.
