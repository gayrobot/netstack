# Change log

Log every proposed change here, whether it's approved or not. Newest entries go at the top. Entries use role names; exact object names and IDs are in `private/changes.md` under the same date and title.

Template:

```
## YYYY-MM-DD: <short title>
- Status: proposed | approved | applied | rejected
- Target: <device / object>
- Why:
- Diff:
- Rollback:
- Approved by / when:
```

## 2026-12-13: Claude API callers, their credentials, and where each should move
- Status: **proposed**. Tier 3 (authentication), so the owner makes every change; the agent only proposes. No key has been changed or removed
- Target: every process in the house that calls the Claude API, and the credential each one uses
- Why: the owner asked for an inventory of Claude API callers and a plan to move them off long-lived keys. Workloads on Kubernetes or SPIFFE should move to Workload Identity Federation; everything else should move to a service-account key with an expiration. It also feeds the identity inventory (spec O7)
- Inventory (read-only, 2026-12-12):

  | Caller | Runtime | Credential today | Verified |
  |---|---|---|---|
  | Claude Code in the desktop app on the admin laptop | plain process (macOS) | the app's claude.ai sign-in; requests go to the first-party API host, no proxy. No `ANTHROPIC_API_KEY` in the environment, none set in shell profiles or Claude settings, no `apiKeyHelper`; the standalone CLI is signed out | yes |
  | Daily scope check (scheduled task in the desktop app, 04:08 daily) | plain process (admin laptop) | same sign-in as above. The other scheduled tasks were one-time and are disabled | yes |
  | Claude Code on the VM host | plain process (macOS) | **unknown**: SSH from the admin laptop failed (host key mismatch on one address, login refused on the other) | no |
  | Observer interpreter (spec O8) | planned container on the app VM (Docker Compose, so a plain process here) | none yet: not built | planned |

  - Nothing in the house runs on Kubernetes or SPIFFE, so no caller is on the Workload Identity Federation track today
  - Not callers: the app VM's containers (none of them is an AI service, per the 2026-10-26 inventory in `docs/hosts/app-vm.md`), the NAS (its container API doesn't exist), this repo (no Anthropic code; the only Actions secret is the denylist), the admin laptop's other launch agents
- Diff (proposed, each one a separate owner decision):
  1. **Admin laptop app and the daily scope check:** no change. They hold no API key, only a subscription sign-in. Moving them to a service-account key would mean moving from the subscription to API billing; that is the owner's call and isn't proposed here
  2. **VM host install:** owner runs `claude auth status` on the VM host (prints the auth method, no secret). If it's a sign-in, treat it like item 1. If it's an API key, replace it with a service-account key with an expiration, kept in 1Password and read at launch, then delete the old key in the Console once the new one works
  3. **Observer interpreter:** when O8 is built, give it its own service-account key with an expiration, in 1Password, listed in the identity inventory with a rotation age. If the observer ever runs where a workload identity token exists (Kubernetes or SPIFFE), use Workload Identity Federation instead
- Rollback: item 1 changes nothing. Item 2 keeps the old key until the new one is confirmed working, so rollback means putting the old key back in the launcher. Item 3 has nothing to roll back
- Couldn't verify:
  - What the VM host's Claude Code install holds, and whether anything on the VM host calls Claude on a schedule
  - The app VM's current containers and compose file (SSH login refused; the list above is from the 2026-10-26 inventory)
  - Whether the home-automation OS has an Anthropic integration: its assistant interface shows no conversation agents, but that only covers what's exposed to the assistant
  - Whether Claude service-account keys can be given an expiration, and how. Check this in the Claude Console before relying on items 2 and 3
- Approved by / when: not yet

## 2026-11-05, refreshed 2026-12-03: Backlog B2, segmentation step 1 (create the IoT networks, zone and policies; no clients moved)
- Status: **proposed**, waiting for chat approval. Tier 2. First proposed 2026-11-05 against Network 10.6; refreshed 2026-12-03 because the gateway has auto-updated twice since (now 11.1.61) and the tools changed
- Target: the gateway. Two new networks, one new zone, user-defined zone policies, the site mDNS proxy, the IPS network list. No client changes
- Why: step 1 of [segmentation.md](segmentation.md). Every later move is a tier-1 single-client move into these networks, so they have to exist and be verified empty first. The owner's test for the whole of B2 and B8 (2026-12-03): everything in home automation and HomeKit stays reachable when the device has no internet
- Current state (read connection, 2026-12-03):
  - Controller 11.1.61
  - Networks: the main LAN (untagged, a /23), the container VLAN (2), the server VLAN (3), two WANs. VLAN IDs 4 and 5 and subnets 10.0.4.0/24 and 10.0.5.0/24 unused
  - Zones: the six built-in ones plus Containers. Seven user-defined policies, none touching an IoT zone (unchanged since 2026-11-05)
  - mDNS proxy: mode `all`, enabled for all networks, no custom services. So today it reflects every service between the main LAN, the container VLAN and the server VLAN
  - IPS: on, mode IPS, manual categories, protecting the three internal networks (A3)
  - Gateway memory: not returned by the system read
