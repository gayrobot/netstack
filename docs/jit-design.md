# Just-in-time access for the agent: design

**Status:** adopted as the target by the owner, 2026-12-22, in the plan-approval form below. **Not built.** Until the cutover (backlog W6), [change-control.md](change-control.md) is in force unchanged: write connections off by default, one approval per call, the restore-point gate. Nothing here loosens a control before then.

## Goal

The agent does more and more of the network work on its own, and it can do that safely because:

1. it holds **no standing write access** to any device,
2. write access is **granted per change, scoped and self-expiring**, by something the agent can't control, and
3. every grant and every call is **logged**, so autonomy can grow on evidence rather than trust.

## Where we are

| Today | Limitation |
|---|---|
| `change-window.sh` flips MCP policy flags in a settings file | Same machine as the agent, same credentials; the agent could edit the file |
| Approval happens in chat, and `open` requires a matching `changes.md` entry | Every change needs a human, even trivial ones |
| Restore-point gate before any window | Good as it is; becomes a broker policy |
| Client-side deny rules (proposed for the NAS MCP) | Only cover one client; the agent can go around them with a shell |
| Agent accounts with admin roles (NAS) or unknown roles (gateway) | The real boundary is missing |

## Target design: approve the plan, not the call

The agent submits its intent and the configuration it wants. A separate broker turns that into an exact plan, renders it and hashes it. Policy decides the tier from what the plan changes. The owner's approval binds to the plan's hash. The broker applies that plan and nothing else, and undoes it if the change cuts off the read path.

```
intent +    ──► broker:    ──► policy reads the diff ─┬─► tier 1: auto (earned per action) ─┐
config          plan, hash     types, deletes,        ├─► tier 2: owner, by phone,          ├─► broker applies
(agent)         and diff       management path,       │   signs the hash                    │   that hash only
                               fresh restore point    └─► tier 3: refused                                      │
                                                                                                               ▼
                                                           observer verifies  ◄── commit-confirmed: read path dead
                                                           the change landed      after N minutes → restore
```

An optional reviewer model, with no tools, can flag a plan whose diff doesn't match its stated intent. It advises; it never approves.

For the gateway, plans come from the community Terraform provider for UniFi (`ubiquiti-community/unifi`), if it passes vetting (backlog W1).

### What changes from today

| Today | Target |
|---|---|
| One click per write call | One approval per plan |
| `write-gate` | The broker |
| `changes.md` entry with a prose diff | `changes.md` entry with the intent and the plan's hash, both the plan and the hash made by the broker |
| Restore-point gate in `change-window.sh` | A policy rule |
| Tier 1 needs a click | Tier 1 is automatic for an action once it has a track record. The list starts empty |

### Requirements the build has to meet

Found while writing this up. Each one has to be answered before cutover.

1. **The broker computes the hash and renders the diff.** If the agent supplies the rendering, the owner can approve one thing and the broker can apply another.
2. **The agent never reads state or plan files.** Both can hold Wi-Fi passphrases and VPN keys. The simplest way to meet this is for the agent to submit configuration and the broker to run the plan. That moves one step from the first sketch, where the agent ran it.
3. **Submitted configuration can't run code.** Terraform can execute programs through provisioners, external data sources and extra providers. Policy allows a fixed list of resource types from one pinned provider and refuses everything else.
4. **An approval expires,** and is void if the gateway changed after the plan was made.
5. **The undo has to work without the path the change broke.** The broker needs a route to the gateway that the plan can't touch, and the undo is tested by breaking something on purpose (W5). Whether it's a reverse plan or a backup restore is open.
6. **No agent has a shell on the broker,** or control of the machine it runs on.
7. **State is encrypted and never in this repo.**

### Limits

- **Gateway only, at first.** NAS writes, restarting a device and anything else without a plan stay on the write connections with one approval per call. (Assumption: the owner hasn't answered this one yet; it's the safe default.)
- **The broker holds a full admin credential.** UniFi has no scoped or expiring accounts, so the broker is tier 3 and its host matters more than its code.
- **A tapped push notification isn't strong authentication.** The approval has to be a passkey or Face ID signature over the hash.

### Provider coverage (documentation read 2026-12-22, version 0.70.2; nothing installed or run)

Checked against the last real tier 2 change, backlog B2 step 1:

| Needed | Covered |
|---|---|
| Networks, zones, zone policies with schedules | yes |
| Policy order | read-only; new policies are appended, so order follows creation |
| mDNS scope, IPS network list | yes, and today's MCP can't set either |
| Moving one client to another network (Virtual Network Override) | yes, and today's MCP can't; it's what B8 needs |
| Network 11 | supported since 0.70.0 (2026-12-03); the release notes say a changed mDNS selection wasn't tested on a hardware gateway |

Open upstream issues that touch the same settings: DHCP DNS lost when a network is created (814), IPS updates failing (724). Both fail on writes, so they're tested on a throwaway controller (W1), never on the live gateway.

