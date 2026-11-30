# VM host

**Role:** always-on Mac Pro running UTM VMs. It runs no containers itself. Specifics are in `private/hosts/`.

| | |
|---|---|
| Model | Mac Pro, late 2013 (`MacPro6,1`), x86_64 |
| macOS | 15.7 |
| Container runtime | none on the host |
| Remote Login (SSH) | **on**: port 22 answers on both LAN addresses (OpenSSH 9.9, ed25519/ECDSA/RSA host keys), checked from the admin laptop 2026-11-29. This page said "off" from the 2026-10-26 inventory |
| Screen Sharing / ARD | on, `*:3283` |
| VMs | app VM (Ubuntu, containers), home-automation OS VM |
| Network | two wired NICs on the main LAN; one carries a macOS VLAN interface for the container VLAN |

Current Docker Desktop doesn't support this model, and since the containers already run in a Linux VM, no host runtime (Colima etc.) is needed.

## Couldn't verify

- When Remote Login was turned on and by whom. The 2026-10-26 inventory found port 22 closed; nothing in `docs/changes.md` records the change. The admin laptop's `known_hosts` already holds this host's ed25519 key, so it has been used
- Whether it should stay on. That is the owner's call (tier 3: authentication)

- Root and system listeners (`lsof` ran without sudo)
- UTM network mode for each VM