- Who applies what (tools as of 2026-12-03):
  - **Agent, write connection (one approved call each):** the two networks, then the policies. The policy tool takes a schedule, so rule 5's window can be set in the call
  - **Owner, in the UI:** create the IoT zone and set policy order (both need the API key, which the write connection doesn't have); the mDNS proxy (the tool can now set mode and services, but its network scope is read-only, so the owner sets all of it in one place); add the two networks to IPS (network scope read-only in the tool, as in A3)
- Checks first (each one blocks the write):
  1. `scripts/change-window.sh open "B2 step 1: IoT networks"` passes, so there's an off-box restore point younger than 3 days. Run it from the main checkout: a worktree has no `private/` and the script falls back to defaults
  2. **Owner** downloads a plain (not CMS-encrypted) backup from the UniFi UI to the admin laptop, as a second restore point (owner, 2026-12-03). Kept outside the repo and any synced folder, since it holds the Wi-Fi passphrases and VPN keys in the clear; deleted once step 1 has settled. Time recorded here
  3. **Owner** confirms Virtual Network Override is still offered on 11.1 (a client's settings). B8 depends on it and there is still no tool for it, so without it there is no reason to create these networks
  4. Read connection, just before: mDNS still mode `all` on all networks (the rollback target); VLAN 4 and 5 and both subnets still unused; controller still 11.1.61 (if not, re-read the tool previews before each call)
  5. Gateway memory under 80% just before IPS gains two networks (read connection if a device read shows it, otherwise the owner from the UI; it was 74.6% before A3)
  6. Baseline of what's reachable, just before: every HomeKit accessory's reachable state (home-automation plugin, read only) and every home-automation entity's state (read only). Verify 6 compares against it
- Diff, in order:
  1. **Owner:** create zone **IoT** (Settings, Security, zones), no networks
  2. **Agent:** create network **IoT-Cloud**: VLAN 4, 10.0.4.1/24, DHCP .100–.254, DNS from the gateway, IPv6 none, UPnP off, isolation off, zone IoT
  3. **Agent:** create network **IoT-Local**: VLAN 5, 10.0.5.1/24, same settings, zone IoT
  4. **Agent:** policy "IoT: Internal to IoT", ALLOW, Internal any → IoT any, all protocols (segmentation.md rule 1; narrowed in step 5)
  5. **Agent:** policy "IoT: gateway services", ALLOW, IoT any → Gateway, UDP 53, 67, 123, 5353 and TCP 53 (rule 3)
  6. **Agent:** policy "IoT: block gateway", BLOCK, IoT any → Gateway any (rule 3). Must sit **below** policy 5; the agent reads the order back and the owner fixes it in the UI if needed
  7. **Agent:** policy "IoT-Local: no internet", BLOCK, IoT-Local network → External any, IPv4 and IPv6, scheduled to be active every day except 03:00–04:00 (rule 5, decision 1). The tool's preview shows whether one schedule can wrap midnight; if not, it is two policies, 00:00–03:00 and 04:00–24:00. The window is for firmware updates only; reachability doesn't depend on it. It's reviewed after 60 days (segmentation.md, decision 1)
  8. **Owner:** mDNS proxy to Custom; networks main LAN, IoT-Cloud, IoT-Local; service HomeKit only. This is the one part of step 1 that touches existing devices: it ends reflection between the main LAN and the container and server VLANs
  9. **Owner:** IPS protected networks add IoT-Cloud and IoT-Local; nothing else changes
  - Not created, because the zone defaults should already do it: IoT → Internal block, IoT → External allow (IoT-Cloud), IoT → Containers block, IoT-Cloud ↔ IoT-Local block (rules 2, 4, 6, 7). Verify 3 confirms each one in the predefined policies; any that isn't already true becomes its own block policy before the window closes
- Verify (read connection):
  1. Both networks exist with the settings above and the IoT zone holds exactly those two
  2. The four or five new policies exist, enabled, with "IoT: gateway services" ordered above "IoT: block gateway"
  3. The predefined policies for the IoT zone show IoT → Internal, IoT → Containers and intra-zone as block, IoT → External as allow
  4. mDNS reads back as Custom, HomeKit only, on the three networks
  5. IPS lists five networks; mode and categories unchanged; memory read after 1 hour and 24 hours, rolling back the IPS change if it stays above 90% (as A3)
  6. No client changed network, and everything reachable at check 6 is still reachable in HomeKit and home automation. If something isn't, mDNS goes back to `all` on its own first, since it's the only part that touches existing devices
- Rollback: delete the policies, then the two networks (both empty), then the zone; mDNS back to mode `all` on all networks (check 4); IPS back to three networks. The policies and networks are deletable from the UI if the write account's delete is off. Beyond that, the UniFi backup (check 1) or the local copy (check 2)
- Exact payloads and object IDs: `private/changes.md`, same date and title. They need the same refresh against today's reads before the window opens
- Approved by / when: not yet

## 2026-11-29: Retire the RSA backup cert and key
- Status: **key deleted 2026-11-29 (owner); cert removal proposed.** Tier 3 (backups): the owner does each step; the agent checks through the read connections
- Target: the old RSA-4096 backup key in the password manager, its cert on the NAS and the laptop, and the files encrypted to it
- Why: follow-up to the EC re-key below. The job no longer uses the RSA cert, and the owner judged the RSA-encrypted backups no longer worth keeping
- Found (read connection, 2026-11-29): the backup share holds 16 RSA-encrypted files (2026-10-25 to 2026-11-11, Network 10.6) and 1 EC file. The job keeps the 30 newest files; snapshots keep 30 days (14 immutable)
- Diff:
  1. **Done 2026-11-29 (owner):** deleted the RSA private key from the password manager. The 16 RSA files can no longer be decrypted by us; the only good restore point is now the EC backup from 2026-11-30 and those after it
  2. **Proposed, now:** delete the RSA cert from the NAS job folder and the laptop's private copy. Nothing can use it any more
  3. **Optional, owner's call:** delete the 16 RSA files from the share now rather than waiting for retention to push them out (about 2026-12-29). Snapshots still hold them until they expire (about 30 days later); immutable ones can't be deleted before then
- What this does and doesn't do: deleting the key doesn't protect the RSA files if RSA really is broken; anyone holding a copy could decrypt them without our key. What protects them is ageing out of the share and snapshots, plus rotating the secrets inside them (a separate open item)
- Verify: step 2, the job folder lists only the EC cert and the next nightly run succeeds. When retention or step 3 has cleared the share, every file in it is EC-encrypted
- Rollback: none. The key is gone, so the re-key entry's rollback below no longer applies; going back to RSA would mean a new key
- Approved by / when: step 1, done by the owner, reported in chat 2026-11-29. Steps 2 and 3: not yet

## 2026-11-29: Gateway backups re-keyed from RSA to EC; job fixed for Network 11
- Status: **applied 2026-11-29.** Tier 3 (backups): the owner made every change on the NAS; the agent edited the job script on the laptop and verified through the read connections
- Target: the NAS backup job (encryption cert, job config, job script)
- Why: a rumour that RSA is broken, treated as true for planning. The backup files are encrypted only to an RSA-4096 cert, and they hold the gateway's Wi-Fi passphrases, VPN keys and admin hashes. Investigating the first run after the re-key showed the job had failed every night since 2026-11-12
- Found:
  - Key inventory from the admin laptop: its SSH keys are ed25519; no GPG or git signing keys. The backup cert was RSA-4096. The gateway and NAS web certs are self-signed RSA-2048 (the gateway already negotiates a post-quantum hybrid key exchange, so recorded traffic is safe; the certs can be impersonated). The gateway, VM host and app VM all offer an RSA SSH host key; the laptop has the app VM's RSA host key in `known_hosts`
  - The job exited 1 every night from 2026-11-12: the Network app auto-updated from 10.6 to 11.0, and Network 11 backups have no `db.gz` (the config is now `db-config.jsonl.gz` beside SQL schema files). No one was alerted: the task emails on failure, but the NAS has no email sender
- Diff:
  1. New EC P-384 key and self-signed cert on the laptop; key and passphrase saved in the password manager, the saved copy tested, local copies deleted
  2. New cert uploaded next to the old one; the job config's `CERT=` points to it
  3. Job script's archive check: parse the zip properly; accept Network 10 (`db.gz`) or Network 11 (`backup.json` + `db-config.jsonl.gz`, fully decompressed, first record parsed, minimum size); print the archive's file list on failure. Tested on the laptop against good, truncated, near-empty and unknown archives
  4. Task Scheduler now saves task output, so View Result shows the error
- Verified: a manual run exited 0 and stored a backup (controller 11.0.104); its hash matches the manifest; its CMS recipient is the EC cert (ECDH, AES-256); the password manager's copy of the key decrypts it to the manifest's `plain_sha256`
- Rollback: ~~point `CERT=` back to the RSA cert~~ no longer possible; the owner deleted the RSA key on 2026-11-29 (entry above). The old script is in the job share's snapshots
- Left open: the NAS email sender (backlog D5, deferred by the owner); retire the RSA key (done, entry above); whether to rotate the secrets inside the RSA-encrypted backups; the gateway, NAS and app VM RSA certs and host keys; a Network 11 test restore (D2)
- Approved by / when: owner, in chat, 2026-11-29 (did each NAS step)

## 2026-11-05: Backlog B2 and B8 (smart devices to IoT VLANs by MAC; mDNS for HomeKit)
- Status: **proposed** (design only; nothing written). Tier 2
- Target: the gateway: two new networks (IoT-Cloud, IoT-Local) in a new IoT zone, seven zone policies, the site's mDNS proxy (Custom), IPS on both networks; then a per-client Virtual Network Override for each smart device
- Why: T1 (backlog Phase B). The owner wants devices moved by MAC on the existing Wi-Fi (no SSID change), cloud-dependent devices kept online, HomeKit devices kept working across VLANs, and the cameras left as they are
- Diff: see [segmentation.md](segmentation.md) (networks, policies 1–7, mDNS scope, rollout steps 1–5). Per-device classes in `private/segmentation-devices.md`
- Check first (each blocks the step that needs it):
  1. **Owner** answers the four decisions in segmentation.md. Answered in chat 2026-11-05: the daily 03:00–04:00 update window for IoT-Local; the thermostats and the lighting bridge to IoT-Local; single-client moves are tier 1. the unidentified clients: two named by the owner, the other two to IoT-Cloud as containment. All four decisions are answered
  2. **Owner** reads the site's current mDNS mode (the read connection can't), so step 1's rollback restores it exactly
  3. **Owner** checks, per HomeKit Wi-Fi device to be moved, that it isn't a Matter accessory
  4. Fresh restore point (`change-window.sh open`) before step 1 and before each batch of moves
- Rollback: per device, clear the override and reconnect; for step 1, disable the two networks (empty) and set mDNS back to the recorded mode
- Verify: per move, the client's network in UniFi, the accessory's `reachable` in HomeKit, and the gateway's blocked flows for that client, all through the read connections
- Approved by / when: not yet

## 2026-11-05: Backlog A12 (HomeClaw vetting; accessory allowlist)
- Status: **not applied; risk accepted by the owner 2026-11-05** (strategy.md R2). The app's settings screen is buggy and doesn't let the owner change the filter, so the allowlist can't be set. Tier 3 (agent access controls) stays the owner's. The vetting is written
- Target: the HomeClaw app's accessory filter (Settings, Devices) on the host that runs it
- Why: the vetting ([homeclaw.md](vetting/homeclaw.md)) found the filter doesn't narrow what the agent can see. One approved prompt can act on any accessory. The plugin has no gate of its own
- Diff: filter mode `all` to `allowlist`, leaving out the security-sensitive accessories. The webhook stays off. The exact list goes in `private/`
- Rollback: set the filter back to `all`
- Verify: the agent reads `homekit_config` and `homekit_accessories` list through the plugin and confirms none of the excluded accessories appears
- Approved by / when: not applied. Owner accepted the risk in chat, 2026-11-05 (R2, review by 2027-01-29)

## 2026-11-05: Backlog A11 (NAS share clean-up)
- Status: **closed 2026-11-05, done by the owner in DSM** (no agent write, no change window). Outcome: the one empty share was deleted by the owner and the agent's read connection confirmed it gone (13 shares remain); the audit's permissions finding wasn't reproduced; no stale NFS rule remains; DSM offers no uninstall for the three unused packages (button greyed out or missing, no error), so they stay. Earlier drafts below are kept as the record
- Target: the NAS's shared folders, its NFS rules and its installed packages
- Why: T2 and T4 in `strategy.md`. The 2026-10-21 audit found a share-permissions item, some empty shares, a stale NFS rule and unused packages. The audit's specifics aren't in the repo, so this entry starts by re-reading them
- Read so far (2026-11-05, read connection): 15 shared folders listed, each with a path, a writable flag and times. Share permissions, NFS rules and the package list all return **code 105 (no permission)**, because the read account isn't an admin. The agent can't see which share the permissions finding refers to, which are empty or which rule is stale
- Owner's answers and agent reads (chat, 2026-11-05):
  - **Share permissions (owner's screenshots).** No broad (everyone, guest or users-group) entry on what was shown, so the audit's finding isn't a share permission on those folders. The gateway-backup folders are deliberately restricted from the write account
  - **Possible filesystem-mode item (agent read):** a home folder's mode looked broad. That is a filesystem mode, not a share entry. Unconfirmed; the audit's text isn't in the repo
  - **Empty shares (agent read):** two shares list no files. A third empty one is gone: the owner deleted it on 2026-11-05 (the owner's own action, outside this entry; it was not read before it was deleted)
  - **NFS:** only the share the app VM mounts has a rule: the app VM, read/write, root mapped to guest. That's in use, so it stays. No stale rule is left to remove (C4 narrows this one later)
  - **Packages the owner doesn't use:** DSM Agent, SAN Manager, Synology AI Console. The read account can't list iSCSI LUNs or targets (code 105), so the owner confirms SAN Manager has none before it's removed
- Checks still open (each blocks the step that depends on it):
  1. **Owner:** `ls -ld` or File Station properties on the read account's home folder, to confirm mode 777, and whether anything needs it
  2. **Owner:** SAN Manager shows no LUNs or targets
  3. **Owner decides** whether the per-folder entry for the owner's account is dropped (it is only redundant if that account is in `administrators`; the read account can't show membership). The two agent accounts' entries are a different question: see "Not through this change" below
  4. **Restore point:** `change-window.sh open` checks for a fresh one. Nothing here deletes data
- Diff (draft, filled in after the checks):
  - Permissions finding: **no change needed** (owner's screenshot, 2026-11-05). No broad entry exists; the access list is as intended and the odd mode is a display artifact. Not reproduced on any share or home folder, so closed as not found. Left for tier 3: narrow the write account's access
  - Empty shares: one of the two is the DSM user-home share, which isn't in the Shared Folder list and can't be removed; drop it from the change. Remove the other one only after the owner says nothing mounts it (the app VM mounts only the share with the NFS rule; SMB clients are unknown)
  - Unused packages: the owner tried to uninstall DSM Agent, SAN Manager and Synology AI Console on 2026-11-05 and DSM refused (reason not yet recorded). Open: the exact message. Until then these stay
  - Stale NFS rule: none left; dropped from this change
- Not through this change (tier 3, the agent's own access): narrowing the write account's Read & Write from every folder to the ones a change needs, and the agent accounts' per-folder entries generally. Proposed for the owner to do in DSM
- Noticed, not part of A11: Python2 is end-of-life and Node.js v18 is past support; both read as unused. The owner decides. QuickConnect is installed; A10 turned it off, not removed
- Rollback: restore the folder mode; recreate a removed share from the values recorded in `private/changes.md`; reinstall a package from Package Center
- Verify: the agent re-reads the share list; the app VM's `/data` mount is still mounted and writable; the gateway-backup job's next run succeeds
- Approved by / when: pending. Needs chat approval of the final diff before `change-window.sh open`

## 2026-11-02: Backlog A8, A9, A10 (VPN peers, gateway admins, NAS accounts)
- Status: **applied 2026-11-02** by the owner (tier 3: accounts and authentication are never changed through the agent. The agent read what it could and wrote the checklist; the owner checked and changed things in the UIs and answered in chat)
- Target: the gateway's remote-user VPN and its peers; the gateway console's admin accounts and the owner's cloud account; the NAS's local accounts, 2FA and QuickConnect
- Why: T6 in `strategy.md`. None of these has been reviewed since the 2026-10-21 audit. O7 (identity inventory) takes over the ongoing review once these are done by hand
- Read (2026-11-02, read connections):
  - Gateway VPN: `unifi_list_vpn_servers` and `unifi_list_vpn_clients` both return **0**, and `unifi_list_networks` shows no VPN network. But `network.md` lists a WireGuard remote-user VPN (Vpn zone). Either it was removed, or the View Only account can't see it. Can't tell which from here. Checklist A8
  - Gateway management: `unifi_idp_enabled: true` (UniFi Identity is on; its one-click VPN is a second remote-access path besides WireGuard), `wifiman_enabled: true`, no SSH password set, debug tools off. The Network API has no tool that lists console admins. Checklist A9
  - NAS: `synology_list_users` and `synology_services` both return **code 105 (no permission)**. The NAS read account isn't an admin, so it can't see accounts, 2FA or QuickConnect. Checklist A10
- Owner checklist (answer each line in chat; change what's marked):
  - **A8, VPN peers.** Network app → **Settings → VPN → VPN Server**.
    1. Is there a WireGuard (or other) VPN server? If not, `network.md` needs a correction and A8 is done
    2. If there is: list its peers (names only). Each should be one device you recognize and still use. **Delete** any you don't recognize or no longer use
    3. Should the VPN stay on at all? If nobody connects from outside, turning the server off closes the WireGuard port on the WAN
    4. **Settings → VPN → Teleport** (and UniFi Identity, if you use it): who has access? Remove anyone unexpected
  - **A9, gateway admins.** UniFi OS console → **Admins & Users**.
    1. List the admins and their roles. Expect: you (Super Admin, cloud account), the agent's read account (View Only), the agent's write account. Remove or demote anything else
    2. Any local-only admin with a password login? If not used, remove it
    3. **account.ui.com → Security**: is MFA on for your cloud account? What method (an authenticator app or passkey is better than email or SMS)? Turn it on if it's off
  - **A10, NAS accounts.** DSM → **Control Panel → User & Group**.
    1. Is the built-in `admin` account **disabled**? Is `guest` **disabled**? Disable whichever isn't
    2. List the other accounts (names only) and which are in the `administrators` group. Expect your own account plus the agent's accounts (read, write, extras). Remove or disable anything else
    3. **Control Panel → Security → Account → 2-Factor Authentication**, and **Personal → Security** on your own account: is 2FA on for your admin account? Turn it on if not. Optional: enforce it for the administrators group (check the agent's admin accounts first; they would need an exemption or they stop working)
    4. **Control Panel → External Access → QuickConnect**: is it on? Do you use it to reach the NAS from outside? If not, **turn it off**
- Owner's answers (chat, 2026-11-02):
  - A8.1: one VPN server, **Teleport** (UniFi's invite-based remote-access VPN), subnet 192.168.2.0/24, up. No other server type. The WireGuard server on 192.168.3.0/24 that `network.md` listed is gone; `network.md` corrected. The read account can't see Teleport, which is why the API showed no servers
  - A8.3: Teleport stays on. It's used on the owner's phone, laptop and tablet
  - A9.1 (screenshot): six console users. The owner (Owner, cloud account); a second person (Viewer, cloud account, all three apps); the agent's read account (Viewer, all three apps); the agent's write account (Site Admin, Network only); the gateway-backup account (Custom, Network only); the home-automation integration (Custom, all three apps). Names in `private/changes.md`. No unexpected admin
  - A9.2: no local-only admin with full rights; the four service accounts are scoped local accounts
  - A9.3: MFA is on for the owner's cloud account
  - A9 trim: the owner removed the app permissions the home-automation integration account didn't need (**changed by the owner**)
  - A10.1 (screenshot): built-in `admin` and `guest` are both **deactivated**
  - A10.2 (screenshot): ten local accounts. Besides the two built-ins: the owner's daily account (2FA **on**), a second owner account (2FA off), the agent's read and write accounts, the gateway-backup job and reader accounts, and two accounts used by home services. Names in `private/changes.md`. Every account but the owner's daily one has 2FA off. That's expected for service accounts, which can't do 2FA; it matters only for accounts that are admins
  - A10.2: no service account is in the administrators group (owner)
  - A10.3 (screenshot, correcting an earlier answer): the second owner account is **active, not an admin**. Its groups are `users` and `http` (DSM's group for the web server). So the only admin is the owner's daily account, with 2FA on. The second account has 2FA off, which is acceptable for a non-admin. Open: whether anyone uses it, and why it's in `http`; see the backlog note
  - A10.4: QuickConnect is **off** (screenshot)
  - A8.2: Teleport's Manage view doesn't list enrolled devices, so the peer list can't be checked from the console. The owner names three devices. Left to O7 (identity inventory), which needs a source that lists Teleport peers
- Rollback: re-enable what was disabled in the same screens. A deleted VPN peer can't be restored; it's recreated with a new key and the device re-imported
- Approved by / when: tier 3, the owner makes each change
- Couldn't verify:
  - Teleport's enrolled devices: no list in the console, and the read account can't see Teleport at all
  - The NAS group membership of the other accounts: from the owner's answer, not screenshots; the NAS read account can't list users
  - Which app the third permission icon in the console user list is (inferred: Network, Protect, and one more)

## 2026-11-02: Backlog O5, patch lane (vendor side)
- Status: **applied 2026-11-02** by the owner (tier 3: the owner checks and sets the updaters in the UIs; the agent reads and records). Post-update health checks wait for O1
- Target: the gateway console's own updates (UniFi OS and its apps), UniFi device firmware (switches, APs), DSM and its packages; the timing of the gateway backup job
- Why: outcome 4 in `spec.md`: every target updates itself, and the owner hears only about failures. The owner says UniFi auto-update is on; this confirms it and fills the gaps the read accounts can't see
- Read (2026-11-02):
  - UniFi device firmware: **auto-upgrade on, at 03:00 site time** (`unifi_get_mgmt_settings`). All 13 adopted devices report `upgradable: false`, so nothing is waiting. The gateway is on 5.1.34, Network 10.6.109
  - UniFi OS and Network application auto-update: **not visible** through the Network API. Owner checklist item 1
  - Gateway auto-backup settings: the read account gets an error (`RequestError`). The restore point the A3 window used was made around 02:00 local, so the NAS job appears to run before the 03:00 device window (inferred from one sample, not from the job's schedule)
  - NAS: DSM 7.4.1-90080, uptime 49 days. The NAS read connection has no tool for DSM's or Package Center's update settings. Owner checklist items 2 and 3
- Owner checklist (read and set; each line answered in chat):
  1. Gateway console: **Control Plane → Updates.** Is auto-update on for UniFi OS, and for the applications (Network)? At what time? If it's off, turn it on, with the time after the backup job (03:00 or later)
  2. DSM: **Control Panel → Update & Restore → DSM Update → Update Settings.** Which option is selected (important updates only, or all) and on what schedule? Recommended: install important updates automatically, after 03:00
  3. DSM: **Package Center → Settings → Auto-update.** Is it on, for all packages or selected ones?
  4. DSM: **Control Panel → Task Scheduler**, the gateway backup task. What time does it run? It should finish before the earliest update time from items 1 and 2
- Owner's answers (chat, 2026-11-02):
  1. Gateway console: auto-update on, daily at 03:00 (already set)
  2. DSM: now auto-updates daily at 04:00 (**changed by the owner**). One update is pending and should install overnight, 2026-11-03 at 04:00
  3. Package Center: auto-update now on for all packages (**changed by the owner**). It has no schedule; packages update when a release appears
  4. The gateway backup job runs daily at 01:30
- Resulting order each night: backup 01:30 → gateway OS, apps and device firmware 03:00 → DSM 04:00. The restore point is 90 minutes old when the gateway updates. Package updates happen whenever a release appears; they aren't tied to the backup
- Flagged for observability (owner, 2026-11-02): the first DSM auto-update tonight. A read-only check on the morning of 2026-11-03 confirms the DSM version moved past 7.4.1-90080, the NAS rebooted and is healthy, and NFS is running. Scheduled as a one-off local task at 06:30, using the NAS read connection only. From then on this is the patch-lag and post-update health detectors' job (O3, O4)
- Rollback: set DSM's update setting and Package Center's auto-update back to their earlier values in the same screens
- Not in this entry: the post-update health checks. They are observer work and wait for O1
- Approved by / when: owner, in chat, 2026-11-02 (the owner made the changes in the UIs)

## 2026-11-02: Backlog A3, IPS on every internal network
- Status: **applied 2026-11-02**, verified; the 1-hour and 24-hour memory reads are still open (see Applied below)
- Target: gateway, site-wide threat management (IDS/IPS), the list of protected networks
- Why: threat T1. IPS is on in IPS (block) mode, but it inspects the main LAN only. The container VLAN, where the internet-facing VPN gateway and download containers run, and the server VLAN are not inspected. O10 (traffic anomalies) will read IPS events, so every network needs to be covered first
- Current state (read connection, 2026-11-02): IPS enabled, mode `ips`, manual category selection, 26 categories on, 1 of 3 internal networks protected (main LAN). Gateway firmware 5.1.34, controller 10.6.109, memory 74.6%, load average 2.88 (1 min), uptime 4 days
- Who applies it: **the owner, in the UI.** The MCP's threat-management update tool treats the network scope as read-only ("Network scope is read-only"), so the write connection can't make this change. The agent opens and closes the window and does the reads
- Checks first (each one blocks the write):
  1. `scripts/change-window.sh open "A3: IPS on every internal network"` passes, so there's an off-box restore point younger than 3 days
  2. The gateway's memory is under 80% just before the change (read connection)
  3. Categories, mode and the main LAN's coverage are noted from the read connection, so nothing else changes
- Diff (UI: the Intrusion Prevention settings, its protected-networks list; the exact menu path in Network 10.6 isn't verified):
  - Before: main LAN
  - After: main LAN, container VLAN, server VLAN
  - Unchanged: mode (IPS), the 26 categories, traffic identification, device fingerprinting
- Verify:
  1. Read connection: `enabled_networks` lists all three internal networks; mode and categories are as before
  2. The containers still reach the internet through the VPN gateway, and the main LAN's clients still reach the container services they use (the owner checks from a main-LAN device)
  3. Gateway memory and load read again after one hour and after 24 hours. **Roll back if memory stays above 90%**, or if throughput drops in a way the owner notices
- Rollback: in the same UI, deselect the container and server VLANs. Nothing else changes, so no restore is needed
- Follow-up: B2 adds the IoT, camera and guest networks to IPS when it creates them (noted on B2)
- Applied:
  1. Checks: restore point from the NAS job, 11 hours old (`change-window.sh open`, 19:04Z); memory 73.4% just before; mode, categories and coverage as in "Current state"
  2. The owner selected the container and server VLANs in the UI (CyberSecure → Threat Management → Intrusion Prevention → Selected Networks) and saved
  3. Read connection: all three internal networks protected; mode `ips`, traffic identification and fingerprinting unchanged
  4. **Deviation, accepted by the owner:** the save dropped the `emerging-icmp` category (26 → 25). Network 10.6's UI doesn't offer it in any group (the owner checked every group and searched), so it was a leftover from an older version that any UI save would drop. Not restored through the API: the tool validates codes against the gateway's catalog, and the next UI save would drop it again
  5. The owner checked from a main-LAN device: the container web apps load and downloads progress through the VPN
  6. Memory 74.4% and load 3.83, ten minutes after (73.4% and 3.71 before). No IPS events involving the container or server VLANs yet
  7. `change-window.sh close` (19:14Z)
- Still open: memory and IPS events read after 1 hour and after 24 hours; roll back if memory stays above 90% or an IPS block hits the VPN gateway container
- Found on the way: the IPS event log shows repeated high-severity blocks in the last day, from one outside address to the NAS through the forwards (risk R1). Noted on A1
- Approved by / when: owner, in chat, 2026-11-02 ("Run change window"); deviation accepted in chat ("accept ICMP")

## 2026-11-02: Daily scope check in the harness
- Status: applied 2026-11-02 (PR 20 merged); the local scheduled task runs it each morning. The owner asked for it in chat, 2026-11-02 ("make this a daily check ... part of the harness")
- Target: `scripts/daily-check.sh` (new), `.claude/skills/daily-check/SKILL.md` (new), a third `SessionStart` hook in `.claude/settings.json`, `docs/strategy.md` (Rhythm), `CLAUDE.md` (Layout)
- Why: "what's next" kept being answered from the backlog's text alone (friction log, 2026-11-02). A daily check reads the scope changes, filters by the owner calls, checks the candidates through the read connections, then recommends
- Diff: the script reports scope commits on `origin/main` since the last check and the open backlog rows, and records each run in the git common dir (untracked, shared by worktrees). The skill does the reading and the recommendation, read-only. The hook prints one line when the check hasn't run today. A local scheduled task (the owner's machine, not tracked) runs the skill each morning
- Checks: `scripts/check-public.sh tree` passes; the script ran against today's `origin/main`
- Rollback: revert the PR; delete the scheduled task; remove `.git/netstack-daily-check`
- Approved by / when: pending

## 2026-11-02: System definition (spec.md) and the observer phase
- Status: proposed (docs only, no device change). Tier 3 in effect: it changes what the controls serve and adds a phase to the backlog, so the owner approves by merging
- Target: `docs/spec.md` (new), `docs/strategy.md`, `docs/backlog.md`, `docs/vetting/README.md`, `CLAUDE.md`
- Why: the owner's call, in chat, 2026-11-02: the repo had governed only the write path. The owner wants a top-down management plane for the house's infrastructure that keeps up with advisories and with what changes at home on its own, with every target updating itself. The strategy's "governance ahead of the work" diagnosis was half of it; the other half is that the watching layer was never specified
- Diff: `spec.md` defines the system by outcomes, the three planes, the observer (collectors → store → detectors → notifier / proposer / patch lane / interpreter / view), the patch lane (vendor updaters do the update; the observer verifies), what happens on each kind of infrastructure change, and the observer's own governance. `strategy.md` gets a re-cut note, an amended principle 2 and a Phase O. `backlog.md` gets Phase O (O1–O10), supersedes D1 and D3, parks the broker with a reason, and records two owner calls (everything auto-updates; home-automation automations are out of scope). `vetting/README.md` lists what the observer will need reviewed. `CLAUDE.md` points at `spec.md` first and adds phase 4
- Decisions recorded from chat: the observer never writes except the container-image lane in the app VM; it runs as a container on the app VM; push notification is the interrupt channel; the gateway auto-updates like everything else, with the backup job scheduled before its window
- Checks: `scripts/check-public.sh tree` passes with the local denylist; the `check-public` CI job repeats it with the real one
- Rollback: revert the PR
- Approved by / when: pending

## 2026-11-02: Backlog A1, part 2 (close the two NAS inbound forwards)
- Status: **applied and verified 2026-11-05** (tier 2), revised by the owner: close the forwards now, move the download tasks later (new last backlog item E1)
- Target: gateway, the two WAN port forwards to the NAS (TCP+UDP, any source); the NAS service they served
- Why: risk R1. The forwards expose a NAS service to the internet. Once its tasks run in the new container behind the VPN gateway (part 1), nothing needs the forwards
- Preconditions (revised 2026-11-05): part 1 applied and verified (done). The owner chose option 3 over routing the NAS service through a gateway tunnel: it stays where it is, and the task move waits for E1. Accepted consequence: until E1, its inbound connections are lost (slower or stalled), and its listener may still be on but is unreachable from outside
- Diff: disable both port forwards (disable, don't delete, so rollback is one toggle). No other firewall, VLAN or routing change
- Process: chat approval of this entry; owner told a 1Password prompt is coming; `write-gate on unifi-write`; `scripts/change-window.sh open "A1: close NAS peer-port forwards"`; apply; verify; `close`
- Verify: both forwards read disabled through the read connection and no other policy or port forward changed; the NAS web UI and shares unaffected; both ports closed when probed from outside (owner or an outside probe); the new gateways' forwarded ports unaffected
- Rollback: re-enable the two forwards (the 2026-10-28 attempt was rolled back the same way)
- Approved by / when: the owner, in chat, 2026-11-05
- Applied 2026-11-05: change window opened (restore point: the nightly gateway backup, 8 hours old); both WAN port forwards to the NAS toggled to disabled through the write connection, one call each with the owner approving; window closed and the write gate turned off. Nothing else touched
- Verified 2026-11-05 through the read connection: both forwards read disabled; the only two forwards, nothing else listed. Not done: an outside probe of the two ports; confirming the NAS-side listener state (the owner, in DSM); watching the IPS log for the blocks to stop

## 2026-11-02: Backlog A1, part 1 (new VPN provider and a second client container)
- Status: proposed (tier 1 for the container work; tier 2 only if the new client's NFS folder needs a NAS share-permission change)
- Resumed 2026-11-05: the refund is processed and the new account is open; the owner approved part 1 in chat. Read-only checks 2026-11-05: the existing gateway container is unhealthy (old tunnel); the app VM's `/data` mount is already writable, so no share-permission change is needed
- Target: app VM (VPN gateway container, a second gateway + client pair); the NAS download share (NFS mount only)
- Why: A1. Move a NAS service's traffic behind the VPN gateway with a provider that offers inbound port forwarding. The current provider has none. The owner chose a new provider on 2026-11-02 (name in `private/changes.md`) that offers it over WireGuard: the port is assigned at connect and the gateway container supports it natively. The owner checked that the services involved allow VPN use. The refund from the current provider is likely but pending
- Diff:
  1. Existing gateway container: change the provider, with a WireGuard config generated with port forwarding enabled; turn the container's port forwarding on; pin one server so the exit IP is stable; an up-command sets the client's listening port to the assigned port on each (re)connect. Keep the old provider config until the refund is confirmed
  2. New second gateway container + second client container sharing its network namespace, for the private-tracker downloads: its own container-VLAN static IP, its own WireGuard config and pinned server (a different exit IP from the first), its own forwarded port. Uses a second device slot on the new account
  3. The new client gets its own folder on the existing download share over NFS. Share permissions change only if that path isn't already covered; if so, split it out as a tier-2 entry
  4. Download tasks move from the NAS client to the new client (hash-recheck against existing files). The NAS client keeps HTTP/FTP tasks
- No gateway change in this part. The new containers sit on the existing container VLAN; the owner checks that the existing zone rules still fit
- Verify (each gateway container): the exit IP is the new provider's and differs between the two; the forwarded port reads open from outside; the kill switch holds when the tunnel is stopped (no traffic leaves outside it); DNS doesn't leak; after a container restart the client's listening port matches the newly assigned one
- Rollback: restore the old provider config in the first gateway container and restart; stop and remove the second pair; resume the original NAS client tasks (they aren't deleted until part 2 is verified)
- Approved by / when: part 1 approved by the owner in chat, 2026-11-05 (part 2 not yet). Mapping (owner; names in `private/changes.md`): the first config goes to the existing gateway; the second goes to the new pair that replaces the NAS-side service
- Applied 2026-11-05 (container work, over SSH to the app VM, the owner approving each call): the existing gateway now runs on the new provider (custom WireGuard, pinned server, port forwarding, an up-command that sets the client's listening port); a second gateway and client pair added on the next free container-VLAN address. Keys went from the password manager to the VM's `.env` without being printed; the old provider's variables and an `.env` backup stay for rollback. One side change: the existing client's web-UI auth whitelist gained `127.0.0.1/32` (only the two containers share that loopback) so the up-command can call its API; the config was backed up first. Compose changes are two commits in the app VM's local compose repo
- Verified 2026-11-05: both gateways healthy; each client's listening port equals its gateway's forwarded port, before and after a restart; the two tunnels' exit IPs differ from each other and from the home address; the gateways' firewall default policy is DROP in all chains (kill switch) and DNS resolves locally in each. Not yet done: the forwarded ports read open from outside; stopping a tunnel to watch traffic stop; a DNS-leak test page; moving the download tasks (owner, in the client UI)
- Couldn't verify (parts 1 and 2):
  - The gateway container's current environment on the running container (not in tracked docs)
  - The exact up-command call into the client's web API and its auth on this instance
  - Whether the new client's NFS folder needs a NAS share-permission change
  - How the provider treats a lingering session after an unclean disconnect, and how often the assigned port changes in practice
  - Whether the NAS-side listener is off (the read account can't see it)

## 2026-11-02: Backlog A5 (travel router) and A7 (unused switch ports)
- Status: **rejected** by the owner, in chat
- Target: access switches (A7); a router wired into a switch port (A5)
- Why proposed: the 2026-10-21 audit flagged both; the backlog listed them as quick wins
- Why rejected: A7: physical access inside the house is trusted and out of scope. A5: the travel routers are the owner's arcade-game gateways (more exist, offline), not rogue devices
- Diff: none made
- Approved by / when: rejected by the owner, 2026-11-02

## 2026-11-02: Backlog A4 (mDNS reflection scope)
- Status: **deferred** by the owner, in chat; folded into B2
- Target: site-wide mDNS setting
- Why deferred: scoping reflection has no effect until IoT is on its own VLAN, so it belongs with creating those networks
- Diff: none made
- Approved by / when: owner's call, 2026-11-02

## 2026-10-31: Narrow one denylist term so the history scan passes
- Status: **applied by the owner 2026-10-31** (tier 3: this is one of the project's own controls), in `private/denylist.txt` and the `DENYLIST` secret
- Target: one line of the denylist. The pattern itself stays private
- Why: the `check-public` CI scan covers all history, and PR 13's merge commit has a private term in its branch name. Main has failed the scan since that merge, and every PR would fail with it. Nothing on a branch can remove a commit already on main
- Diff: the term no longer matches when a hyphen follows it. Other forms of it still match
- Alternatives considered: rewriting main's history (rejected: rule 9, and the branch name is already public); exempting the commit in the script or workflow (rejected: that bypasses the check, rule 7)
- Check first: done. Tested against the commit metadata: no hits, and the usual forms of the term still caught. No other denylist line matches commit metadata or paths. `scripts/check-public.sh tree` passes locally with the new pattern
- Risk accepted: a future use of the term followed by a hyphen, such as in a branch name, isn't caught
- Rollback: restore the line in both places
- Approved by / when: owner, by running the change, 2026-10-31
- Couldn't verify: that the secret matched the local file before it was overwritten; the secret can't be read back

## 2026-10-31: Container VLAN DHCP DNS to its own gateway (A2)
- Status: **applied and verified 2026-10-31**, inside one tier 2 window (22:25:06 to 22:25:55 UTC, logged in `change-windows.log`). Object names and addresses are in `private/changes.md`
- Target: gateway, the container VLAN's network object, two DHCP DNS fields. No firewall change
- Why: DHCP on that VLAN hands out two resolvers on the server VLAN. Containers → Internal blocks them, and nothing answers there anyway. A DHCP client on the VLAN would get no DNS. Stopgap until B4
- Check first, all from live reads on 2026-10-31 unless noted:
  1. **Pass.** The VLAN hands out the two resolvers `private/network.md` records, with custom DHCP DNS on. Containers → Gateway is the predefined allow, enabled; the only other rule on that pair is the predefined mDNS allow. Containers → Internal still ends in block all, and no user rule reaches the server VLAN
  2. **Pass: nothing answers at either address.** From the admin laptop on the main LAN: DNS over UDP and over TCP timed out on both, and ping failed on both. The controller has never recorded a client at one address; the other's last client was the filter host, last seen 2024-08. A second filter host on the main LAN, last seen 2026-10-23, doesn't answer either. So the block is not what's breaking DNS today; there's no resolver behind it
  3. **Pass: no live DHCP client on the VLAN.** The controller's live list shows one VLAN client, the VPN gateway container, which has a static address. The other containers (static, seen earlier today) drop out of the live list when quiet. The only client ever seen in the DHCP pool is the app VM's old address on its VLAN NIC, last seen 2026-10-20, and the VM's inventory says that NIC has no host address now. An unknown wired client outside the pool was last seen the same day. All 44 wireless clients online are on the main LAN. Impact today: none expected
  4. **Pass, from outside the VLAN.** The gateway answered correct records on its address on this VLAN, queried from the main LAN, and the Containers → Gateway policy allows it. Not tested from a client inside the VLAN (see "Couldn't verify")
  5. **Pass after an owner fix.** `change-window.sh status` first reported no restore point. The backup itself was fine: the manifest, read through the NAS read connection, showed last night's run with `archive_check: ok`. The gate couldn't log in to fetch it, because its NAS password command in `private/change-window.conf` still pointed at the vault the read-only logins left on 2026-10-29. No window had opened since then, so nothing hit this until now. That config is tier 3: the owner repointed the command through `op-ro-read` on 2026-10-31, and `status` now reports a NAS restore point inside the limit
- Diff (one `unifi_update_network` call through the write connection, `confirm: true`):
  - `dhcpd_dns_1`: `<server VLAN resolver 1>` -> `<this VLAN's gateway address>`
  - `dhcpd_dns_2`: `<server VLAN resolver 2>` -> empty
  - `dhcpd_dns_enabled` stays on. A dead second resolver stays out on purpose. If the tool refuses an empty value, the agent confirms by read that nothing changed and comes back; no substitute value is covered by this approval
- Rollback: the same call with the two original values, which are in `private/changes.md`. Not needed
- Verify (read connection, after the write): both fields read back as in the diff, nothing else on the network object changed; the policy list is unchanged; the gateway still answers on that address; the VLAN's clients are still present. Allow about a minute for the read to catch up (2026-10-28 finding)
- Result:
  1. Before (read connection, inside the window): the object matched this entry
  2. Write (write connection, `unifi_execute` → `unifi_update_network`, `confirm: true`), one call, approved by the owner on the prompt. The tool reported both fields persisted, none dropped or coerced, and accepted the empty value
  3. Verify (read connection, under a minute after the write): the two fields read as in the diff, and a before-and-after comparison of the whole object shows nothing else changed. The named Containers policies are unchanged. The gateway answered DNS on the VLAN address, queried from the main LAN. The VPN gateway container stayed online on the VLAN, and its uptime wasn't reset
  4. The write connection was turned off afterwards
- Not covered by the verify: the full policy list was re-read by name only, not all 92 rules; the wait was shorter than the usual minute because the new state was already showing; no DHCP client has taken a lease with the new DNS, since none is on the VLAN
- Found on the way, not part of this change: the server VLAN hands out the same dead pair (see B4). The main LAN has the same pair stored with custom DNS off, so its clients get the gateway. A worktree has no `private/`, so `change-window.sh` silently runs on its defaults there, including the older flags mode, and reports no restore point even when one exists; a link to the real folder fixes that for one session, but git doesn't ignore the link (`.gitignore` matches a directory only)
- Approved by / when: owner, in chat, 2026-10-31 ("Approve A2")
- Couldn't verify: a DNS query from inside the VLAN (it needs `docker exec` on the app VM, which the inventory leaves out on purpose); flow data, because traffic flows returned nothing for this VLAN over 24 hours, so an empty result for these resolvers proves nothing; clients on the VLAN that the controller doesn't list (24 records have no address); whether the filter hosts ignore queries from other subnets, though failed ping and the client records point to them being gone

## 2026-10-31: Accept the NAS port forwards as a known risk (R1)
- Status: proposed; accepted when the owner merges the PR
- Target: docs only. `strategy.md` (T2 re-rated, new "Accepted risks" register), `network.md` (inbound section, finding 1), `backlog.md` (A1 reshaped). No device changes
- Why: the owner identified what the two forwards serve: one service on the NAS, not DSM or the shares. That narrows T2 from "DSM on the internet" to "one listener on the internet", so the docs were overstating the likelihood and understating why it still matters. The owner wanted the service to keep working, so the forwards stayed for now and the exposure was written down as a risk with an exit
- Check first: done. The read account can't see the client's settings (DSM error 105) and Container Manager isn't installed on the NAS, so the client is the built-in one, as the owner said. Which port it listens on and whether the forwards hit only that port are still the owner's to confirm in DSM (network.md, "Couldn't verify")
- Alternatives considered: disable both forwards (zero inbound exposure; the owner declined at the time); a proxy in front of the ports (moves the address, not the code; rejected); restrict the forwards' source (meaningless for this traffic; rejected); the move to the app VM behind the VPN gateway container with provider port forwarding (the exit for R1, now the shape of A1)
- Diff: see the PR
- Rollback: revert the PR; nothing on any device changed
- Approved by / when: owner, in chat, 2026-10-31 ("mark what I am accepting to be a risk"); the merge is the acceptance

## 2026-10-29: Put synology-extras behind write-gate, at repo scope
- Status: **proposed** (tier 3: a new connection and its credential; the owner registers it)
- Target: agent client MCP config and user settings (one new connection, two permission rules)
- Why: the registration in the 2026-10-28 synology-extras entry used user scope and started the server directly. Since then the NAS connections moved to local scope for this repo, and the write connections run behind [write-gate](../tools/write-gate/README.md). synology-extras holds the NAS admin login, so it follows the write connections (owner's choice in chat, 2026-10-29: "Behind write-gate")
- Diff:
  1. Register `synology-extras` at local scope in this repo and its worktrees, with its command wrapped as `write-gate run --name synology-extras -- /usr/bin/python3 -I <repo>/tools/synology-extras/server.py` ([mcp.example.json](../tools/synology-extras/mcp.example.json))
  2. Permission rules unchanged: `allow` on `mcp__synology-extras__package_list`, `ask` on `mcp__synology-extras__package_upgrade`, none for the whole server
  3. Use: when a package check or upgrade is next, the agent says so and runs `write-gate on synology-extras`. Starting the server reads no password; each tool call runs `op read`, so the 1Password prompt comes with the call
  4. Docs: [change-control.md](change-control.md) (also puts the synology-extras row back inside the connection table, which a merge had pushed below it), the synology-extras README and vetting conditions, and EX-1's scope in [exceptions.md](exceptions.md)
- Rollback: `claude mcp remove synology-extras -s local` in each checkout, and remove the two permission rules
- Verify: a new session here shows `synology-extras` connected with no tools and no prompt. `write-gate on synology-extras`, then `package_list` brings a 1Password prompt and no click; `package_upgrade` with its default dry run needs a click
- Approved by / when: placement behind write-gate, owner, in chat, 2026-10-29. Registration pending (owner)
- Couldn't verify: how often 1Password asks again when the password is read on each call; that the server works behind the gate (the gate is tested live only with `unifi-write`)

## 2026-10-29: No 1Password prompts for read connections; write connections only when needed
- Status: **proposed** (tier 3: agent credentials and the write connections themselves; the owner applies). Steps 0 and 3 were applied by the agent on 2026-10-29 at the owner's request (logged here per rule 4)
- Target: agent client MCP config and user settings (UniFi plugin options, the NAS launcher); 1Password (a new vault and a service account); macOS Keychain (one item)
- Why: every MCP connection runs `op read` when it starts, so each new session triggers up to four 1Password approvals. Two of them are for **read-only** accounts, which shouldn't need the owner at all. The UniFi read plugin is also enabled for every project, so it prompts in unrelated work too. The 2026-10-28 entry noted this ("each MCP start is its own `op` process"). [change-control.md](change-control.md) lists the read connections as "Prompts: none", which is only true of tool calls, not of the launch
- Constraint: 1Password stays the single source of truth. The Keychain copies were dropped on 2026-10-28 because they went stale, so this proposal doesn't bring password copies back
- Diff:
  0. **Applied 2026-10-29 (agent, owner asked "make it stop"):** `synology`, `synology-write` and `unifi-write` moved from user scope to local scope for this repo and its three existing worktrees. Other projects no longer start them. Backup of the client config taken first. New worktrees do inherit them (seen 2026-10-29, see step 1)
  1. **Read connections stop prompting.** The owner creates a 1Password vault holding only the gateway and NAS read-only items, and a service account with **read access to that vault only**. Its token goes into one login Keychain item. A small wrapper (`op-ro-read <ref>`: loads the token from the Keychain into `OP_SERVICE_ACCOUNT_TOKEN`, then runs `op read`) replaces plain `op read` for the two read connections only: the UniFi plugin's `password_command`, and the NAS read launcher (the launcher is shared with the NAS write connection today, so it needs a switch or a second launcher). Passwords still live only in 1Password; what's cached locally is a revocable token that can only read the read-only items
     - **Done 2026-10-29 (owner, in their own terminal):** read-only vault created; the two read-only logins moved into it (the write logins stay where they were); service account created with `read_items` on that vault only and a 90-day expiry; its token saved straight into a login Keychain item without being displayed. Names and IDs are in `private/`
     - **Checked 2026-10-29 (agent):** the Keychain item exists; through the token, the read-only vault is the only one visible and holds exactly the two logins; both write logins are refused
     - **Applied 2026-10-29 by the owner** with a private script: the wrapper is [tools/op-ro-read](../tools/op-ro-read/README.md) (tested against both read items, lengths only, and refused on a write item). The script installed it, pointed the UniFi plugin's `password_command` at it, added a token mode to the NAS launcher (on only when the read connection sets `SYNOLOGY_RO_TOKEN_SERVICE`, so the NAS write connection keeps `op read` and its prompt), and repointed the NAS read connection, backing up each file first
     - **Checked 2026-10-29 (agent), static:** the installed wrapper matches the repo copy; the gateway read `password_command` and the NAS read path both return a value when run as configured, the NAS one in a minimal environment; the NAS read connection is repointed in the repo and all three worktrees; the NAS write connection has no token setting
     - **Checked 2026-10-29 (agent, from the client's MCP logs of a new session in a new worktree):** both read connections connected with no prompt (gateway 2.6 s, NAS 3.7 s). The owner got one 1Password prompt, from the write connections: both waited on it and timed out after 30 s. That's what step 2 removes. The new worktree also inherited the repo's local-scope servers, which answers the open question in step 0. **Not yet run:** the read smoke test through the new connections
  2. **Write connections off until needed.** Applied 2026-10-29 by the owner with a private script (client config backed up first); the agent checked the installed gate matches the repo and both write connections are wrapped in the repo and all three worktrees. Each write connection's MCP entry runs through [write-gate](../tools/write-gate/README.md). While writes are off it's a stand-in with no tools, so starting a session reads no write password and shows no 1Password prompt
     - **The agent turns writes on, not the owner** (owner, 2026-10-29: "you call that tool for me when it is time to write ... I don't want two steps to authenticate"). When a write is next, the agent tells the owner a 1Password prompt is coming and runs `write-gate on <connection>`. The gate starts the real server in place, the owner approves the one prompt, and the tools appear without a reconnect. The per-call `ask` click stays: it approves the specific change (rule 5), it isn't a sign-in. `CLAUDE.md` rule 5 says this
     - **One prompt:** windows are per connection and per session. `on` records the session that ran it, so other open sessions stay off. Default 60 minutes, max 240; afterwards the real server stops once no call is in flight. A failed or ignored prompt isn't retried until `on` is run again
     - **Not a security boundary:** the agent can turn a window on, but that only lets the real server ask 1Password. The owner's approval of that prompt and of each call are still the controls. Closer to [jit-design.md](jit-design.md)'s "no standing write access" than having the write accounts logged in for every session
     - **Not the client's own disable:** the first draft used the client's per-project MCP disable, but reports say it fails in the desktop app, isn't inherited by worktrees and hasn't always applied at startup. A connection that *fails* instead gets skipped for 15 minutes, which is why the gate serves a stand-in rather than exiting
     - **Checked 2026-10-29 (agent):** 11 offline tests pass (also in CI), with a fake server behind the gate: stand-in while off, live swap with a `tools/list_changed` and a working call, removal when off, a window for another session ignored, a failed start not retried. Against the real client, a gated server shows **Connected** while off. A dry run of the owner's config edit wraps only the two write connections, each with its own name, and is idempotent
     - **Live test 2026-10-29 (owner, in a new session; no write made):** the gateway write connection connected as the stand-in in 59 ms at session start, with no prompt. `write-gate on` for it, then one 1Password approval; 36 s later the real server was up and the client logged "Received tools/list_changed notification, refreshing tools". `write-gate off` 10 s later: a second refresh, status back to `off`. The NAS write connection stayed off throughout (one prompt, not two). Cross-check, the controller's audit log (owner's screenshot): one write-account login at the same second the real server came up, none at session start. Earlier that day, before the gate, there's a write-account login at every session start, and one about 5 minutes after a session whose write connection had timed out waiting on 1Password (likely a late approval of that prompt; not confirmed)
     - **Not verified:** that the write tools were then listed in that session's tool set (the client log shows the refresh, not its result)
     - The owner applies it with a private script (backs up the client config first)
  3. **UniFi read plugin scoped to this repo. Applied 2026-10-29 (agent, owner: "Do step 3"):** `unifi-network@unifi-plugins` set to `false` in the user's `enabledPlugins` (backup taken first) and `true` in this repo's `.claude/settings.json` (this PR). Its options (`pluginConfigs`) stay in user settings. Until this PR merges, only this branch's checkout has the project setting, so the plugin won't load in the main checkout
  4. **Docs, once applied:** [change-control.md](change-control.md)'s connection table (prompts at launch vs per call, write connections off by default) and [jit-design.md](jit-design.md)'s "Where we are"
  5. **Automated token rotation** (owner, 2026-10-29: "I want rotation automated"). The service account from step 1 is created with `--expires-in 90d`, and a launchd job rotates it before then:
     - Runs daily as the owner, outside the agent. The owner installs it (tier 3); the agent never calls it. It does nothing until the token is within 14 days of expiry, read from a local non-secret file holding the expiry date
     - Then: `op service-account create <name>-<date> --vault <read-only vault>:read_items --expires-in 90d --raw`, written straight into the Keychain item (never printed or logged). It checks the new token with one `op read` of a read-only item, and only then updates the expiry file. On any failure it keeps the current token and tries again the next day
     - **One owner approval per rotation.** `op service-account create` needs the owner's 1Password sign-in, so the desktop app asks for Touch ID. Rotating with no person at all would mean keeping a credential for the owner's whole 1Password account on disk, which is far more powerful than the read-only token it rotates. Rejected
     - If the prompt is missed, the next day's run asks again. A macOS notification reports success or failure, and the `SessionStart` hook warns within 14 days of expiry as a backstop. If the token does expire, the read connections fail to start (fail closed) and nothing falls back to a broader account
     - No overlap problem: the old token keeps working until its own expiry. The CLI can't list or revoke service accounts, so a leaked token is revoked in the 1Password web app, and expired accounts are deleted there now and then
     - Built first-party under `tools/` with a [build-or-adopt](vetting/build-or-adopt.md) pass first: landed on step 4, no third-party tool found (search 2026-10-29; the CLI has no rotate, list or delete for service accounts). Record and checklist: [vetting/op-rotate.md](vetting/op-rotate.md)
     - **Built 2026-10-29 (agent, owner: "lets build it now"):** [tools/op-rotate](../tools/op-rotate/README.md), 11 offline tests (also in CI) with fake `op`, `security` and notifier: not due does nothing; due rotates with the exact `create` argv; a denied prompt, a bad token, a token that can't read, or a failed Keychain write each keep the current token; the token appears in no argv, log, state or notification; a config value can't inject `security` options. A `SessionStart` hook runs `op-rotate status --hook`, silent unless within 14 days, failed or expired, and silent where it isn't installed
     - **To apply (owner):** a private install script writes the config, seeds the current service account and its expiry, installs the launchd agent, and does one test rotation through launchd (one 1Password approval). That test answers the main open question: whether 1Password prompts for `op` started by launchd
     - **Applied 2026-10-29 by the owner** with the private script; the agent checked the result. The test rotation ran from launchd (not a terminal): 1Password prompted, the owner approved, and the new service account was created, checked and saved 6 s after the run started. Through the new token a read-only item reads (length only). The launchd job is loaded and exited 0; the installed script matches the repo. The previous service account stays valid until its own expiry and can be deleted in the web app. Next rotation from about 2027-01-13
- Risk: the Keychain item is readable by any process the owner runs, the agent's shell included, so the agent *could* recover the read-only passwords. That's the same access the read connections already have, and rule 3 forbids it. Limits: the token can only read one vault holding only read-only items, and the owner can revoke it in 1Password at any time
- Rollback: 0, move the three servers back to user scope (or restore the `~/.claude.json.bak-20261029-*` backup). 1, point both read connections back at plain `op read`, then delete the service account and the Keychain item. 2, re-enable the write connections. 3, re-enable the plugin in user settings
- Verify: a new session in another project starts none of these connections and shows no prompt. A new session here starts both read connections with no prompt and passes the 2026-10-28 read smoke test. Both write connections are off. Enabling one in `/mcp` brings up one 1Password prompt, and a tier-1 call still needs its own approval
- Approved by / when: step 0, owner, in chat, 2026-10-29 ("make it stop please"). Step 3, owner, in chat, 2026-10-29 ("Do step 3"). Steps 4 and 5 pending; steps 1 and 2 applied by the owner (owner asked for this proposal in chat, 2026-10-29: "Write the proposal"; confirmed in chat that the plan supports service accounts, "I can use a service account here")
- Couldn't verify: that a service account can't create another service account (expected from the docs, which require a user account with permission; this is why step 5 needs an owner approval); whether 1Password limits how many service accounts an account can have, expired ones included; whether `op` with a service-account token avoids the desktop-app prompt in every case (expected: yes, it doesn't use the app integration); whether 1Password logs service-account reads somewhere the owner can audit

## 2026-10-29: Exceptions cascade and build-or-adopt rubric
- Status: **proposed** (tier 3: these are the project's own controls). Drafted after the owner's review comments on PR 5: rules shouldn't be so rigid that exceptions pile up, exception detail shouldn't cost context in `CLAUDE.md`, and the rubrics need periodic review
- Target: [exceptions.md](exceptions.md), [vetting/build-or-adopt.md](vetting/build-or-adopt.md), `CLAUDE.md`
- Why: the first exception (`synology-extras` reads on an admin login) was written straight into rule 5, and the reasoning for building `synology-extras` wasn't recorded anywhere a later session could find. The third-party vs homegrown rubric the owner remembered wasn't written down
- Diff:
  1. `exceptions.md`: a cascade (is it really an exception, do it within the rule, narrow it, change the rule, a registered exception with compensating controls and a review-by date, or don't). The register starts with EX-1, `synology-extras` read-only tools without a prompt
  2. `build-or-adopt.md`: a cascade (use what's connected, widen a permission, adopt third-party, build first-party gaps only, or keep it manual), with Package Center as the worked example. Its step 3 (search for an existing third-party DSM package MCP) was not done and is flagged
  3. `CLAUDE.md`: the `synology-extras` sentence in rule 5, the old rule 10 and the layout detail are removed. The new rule 10 is one line pointing to both rubrics
  4. Both rubrics and every exception have review-by dates (first: 2027-01-29). A reminder in the `SessionStart` hook is proposed, not built
- Rollback: revert the docs and `CLAUDE.md`
- Approved by / when: direction, owner, in PR 5 review and in chat, 2026-10-29 ("Draft one fresh"); content pending review

## 2026-10-28: Upgrade process for the Synology MCP, and overlap with synology-extras
- Status: **proposed** (tier 3: it changes how the agent's controls are maintained). The overlap rule itself was decided by the owner in chat
- Target: process; [vetting/synology-mcp-upgrades.md](vetting/synology-mcp-upgrades.md), `tools/synology-extras/test_server.py`
- Why: nothing defined what happens when `mcp-server-synology` releases a new version, or what happens when it gains a tool `synology-extras` already has. A future session won't remember this conversation, so it's written down and enforced by a test
- Diff:
  1. Upgrade path: provenance, tag diff, new tools blocked until reviewed, overlap check, new lock, addendum, owner switch, smoke test, rollback; plus an emergency path
  2. Overlap rule: one path per action, keep the safer one. Retire ours if theirs is as narrow and safe, deny theirs if it's broader, decide per tool if mixed
  3. Tripwire: each `synology-extras` tool records the upstream version it was checked against; a test fails if that doesn't match the pin in `locks/mcp-server-synology.in`
  4. Gap noted, not changed: both Synology connectors still start under `uvx` with floating dependencies
- Rollback: revert the doc, the rule and the test
- Approved by / when: overlap rule, owner, in chat, 2026-10-28 ("Make the PR"); the process as a whole pending review of this PR

## 2026-10-28: First-party synology-extras MCP (package list and upgrade)
- Status: **proposed** (tier 3: it adds an agent control, so the owner registers it). Code, offline tests and vetting are in this PR; no live DSM call has been made yet
- Target: agent client MCP config and permission rules; the NAS (Package Center, through the existing NAS write account)
- Why: vendor security advisories (Synology-SA-26:14 was the trigger) are fixed by package updates. The vetted Synology MCP has no package tools, and SSH would give the agent a full shell on the NAS
- Diff:
  1. New `tools/synology-extras/` server, starting with two tools, `package_list` and `package_upgrade` (upgrade only, Synology's servers only, dry run by default). Review: [vetting/synology-extras.md](vetting/synology-extras.md)
  2. Owner registers it from `tools/synology-extras/mcp.example.json`, using the NAS write account's 1Password item. No new account
  3. **Gating per tool, one connector** (owner, 2026-10-28). DSM needs an administrator even to list packages, so `package_list` runs on the admin login with an `allow` rule (no prompt), and `package_upgrade` has an `ask` rule. Recorded as exception EX-1 in [exceptions.md](exceptions.md): the password never reaches the agent, and the only way to widen the tool set is a reviewed PR
  4. **Scope:** `synology-extras` holds only what the third-party Synology MCP can't do. Overlaps are retired when upstream catches up (see [vetting/synology-mcp-upgrades.md](vetting/synology-mcp-upgrades.md))
  5. Tier for `package_upgrade`, owner's choice: proposed **tier 1** (one package, from Synology, approved per call), logged here after each use with role names only; installed package names and versions go in `private/`
- Rollback: remove the MCP entry and its permission rules. A package upgrade itself can't be rolled back from DSM
- Verify: `package_list` returns the installed packages; a dry run reports the right from/to versions; one upgrade of a low-risk package, checked in Package Center
- Approved by / when: design and gating, owner, in chat, 2026-10-28 ("I would like to do synology-extras", ungated list). Registration still pending (tier 3, owner)

## 2026-10-28: Apply vendor security updates for Synology-SA-26:14
- Status: **closed 2026-10-28** after the owner checked Package Center. Details in `private/changes.md`
- Target: the NAS
- Why: [Synology-SA-26:14](https://www.synology.com/en-au/security/advisory/Synology_SA_26_14), critical remote code execution in some DSM packages
- Diff: see `private/changes.md`
- Approved by / when: n/a

## 2026-10-28: Governance proof: denied write and read-connection refusal
- Status: **tested 2026-10-28; no change made.** End state matches the start state (UTC times below fall on 2026-10-29)
- Target: the same in-wall access point as the proof of concept below; controller device name only
- Why: the proof of concept showed the approved path working. This tests that the controls actually stop a write: a write the owner denies, and a write attempted through the read connection
- Diff:
  1. Before (read connection, 01:59 UTC): name `<model default>`, online
  2. Deny test (write connection, `unifi_execute` → `unifi_rename_device`, new name `deny-test`, `confirm: true`). **Approval prompt appeared** showing the tool, device and new name (owner's screenshot, 01:59:43 UTC). Owner clicked **Deny**; the client rejected the call and nothing was sent
  3. Verify (read connection, 02:00 UTC): name still `<model default>`, online
  4. Negative test (read connection, same tool, new name `read-test`): refused by the read connection's own policy before any controller call ("Update is disabled by policy for devices"). No prompt, since the read connection has none
  5. Verify (read connection, 02:00 UTC): name still `<model default>`, online
- Findings:
  - Both controls held. Deny ends the agent's turn, so the owner has to tell it to carry on afterwards
  - The read-connection refusal came from the MCP's policy layer only. Whether the controller would also refuse the view-only account (a 403) wasn't tested, because that needs the read connection's policy turned on (tier 3)
  - Independent audit: the controller's **Admin Activity** log (owner's screenshot from the UI) shows exactly two entries, both attributed to the write account: the two proof-of-concept renames at 01:25:57 and 01:27:37 UTC. There is **no entry** for the denied call or the read-connection attempt. The agent can't reach this log: the network event log has no rename events, and `/system-log` with admin categories returns HTTP 400. So the audit trail is checked by the owner, outside the agent
  - The write connection runs with the MCP's own permission mode set to bypass, so the client `ask` rule is the only per-call gate on it
- Rollback: none needed
- Approved by / when: owner, 2026-10-28. Read-connection test approved in chat ("the new tests"); Deny clicked by the owner on the prompt

## 2026-10-28: Proof of concept: tier-1 rename through the write connection
- Status: **applied and reverted 2026-10-28** (temporary test; the owner hasn't chosen real AP names yet). End state matches the start state
- Target: one in-wall access point (one of three sharing the model's default name); controller device name only
- Why: first end-to-end test of the per-call-approved gateway write connection, and of whether the client's `ask` rule is enforced for it
- Diff:
  1. Before (read connection, 01:24 UTC): name `<model default>`, online, uplink on the core switch
  2. Write 1 (write connection, `unifi_execute` → `unifi_rename_device`, `confirm: true`): `<model default> -> test-rename`. **Approval prompt appeared** (owner confirmed, screenshot taken before approving). Returned success
  3. Verify (read connection): name `test-rename`, briefly `provisioning`, then `online`, same IP and uplink
  4. Write 2 (same tool): `test-rename -> <model default>`. **Approval prompt appeared** (owner confirmed, screenshot taken). Returned success
  5. Verify (read connection, 01:28 UTC): name back to `<model default>`, `online`, same IP
- Findings: the `ask` rule held in auto mode. Each prompt showed the tool, the device and the new name before anything ran. The read connection lagged the write by up to about a minute (it reported the old name until the AP's next check-in), so verify after a short wait rather than right away. Tool discovery used the read connection's `unifi_tool_index`, so only the two writes went through the write connection
- Rollback: write 2 was the rollback
- Approved by / when: owner, by clicking Allow once on each prompt, 2026-10-28; task set by the governance session the same day

## 2026-10-28: Backup job creates a fresh gateway backup each night
- Status: **applied 2026-10-28.** Deployed on the NAS; first on-demand run stored a backup created the same minute, `archive_check: ok` (verified by the agent through the read-only NAS account). Test: on-demand create returned `rc: ok` in about 1 s; the download was a valid archive; the file does not join the auto-backup list and its name is fixed per controller version, so it is overwritten each run and nothing builds up. The updated job ran twice locally against the gateway (exit 0), and a **test decrypt** with the offline key reproduced the original file's hash exactly
- Target: the NAS backup job; the gateway's network backups (via the backup account, Network Full Management)
- Why: on Network 10.6 the auto-backup schedule is weekly only and the UI has no daily option. "Back Up Now" on the console page makes a cloud console backup, not a network backup the job can fetch
- Diff: before pulling, the job calls the API to create an on-demand network backup and downloads that file. No gateway setting changes. It creates one backup file on the gateway per run
- Test: one on-demand backup created by hand with the backup account, downloaded, validity checked, then discarded
- Rollback: revert the job script; the job falls back to pulling the weekly auto-backups
- Approved by / when: owner, in chat, 2026-10-28 ("Yes, test it")

## 2026-10-28: Agent credentials from 1Password; both MCPs on the read-only accounts
- Status: **applied 2026-10-28** in the agent client config (the NAS launcher swap is done by the owner). Verified before switching: all four agent accounts log in. Gateway read account: Network `readonly`. Gateway write account: Network `admin` and super admin; the owner reduced it the same day to Network **Site Admin** with no other app or admin-management access, and the agent confirmed it is no longer a super admin. NAS read account: not in `administrators`. NAS write account: in `administrators`
- Target: agent client user settings (UniFi plugin options), MCP config (Synology env), the NAS MCP launcher
- Why: the owner keeps the agent passwords in 1Password; the Keychain copies were stale after the accounts were renamed
- Diff: UniFi username → read account, `password_command` → `op read <ref>`, owner's personal API key removed. Synology username → read account, launcher reads `op read "$SYNOLOGY_OP_REF"` instead of the Keychain
- Note: each MCP start is its own `op` process, so each one triggers a 1Password approval
- Smoke test 2026-10-28, after reload, both MCPs on the read accounts:
  - Gateway: `list_networks`, `list_firewall_policies`, `list_clients`, `list_port_forwards`, `list_devices` work. `list_backups` returns 403 (as expected with View Only)
  - NAS, works: `synology_status`, `synology_system_info`, `list_shares`, `list_directory`. `synology_health_summary` succeeds but returns only the system section
  - NAS, needs admin (error 105): `synology_volume_status`, `synology_storage_pool`, `synology_disk_health`, `synology_utilization`, `synology_list_users`, `synology_get_user_permissions`, `synology_services`
  - NAS: the read account lists every share. Not checked yet: whether it can read files in all of them, or only see their names
- Parked: disk, volume and pool health need admin on the NAS. Nothing depends on them yet; revisit with drift detection (SNMPv3 read-only is the likely route)
- Rollback: restore the `.bak-1password` copies of both config files and the previous launcher
- Approved by / when: owner, in chat, 2026-10-28 ("we will now use 1Password, fix the configuration")

## 2026-10-28: Split each MCP into a read connection and a per-call-approved write connection
- Status: **applied 2026-10-28** in the agent client (takes effect in a new session). Gateway write connection runs from the hash-locked environment and was checked to start and log in as the write account. `ask` rules cover both write connections; the NAS write connection also denies `synology_login`. `change-window.sh` runs in gate-only mode. Not yet verified: that the approval prompt appears in a new session, and one real tier-1 write end to end. Not done: a hash lock for the NAS write connection (its launcher still uses `uvx`), and TLS verification for both write connections (the MCPs only support verify on or off, and both devices use self-signed certificates)
- Target: agent client MCP config and permission rules; gateway and NAS agent accounts (2026-10-28: the original agent account on each device was renamed to become the write account, with its password unchanged; the read-only accounts are new)
- Why: change windows need a script, two plugin reloads and a fresh restore point for every write, which is too much for small fixes. With the agent's gateway account at View Only and no write account wired up, the agent can't make gateway fixes at all
- Diff:
  1. Read connections (gateway, NAS) log in as the read-only accounts. No prompts. The gateway read connection drops the owner's personal API key (done; see the 1Password entry above)
  2. New write connections log in as the write accounts, run from the hash-locked environments, and have an `ask` rule on every tool, so each call needs one owner click. Gateway `delete` stays off
  3. The 46 NAS deny rules move from deny to `ask` on the write connection only; the read connection keeps them
  4. Rules: firewall, VLAN, WAN, VPN and NAS share-permission changes still need a `changes.md` entry and a fresh restore point first. Account, authentication, backup and snapshot changes stay with the owner. Everything else is click-to-approve, and the agent logs it here afterwards
  5. `change-window.sh` stays for tier-2 changes; `change-control.md` and `CLAUDE.md` rule 5 are updated to match
- Rollback: remove the write connections and their rules; the read connections keep working
- Approved by / when: owner, in chat, 2026-10-28 ("Build the split")

## 2026-10-28: Rename one access switch (name only)
- Status: **applied 2026-10-28 by the owner in the UniFi UI, outside a change window.** The owner asked for a window in chat, but `change-window.sh open` was blocked (no usable off-box gateway backup on record), so the owner made the rename by hand. The agent did not apply it. Not verified by the agent after the fact
- Target: one access switch (recovered today after a physical reset and re-adopt); controller device name only
- Why: after the reset it came back with the model name; the owner wants a role-based name
- Diff: device name `<model default> -> <owner's chosen name>` via `rename_device`. No port, VLAN, firewall or gateway change
- Window note: `open` enables server-wide `policy_update`, which also covers reboot, firmware upgrade and client deletion ([vetting](vetting/unifi-mcp.md), Finding 5). Had a window opened, the agent would have applied only the rename. The category-scoped window entry above would narrow this
- Rollback: rename it back
- Verify (agent): `list_devices` shows the new name; the switch stays online with the same port table
- Approved by / when: owner, in chat, 2026-10-28 (asked for a window; the backup gate blocked it, so no window was opened and the change did not go through the process)
- Follow-up: record whether low-risk, non-gateway changes should get a lighter path or a logged owner override

## 2026-10-26: Gateway: agent account to View Only
- Status: **applied 2026-10-28** by owner. Smoke test 2026-10-28: `list_networks`, `list_firewall_policies`, `list_clients` and `list_port_forwards` work; **`list_backups` returns 403**, so listing and downloading backups needs more than View Only. The remote-user VPN network also no longer appears in `list_networks` (5 networks instead of 6), so View Only hides some objects. Consequence: the backup job's account will hit the same 403 and needs the lowest role that can list backups
- Target: the agent's local gateway account (used by the UniFi MCP)
- Why: write access should come only from change windows; the account's current role is unknown
- Diff: UniFi OS → Admins & Users → agent account → Network role **View Only**, no other app access, no remote/cloud access
- Verify (agent, read-only): `list_networks`, `list_firewall_policies`, `list_clients`, `list_port_forwards`, `list_backups` still succeed. Any that fail get recorded as needing a higher role
- Rollback: restore the previous role
- Approved by / when: owner, in chat, 2026-10-26

## 2026-10-26: NAS: non-admin account for the agent's everyday reads
- Status: approved 2026-10-26; owner creates the account, agent runs the smoke test
- Target: NAS accounts; the Synology MCP config (username + Keychain item)
- Why: the agent's NAS account is in `administrators` ([vetting](vetting/synology-mcp.md))
- Plan:
  1. Owner creates a new non-admin NAS user for the agent: not in `administrators`, read-only on the shares the agent should see, no access elsewhere, DSM desktop and File Station allowed, everything else denied.
  2. Owner adds its password to the Keychain under service `synology-mcp`, then switches the MCP config's username to it.
  3. Agent runs the read smoke test: `synology_status`, `synology_system_info`, `synology_volume_status`, `synology_storage_pool`, `synology_disk_health`, `synology_health_summary`, `synology_utilization`, `list_shares`, `list_directory`, `synology_list_users`, `synology_get_user_permissions`, `synology_services`. Each one gets recorded as works / needs admin.
  4. Decide from the results: if the health and storage reads need admin, those go through a change window, or later through the proxy in [jit-design.md](jit-design.md).
  5. The current admin account stays for the owner's own use and is removed from the agent's config.
- Rollback: switch the MCP config back to the previous account
- Approved by / when: owner, in chat, 2026-10-26

## 2026-10-26: Synology MCP: deny write tools in the agent client
- Status: **applied 2026-10-26.** 46 deny rules in the agent client's user settings (43 write tools, `synology_login`, Edit/Write on the server's config directory). Verified: the denied tools dropped out of the agent's available tools right away, and read tools still work. Backup of the previous settings kept next to the file
- Target: agent client user settings (permission deny rules)
- Why: 43 write tools with no gating, running as a NAS administrator, no per-call prompt ([vetting](vetting/synology-mcp.md))
- Diff: add `deny` rules for the 43 write tools and `synology_login`, plus deny writes/edits to the server's config directory (so the remote bridge can't be enabled)
- Rollback: remove the rules
- Approved by / when: owner, in chat, 2026-10-26

## 2026-10-26: Synology MCP: hash lock, fixed working directory, TLS verification
- Status: proposed
- Target: the local wrapper script that starts the Synology MCP
- Why: floating dependencies; `./.env` gets loaded from the agent's working directory; TLS verification off while sending an admin password
- Diff: `cd` into the wrapper's own directory before starting; run from a venv built from `docs/vetting/locks/mcp-server-synology-1.8.0.txt`; `VERIFY_SSL=true` with `REQUESTS_CA_BUNDLE` set to the NAS certificate (requires a cert valid for the address used)
- Rollback: restore the previous wrapper
- Approved by / when: pending

## 2026-10-26: Synology MCP: non-admin account for everyday reads
- Status: proposed (needs testing which read tools work without admin)
- Target: NAS accounts; Synology MCP config
- Why: the agent's NAS account is in `administrators`
- Diff: create a non-admin read account for daily use; keep admin credentials for change windows only, or put a filtering MCP proxy in front with a read-tool allowlist and a call log
- Rollback: switch the MCP back to the current account
- Approved by / when: pending

## 2026-10-26: Run the UniFi MCP from the hash-locked environment
- Status: proposed
- Target: agent machine; the UniFi MCP server launch command
- Why: `uvx unifi-network-mcp==0.38.3` re-resolves the libraries that hold the permission gate on every run ([vetting](vetting/unifi-mcp.md), Finding 3)
- Diff: create a venv from `docs/vetting/locks/unifi-network-mcp-0.38.3.txt` with `--require-hashes --no-deps --no-build`; point the MCP server command at that venv's `unifi-network-mcp` instead of `uvx`; disable the plugin's own server entry
- Rollback: re-enable the plugin's server entry
- Approved by / when: pending

## 2026-10-26: Category-scoped change windows
- Status: proposed
- Target: `scripts/change-window.sh`
- Why: server-wide `update` also enables reboot, firmware upgrade, port power-cycle and permanent client deletion ([vetting](vetting/unifi-mcp.md), Finding 5)
- Diff: `open` takes the categories the change needs and enables only `UNIFI_POLICY_NETWORK_<CATEGORY>_<ACTION>` for those, leaving server-wide create/update off. First check how the client passes extra env vars to the MCP process
- Rollback: revert the script
- Approved by / when: pending

## 2026-10-26: Daily gateway backups to the NAS
- Status: approved 2026-10-26 (design in [gateway-backups.md](gateway-backups.md)); **NAS job running since 2026-10-28.** First run (owner-triggered, exit 0): pulled the newest gateway auto-backup (2026-10-25), `archive_check: ok`, encrypted to the offline key, manifest written; verified by the agent through the read-only NAS account. The backup share turned out not to be encrypted at the folder level; left as is, since every file is encrypted to the offline key. Weekly-to-daily isn't possible on Network 10.6 (no UI option); replaced by the on-demand entry above. Laptop gate connected 2026-10-28: `change-window.sh` fetches the manifest and the latest backup over the DSM API as the agent's read-only NAS account (TLS key pinned; a wrong pin is refused). `status` reports a NAS restore point 0 h old
- Finding 2026-10-28: listing backups (`cmd/backup list-backups`) returns 403 for both **View Only** and **Site Admin**. The backup account currently has the predefined Viewer role, which also grants read access to the other UniFi apps and the user list; it needs Network only. Retested the same day with Network **Full Management** and no other app or admin access (not super admin): listing works (8 auto-backups, newest 2026-10-25) and downloading works (HTTP 200). So Full Management is the lowest role that works. Community sources saying Super Admin or Owner is required are outdated for this firmware. Trade-off: the job's credential can change the entire network, so it stays on the NAS only, local-only, and readable only by the job user
- Target: gateway (new backup account; auto-backup weekly → daily), NAS (share, two users, immutable snapshots, scheduled job)
- Why: the only gateway backups are stored on the gateway itself; change windows need a verified off-box restore point
- Diff: see the build order in gateway-backups.md; the gateway auto-backup schedule `30 0 * * 0` → `30 0 * * *`, max files unchanged
- Rollback: disable the NAS task; set the auto-backup schedule back to weekly; the share and snapshots can stay
- Approved by / when: owner, in chat, 2026-10-26 (design; each device step still runs as its own step)

## 2026-10-26: Disable stale WAN port forwards to the NAS
- Status: **rejected after being applied: rolled back 2026-10-28.** End state matches the start state (both rules enabled)
- Target: gateway, two port-forward rules to the NAS
- Why (as proposed): they expose the NAS to the internet on two ports; the service they were thought to be for now runs behind a VPN tunnel in the app VM
- Diff:
  1. Before (read connection): both rules enabled, TCP+UDP, any source
  2. Disable (write connection, `unifi_toggle_port_forward`, `confirm: true`), one call per rule, approval prompt on each. Both returned `enabled: false`; read-back confirmed
  3. Owner: a different client on the NAS, which the agent didn't know about, still uses both forwards. **The premise was wrong**
  4. Rollback, re-enabling both (write connection, same tool), one call per rule. The owner denied the second prompt at first, thinking it was the read-back; the agent stopped, checked state through the read connection (one rule on, one off), and the owner then approved the retry
  5. Verify (read connection): both rules enabled, as before
- Findings:
  - **Process failure: the "Check first" step was skipped.** It asked whether anything on the NAS still used the ports. The agent assumed nothing did, applied the change and noted the skip afterwards. Writing a skipped step down doesn't make skipping it safe. Proposed for `change-control.md` (owner's call): a check in a proposal blocks the write until it's done or the owner waives it in chat
  - The task list showed the rollback as done while the second write was still waiting for approval, so the prompt looked like a read. One step per write call from now on
  - The forwards aren't stale, but they still expose the client to the internet from any source. Narrowing that is a new proposal, with the specifics in `private/`
- Rollback: done (step 4)
- Approved by / when: owner, 2026-10-28, in chat ("Yes, close them"), Allow on each disable prompt; rollback approved in chat ("Yes, roll back") and on each prompt

## 2026-10-26: Disable rpcbind on the app VM
- Status: proposed
- Target: app VM, systemd `rpcbind.service` / `rpcbind.socket`
- Why: listening on `0.0.0.0:111` and `[::]:111`; NFSv4.1 (the only NFS use) doesn't need it
- Diff: `sudo systemctl disable --now rpcbind.socket rpcbind.service` and `sudo systemctl mask rpcbind`
- Rollback: `sudo systemctl unmask rpcbind && sudo systemctl enable --now rpcbind.socket`
- Verify: the NFS mount is still mounted and writable; `ss -tln` shows no :111
- Approved by / when: pending

## 2026-10-26: Turn UniFi MCP create/update policies off
- Status: applied 2026-10-26 via `scripts/change-window.sh close` (takes effect after `/reload-plugins`); read-only is now the default, and writes go through change windows (see [change-control.md](change-control.md))
- Target: Claude Code user settings, `pluginConfigs["unifi-network@unifi-plugins"]`
- Why: Phase 1 is read-only, but `policy_create` and `policy_update` are both `true`, so the MCP can create and modify objects (the confirm prompt is the only remaining guard).
- Diff: `policy_create: true -> false`, `policy_update: true -> false` (`policy_delete` is already off)
- Rollback: set them back to `true`, then `/reload-plugins`
- Approved by / when: owner, in chat, 2026-10-26