### Where the broker can run

**An existing machine, not a new device** (owner, 2026-12-22). None meets requirement 6 as it stands, so the agent's access comes off whichever is used:

| Machine | Problem |
|---|---|
| Admin laptop | the agent runs here |
| VM host, and both VMs on it | Claude Code is installed on the host, which controls the VMs |
| NAS | the agent's write connection is an administrator, containers included |

**Decided: a new VM on the VM host, used for nothing else** (owner, 2026-12-22). Nothing is set up yet. It costs the least access to remove, and it keeps the gateway credential off the NAS, which holds the backups and is the most valuable target. Before the broker goes there:

- Claude Code comes off the VM host, along with any credential it holds. The observer's collector for that host ([spec.md](spec.md)) still works: the agent writes the script in this repo and the owner installs it
- No agent keeps a login to the host or the VM: SSH, Screen Sharing or file sharing. The owner checks this by hand
- The app VM isn't reused, because the agent has an inventory account there

What this gives up against a separate device: the broker shares hardware with the containers, and it's down whenever the VM host is. Its route to the gateway is the main LAN, so requirement 5 still needs an answer.

## Earlier design: per-call grants

Kept for its components, tiers and reasoning. For the gateway, the plan's hash replaces the grant below; "proxy, not vending" still holds, because the credential never leaves the broker.

```
agent ──► grant request {change: <changes.md title>, target, tools, args, ttl}
              │
              ▼
          approver ── policy engine for tier 1 · human for tier 2 · refuse for tier 3
              │  grant {id, tools, arg constraints, expires_at}
              ▼
          MCP proxy / broker   (separate host; the only holder of device admin credentials)
              │  every call: match an active grant → forward + log, else refuse + log
              ▼
          gateway / NAS   (agent's own accounts: read-only)
```

### Components

- **Read accounts:** View Only on the gateway and non-admin on the NAS, used for all standing access. Permanent.
- **Broker:** a small service on a host the agent has no shell on. It holds write credentials and a grant table, enforces TTLs with its own clock, and refuses anything not covered by a grant. It works as an MCP proxy, so any agent client goes through it.
- **Approver:** starts as you in chat (the broker sends a request and you approve). Moves to policy-as-code for tier 1.
- **Policies:** preconditions for a grant, such as a fresh restore point, a `changes.md` entry, the target being inside the allowed category, and no other grant already open on the same object.
- **Audit:** grant requested, granted, used and expired, each with the change title, in an append-only log on the broker, cross-checked against device logs.
- **Break glass:** your own admin accounts, used by hand and never given to the agent.

### Risk tiers

| Tier | Examples | Approval | Grant |
|---|---|---|---|
| 0 | inventory, health, drift detection | none (standing read) | – |
| 1 | toggle a port forward, rename a client, DHCP reservation | **policy** (fresh restore point + logged entry) | minutes, single object |
| 2 | firewall policy, VLAN, WAN, VPN, NAS share permissions | human | short, single change |
| 3 | create or alter admins, authentication, backups, snapshots, the broker itself | **never through the agent** | – |

Actions move from tier 2 to tier 1 only when the log shows a track record for that action: N successful changes, zero rollbacks.

### Credential vending vs. proxy

- **Vending:** the broker enables a scoped write account on the device and hands the agent a short-lived credential. Simpler to build, but the credential reaches the agent's machine, and UniFi has no native account expiry.
- **Proxy (chosen):** credentials never leave the broker. Revoking access is just a grant expiring. It also gives per-call logging and argument checks for free.

## When to build each piece

Build controls when the automation that needs them exists. Until then, cheap stopgaps are enough.

| Piece | Build when | Stopgap until then |
|---|---|---|
| Read-only agent accounts | **now**; the risk exists today | – |
| Client deny rules for ungated write tools | **now**; ten minutes | – |
| Broker | **pulled forward by the owner, 2026-12-22** (backlog phase W). The old trigger, the agent writing on a schedule, wasn't met | today's write connections + chat approval |
| Policy engine | **pulled forward with the broker** (backlog W3) | the tiers in change-control.md, applied by hand |
| Tier 1 auto-approval | there's a log of repeated, boring tier 2 changes worth automating | chat approval |
| Server-side denylist CI | other people contribute | local hooks + push protection |

## Mapping from today's pieces

- `changes.md` entries become grant requests.
- `change-window.sh open` checks (title exists, restore point) become broker policies.
- `change-windows.log` becomes the broker's audit log.
- MCP policy flags stay as defense in depth inside the servers.
- Deny rules get removed once the proxy is the only route.

## Couldn't verify

- That the provider works against this gateway. Coverage comes from its documentation; nothing was run
- Whether a View Only account is enough to plan, or planning needs the admin credential too
- Whether UniFi offers any commit-confirm of its own. None is assumed
- What access the agent has to the VMs from the VM host today, what credential the Claude Code install there holds, and whether the host has room for another VM
