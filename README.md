VPP 25.06 — PPPoE BNG with X710 DDP RSS Fix & PPPoE-over-VXLAN
================================================================

> **Branches:**
> - `v25.06-vyos-pppoe-rss` — VyOS patches + Intel i40e PPPoE RSS fix only
> - `pppoe-over-vxlan` — everything above **plus** PPPoE-over-VXLAN support,
>   LCP improvements, and VXLAN encap hardening

---

## What is this?

This is a fork of [FD.io VPP](https://fd.io/) `v25.06` purpose-built for
running a **PPPoE Broadband Network Gateway (BNG)**.  It contains three layers
of changes on top of upstream VPP:

| Layer | Commits | Purpose |
|-------|---------|---------|
| VPP v25.06 base | 14 376 | Upstream VPP release |
| VyOS patches | 24 | XFRM/IPsec, PPPoE session mgmt, LCP resync, policer, DET44 IPFIX, systemd notify, VyOS versioning |
| **Feature patches** | **8** | **X710 DDP RSS fix, PPPoE-over-VXLAN, LCP improvements, VXLAN encap hardening** |

This VPP build is intended to be used with
[**accel-ppp-ng**](https://github.com/accel-ppp/accel-ppp-ng) as the **PPPoE
control plane**.  accel-ppp-ng handles subscriber authentication (PAP/CHAP),
PPP negotiation (LCP/IPCP/IPv6CP), RADIUS accounting, IP address assignment,
and session lifecycle — while VPP handles the **data plane** at wire speed.

---

## Feature 1: Intel X710/E710 DDP PPPoE RSS Fix

### The Problem

When an Intel X710/E710 NIC has the "PPPoE and PPPoL2TPv2" Dynamic Device
Personalization (DDP) profile loaded, the firmware advertises new PCTYPEs for
PPPoE traffic:

| PCTYPE | Description |
|--------|-------------|
| 15 | PPPoE IPv4 |
| 16 | PPPoE IPv6 |
| 17 | PPPoE control |

However, the DPDK **i40e PMD does not map these PCTYPEs to RSS flow types**.
The result: **100% of PPPoE ingress traffic lands on RX queue 0 (worker 0)**,
regardless of how many workers are configured.

### The Fix

The RSS fix patch adds an opt-in per-device configuration option that programs
the PCTYPE-to-flow-type mapping **inside VPP's own DPDK instance** and adds
`RTE_ETH_RSS_PPPOE` to the RSS hash function.

1. **PCTYPE → flow-type remap** via `rte_pmd_i40e_flow_type_mapping_update()`:
   - `(1ULL << 15)` → flow type 4 (IPv4)
   - `(1ULL << 16)` → flow type 10 (IPv6)
   - `(1ULL << 17)` → flow type 14 (fragmented IPv4)

2. **RSS hash update** via `rte_eth_dev_rss_hash_update()`:
   - Adds `RTE_ETH_RSS_PPPOE` to the active RSS hash function

After the fix, PPPoE traffic is distributed across **all RX queues** based on
the **inner IPv4/IPv6 4-tuple** (src-ip, dst-ip, src-port, dst-port).

### Files modified

| File | Changes |
|------|---------|
| `src/plugins/dpdk/device/dpdk.h` | +6 — device flag, config field, DEFAULT/OFF/ON macros |
| `src/plugins/dpdk/device/init.c` | +38 — config parsing, default inheritance, `net_i40e` driver guard |
| `src/plugins/dpdk/device/common.c` | +76 — PCTYPE remap helper, RSS hash update helper, hook after `rte_eth_dev_configure()` |

All code is guarded by `#ifdef RTE_NET_I40E` so builds without the i40e PMD
compile cleanly.

### Configuration

Add `i40e-pppoe-rss-remap on` to your NIC's device stanza in
`/etc/vpp/startup.conf`:

```
dpdk {
  dev default {
    num-rx-queues 4
    num-tx-queues 4
  }

  dev 0000:01:00.0 {
    name eth2
    i40e-pppoe-rss-remap on
  }
}
```

The option can also be set in `dev default` to apply to all i40e NICs.
It is silently ignored for non-i40e drivers (with a warning logged).

> **Prerequisite:** The Intel PPPoE DDP profile must be loaded before VPP
> starts.  Use a systemd oneshot service ordered `Before=vpp.service` that
> runs `dpdk-testpmd` to load the DDP package onto the NIC firmware.

---

## Feature 2: PPPoE over VXLAN

This VPP build supports **PPPoE over VXLAN** — terminating PPPoE subscribers
on remote OLTs/DSLAMs connected via VXLAN tunnels, with all encapsulation
handled entirely within VPP's data plane at wire speed.

### Architecture

```
  Subscriber ← PPPoE → OLT/DSLAM ← VLAN → Remote Switch (Nexus)
                                              ↓ VXLAN
                                           VPP (BNG)
                                              ↓ TAP (LCP)
                                         accel-ppp-ng (CP)
```

- Each remote OLT VLAN is mapped to a dedicated VXLAN tunnel in VPP
- VPP creates a Linux Control Plane (LCP) TAP interface for each VXLAN tunnel
- accel-ppp-ng listens for PPPoE discovery on the TAP interfaces
- VPP's PPPoE plugin maps data-plane to control-plane interfaces:
  `create pppoe map dp vxlan_tunnel<N> cp tap<N>`
- PPPoE data traffic is forwarded through VPP's packet graph without leaving
  the data plane

### VPP changes for PPPoE over VXLAN

| Commit | Component | Purpose |
|--------|-----------|---------|
| `abfd78a61` | `pppoe/pppoe_decap.c`, `pppoe_cp_node.c` | Conditional buffer reset, L2 length propagation, EtherType validation for stacked midchain; L2-length-aware CP dispatch rewind |
| `8da65926e` | `vxlan/encap.c` | Fix tunnel lookup for stacked midchains — `adj_index[VLIB_TX]` fallback when `sw_if_index[VLIB_TX]` doesn't match a VXLAN tunnel |
| `9b7ecfd23` | `vxlan/encap.c` | Harden encap: 4-step safe DPO pre-validation (bounds + pool_is_free + sup_hw + cross-check), per-buffer drop split, `BAD_SW_IF_INDEX` error counter |
| `4ab24b3a9` | `vxlan/encap.c` | Fix x2 early-drop: replace `goto trace_x2` with `drop0`/`drop1` flags and labeled jumps so peer buffer in dual-loop never inherits stale state |

### Example VPP config

```
# Loopback as VTEP source
create loopback interface instance 0
set interface ip address loop0 172.16.16.24/32
set interface state loop0 up
lcp create loop0 host-if loop0

# Underlay
set interface ip address eth0 89.35.50.6/27
set interface state eth0 up
ip route add 172.16.16.5/32 via 89.35.50.1 eth0
ip route add 172.16.16.6/32 via 89.35.50.1 eth0

# VXLAN tunnel per remote VLAN (with deterministic TAP instance)
create vxlan tunnel src 172.16.16.24 dst 172.16.16.5 vni 11200 instance 1200
set interface state vxlan_tunnel1200 up
lcp create vxlan_tunnel1200 host-if vxlan1200 instance 1200
create pppoe map dp vxlan_tunnel1200 cp tap1200
```

accel-ppp.conf:

```ini
[pppoe]
interface=vxlan1200,vpp-cp=enable
```

### Notes

- **RSS limitation:** When PPPoE is encapsulated inside VXLAN, upstream
  switches (e.g. Cisco Nexus 9396PX) cannot parse past the VXLAN header and
  hash on L2 fields only.  This is a switch limitation, not a VPP issue.
  Subscribers across different VXLAN tunnels naturally distribute across
  workers.
- **Scale tested:** 128 VXLAN tunnels across 2 VTEPs (Cisco Nexus 9396PX switches).
- **Full design document:** The detailed feasibility study is maintained in the
  parent accel-ppp-ng repository at `patches/PPPOE-over-VXLAN-Feasibility-Study.md`.

---

## LCP Improvements

### Deterministic TAP instance numbering

The `lcp create` command now accepts an optional `instance <N>` parameter:

```
lcp create vxlan_tunnel1200 host-if vxlan1200 instance 1200
```

This creates `tap1200` in VPP (rather than an auto-assigned index starting
from 4096), enabling self-documenting PPPoE map commands:

```
create pppoe map dp vxlan_tunnel1200 cp tap1200
```

The feature is available via both CLI and the new `lcp_itf_pair_add_del_v4`
binary API message (with `tap_instance [default=0xffffffff]`).  The reply
includes the created `vif_index`.

Without `instance`, TAP numbers are auto-assigned (existing behavior,
fully backward compatible).

**Files modified:** `lcp_interface.h`, `lcp_interface.c`, `lcp_cli.c`,
`lcp_api.c`, `lcp_interface_sync.c`, `lcp.api`

### NULL namespace clib_c11_violation fix

When the LCP default namespace is not configured, `lcp_get_default_ns()`
returns `NULL`.  Several call sites passed this value directly to
`clib_strcmp()`, triggering **516 `clib_c11_violation` log entries per
second** (NULL pointer to string comparison).

Fixed by adding a NULL guard before the comparison in `lcp_interface.c`:

```c
const char *ns = lcp_get_default_ns ();
if (ns && ns[0])
  clib_strcmp (ns, ...);
```

---

## All Feature-Branch Commits

| # | Commit | Summary |
|---|--------|---------|
| 1 | `abfd78a61` | pppoe: enable PPPoE-over-VXLAN ingress path |
| 2 | `8da65926e` | vxlan/encap: fix tunnel lookup for stacked midchains |
| 3 | `9b7ecfd23` | vxlan/encap: harden PPPoE-over-VXLAN encapsulation path |
| 4 | `2475dc8cd` | linux-cp: add deterministic TAP instance numbering |
| 5 | `42a30470c` | docs: add PPPoE-over-VXLAN documentation to VPP README |
| 6 | `f6a5ff2ab` | linux-cp: fix clib_c11_violation when default namespace is NULL |
| 7 | `4ab24b3a9` | vxlan/encap: fix x2 early-drop stale state in tunnel resolution |
| 8 | `8f9af7602` | docs: fix broken cross-repo link in VPP README |

---

## Why the VyOS Patches?

Upstream VPP `v25.06` does **not** include automated PPPoE session management.
The VyOS project maintains a patch set that adds critical features required for
a production PPPoE BNG:

- **PPPoE session management** (patches 0013–0014) — VPP's built-in PPPoE plugin
  only provides basic encap/decap.  The VyOS patches add automated session
  creation/deletion driven by the control plane (accel-ppp-ng), as well as
  passthrough of IPv6 Neighbor Discovery and DHCPv6 packets so dual-stack
  subscribers work correctly.
- **Linux Control Plane (LCP) resync** (patches 0009–0010, 0012) — keeps VPP's
  FIB in sync with the Linux routing table, which is essential when accel-ppp-ng
  injects subscriber routes via the kernel.
- **XFRM/IPsec support** (patches 0001–0008, 0015–0017, 0019, 0023) — if your
  BNG also terminates IPsec tunnels (e.g. L2TP/IPsec), these patches add full
  XFRM netlink integration so VPP can offload IPsec from the kernel.
- **Policer features** (patch 0018) — per-subscriber rate limiting via the
  unicast/multicast arc, used to enforce subscriber bandwidth profiles.
- **DET44 IPFIX** (patch 0021) — if you use deterministic NAT44, this patch adds
  IPFIX logging for regulatory compliance.
- **Systemd notify** (patch 0022) — lets systemd know when VPP is fully ready,
  so dependent services (like accel-ppp-ng) start at the right time.
- **Build and version fixes** (patches 0011, 0020) — Debian 12 compatibility and
  VyOS-specific versioning.

### VyOS Patches (24 total)

| # | Patch | Area |
|---|-------|------|
| 0001–0008 | XFRM/IPsec netlink support | linux-cp |
| 0009–0010 | IP FIB resync with Linux state | linux-cp |
| 0011 | Debian 12 build compatibility | build |
| 0012 | Routing for prefixes with no paths | linux-cp |
| 0013 | PPPoE automated session management | pppoe |
| 0014 | PPPoE pass ND and DHCPv6 option | pppoe |
| 0015 | XFRM feature updates | linux-cp |
| 0016 | AEAD RFC4106 AES-GCM support | linux-cp |
| 0017 | XFRM netlink socket at config time | linux-cp |
| 0018 | Policer unicast/multicast arc features | policer |
| 0019 | AES-GCM-256 misidentification fix | linux-cp |
| 0020 | VyOS-specific versioning format | version |
| 0021 | DET44 IPFIX support | det44 |
| 0022 | Systemd notify support | vlib |
| 0023 | Skip SA ops for non-VPP interfaces | linux-cp |
| 0024 | IPv6 ICMP RA punt shortcut | ip6 |

---

## Quick Start

### Build

```bash
# For X710 RSS fix only:
git clone -b v25.06-vyos-pppoe-rss https://github.com/pr0c4/vpp-pppoe-rss.git vpp

# For X710 RSS fix + PPPoE-over-VXLAN + LCP improvements:
git clone -b pppoe-over-vxlan https://github.com/pr0c4/vpp-pppoe-rss.git vpp

cd vpp
VPP_EXCLUDED_PLUGINS=af_xdp make pkg-deb-debug
```

> `af_xdp` is excluded due to a pre-existing libbpf `-fPIC` linker issue.
> For a release build use `make pkg-deb` instead of `make pkg-deb-debug`.

### Install

```bash
sudo dpkg -r vpp vpp-plugin-dpdk vpp-plugin-core vpp-dbg vpp-dev 2>/dev/null
sudo dpkg -i build-root/vpp_*.deb \
             build-root/vpp-plugin-dpdk_*.deb \
             build-root/vpp-plugin-core_*.deb
sudo apt-get install -f -y
```

### Verify

```bash
# Check RSS fix
sudo journalctl -u vpp --no-pager | grep -i 'pppoe\|rss'
# Expected:
#   dpdk: [0] applied i40e PPPoE RSS remap
#   dpdk: [0] updated i40e RSS hash config: ...pppoe...

# Check per-worker traffic distribution
sudo vppctl show runtime | grep -E 'Thread|dpdk-input'

# Check VXLAN tunnels
sudo vppctl show vxlan tunnel

# Check LCP pairs (TAP instances)
sudo vppctl show lcp

# Check PPPoE sessions
sudo vppctl show pppoe session

# Check policers
sudo vppctl show policer
```

---

## Tested Configuration

| Component | Details |
|-----------|---------|
| NIC | Intel X710 10GbE (i40e), PCI 0000:01:00.0 |
| DDP Profile | E710 PPPoE and PPPoL2TPv2 v1.0.0.0 |
| CPU | 4 workers (cores 4–7), main on core 1 |
| OS | Debian 12 |
| Control Plane | [accel-ppp-ng](https://github.com/accel-ppp/accel-ppp-ng) |
| VXLAN | 128 tunnels, 2 VTEPs (Cisco Nexus 9396PX) |
| Test | iperf3 -P8, PPPoE direct + PPPoE-over-VXLAN |
| Result | Traffic distributed across all 4 workers |

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `af_xdp` linker error | Build with `VPP_EXCLUDED_PLUGINS=af_xdp` |
| VPP won't start via systemctl | Remove `interactive` from startup.conf |
| "Main heap allocation failure" | `sudo killall -9 vpp_main && sudo rm -f /dev/hugepages/vpp* /dev/shm/vpp*` |
| RSS remap not in logs | Verify NIC is i40e, confirm `i40e-pppoe-rss-remap on` in startup.conf |
| Traffic still on one worker | Confirm DDP profile is loaded, ensure multiple flows exist |
| `clib_c11_violation` spam | Upgrade to `pppoe-over-vxlan` branch (commit `f6a5ff2ab`) |
| VXLAN encap crash (SIGABRT) | Upgrade to `pppoe-over-vxlan` branch (commits `8da65926e` + `9b7ecfd23` + `4ab24b3a9`) |

---

## License

VPP is licensed under the Apache License 2.0. See [COPYING](COPYING) for
details. All patches and this README are provided under the same license.
