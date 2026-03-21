# VPP 25.06 PPPoE BNG Build Guide

Build VPP 25.06 with VyOS patches **and** the Intel i40e PPPoE RSS fix for
a production PPPoE BNG deployment on Intel X710/E710 NICs.

---

## Overview

| Component | Description |
|-----------|-------------|
| **VPP base** | `v25.06` (commit `1573e751c`) |
| **VyOS patches** | 24 patches — XFRM/IPsec, PPPoE session mgmt, LCP resync, policer, DET44 IPFIX, systemd notify, etc. |
| **RSS fix** | `0001-dpdk-i40e-add-opt-in-PPPoE-RSS-remap-for-Intel-DDP.patch` — enables PPPoE RSS on i40e NICs with Intel DDP |

### What the RSS patch does

When an Intel X710/E710 has the "PPPoE and PPPoL2TPv2" DDP profile loaded,
the firmware advertises PCTYPEs 15/16/17 for PPPoE traffic, but the DPDK
i40e PMD does not map them to RSS flow types.  All PPPoE traffic ends up on
a single RX queue (worker 0).

This patch adds an opt-in `i40e-pppoe-rss-remap` device option that:

1. Maps PCTYPEs 15→IPv4, 16→IPv6, 17→FRAG via `rte_pmd_i40e_flow_type_mapping_update()`
2. Adds `RTE_ETH_RSS_PPPOE` to the RSS hash function via `rte_eth_dev_rss_hash_update()`

Traffic is then distributed across all RX queues based on the **inner**
IPv4/IPv6 4-tuple (src-ip, dst-ip, src-port, dst-port).

### Files modified (3 files, +120 lines)

- `src/plugins/dpdk/device/dpdk.h` — device flag + config field
- `src/plugins/dpdk/device/init.c` — config parsing, default inheritance, driver guard
- `src/plugins/dpdk/device/common.c` — PCTYPE remap + RSS hash update helpers

---

## Prerequisites

```bash
# Build dependencies (Debian/Ubuntu)
sudo apt-get install -y build-essential git python3 python3-venv \
  cmake ninja-build pkg-config libnuma-dev libssl-dev

# Hugepages (at least 2 GB recommended)
echo 1024 | sudo tee /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages
```

---

## Step-by-step Build

### 1. Clone VPP 25.06

```bash
git clone https://gerrit.fd.io/r/vpp -b v25.06 vpp
cd vpp
```

Or if you already have the VPP source at a specific location:

```bash
cd /path/to/vpp
git checkout v25.06
```

### 2. Apply VyOS patches (24 patches)

The VyOS patches must be applied **first**, in order, using `git am`:

```bash
git am /path/to/patches/vyos-vpp-patches/patches/vpp/*.patch
```

Expected output:

```
Applying: linux-cp: add support for xfrm netlink notifcation
Applying: linux-cp: update code to support api proto changes
...
Applying: T7860: IPv6 ICMP RA punt shortcut (#36)
```

After applying, verify:

```bash
git log --oneline | head -25
# Should show 24 VyOS commits on top of v25.06
```

### 3. Apply the PPPoE RSS fix

```bash
git apply /path/to/patches/0001-dpdk-i40e-add-opt-in-PPPoE-RSS-remap-for-Intel-DDP.patch
```

Verify the patch applied:

```bash
git diff --stat
#  src/plugins/dpdk/device/common.c | 76 ++++++++++++++++++++++
#  src/plugins/dpdk/device/dpdk.h   |  6 ++
#  src/plugins/dpdk/device/init.c   | 38 +++++++++++
#  3 files changed, 120 insertions(+)
```

> **Note:** If you prefer to commit the RSS patch as well:
> ```bash
> git add -A && git commit -m "dpdk: i40e: add opt-in PPPoE RSS remap for Intel DDP"
> ```

### 4. Build VPP packages

```bash
# Exclude af_xdp plugin if you hit the libbpf -fPIC linker error
VPP_EXCLUDED_PLUGINS=af_xdp make pkg-deb-debug
```

For a release (non-debug) build:

```bash
VPP_EXCLUDED_PLUGINS=af_xdp make pkg-deb
```

Build output (`.deb` packages) will be in:

```
build-root/*.deb
```

### 5. Install VPP packages

```bash
# Remove old VPP first
sudo dpkg -r vpp vpp-plugin-dpdk vpp-plugin-core vpp-dbg vpp-dev vpp-ext-deps 2>/dev/null

# Install new packages
sudo dpkg -i build-root/vpp_*.deb \
             build-root/vpp-plugin-dpdk_*.deb \
             build-root/vpp-plugin-core_*.deb \
             build-root/vpp-dbg_*.deb \
             build-root/vpp-dev_*.deb

# Fix any missing dependencies
sudo apt-get install -f -y
```

---

## Configuration

### startup.conf

Add `i40e-pppoe-rss-remap on` to your NIC's device stanza:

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

The option can also be set in `dev default` to apply to **all** i40e NICs:

```
dpdk {
  dev default {
    num-rx-queues 4
    num-tx-queues 4
    i40e-pppoe-rss-remap on
  }
}
```

> The flag is silently ignored for non-i40e drivers, with a warning logged.

### Intel DDP profile

The Intel PPPoE DDP profile must be loaded **before** VPP starts.  Create a
systemd service that runs before `vpp.service`:

**/usr/local/bin/load-ddp-pppoe.sh:**

```bash
#!/bin/bash
# Load Intel PPPoE DDP profile on X710/E710
PCI="0000:01:00.0"
DDP="/lib/firmware/intel/ice/ddp/pppoe-pppol2tpv2.pkg"

# Bind to vfio-pci temporarily
dpdk-devbind -b vfio-pci $PCI

# Load the DDP profile via testpmd
dpdk-testpmd -a $PCI --file-prefix=ddp -- \
  --cmdline-file=/dev/stdin <<EOF
ddp add 0 $DDP
quit
EOF
```

**/etc/systemd/system/ddp-pppoe.service:**

```ini
[Unit]
Description=Load Intel PPPoE DDP Profile
Before=vpp.service

[Service]
Type=oneshot
ExecStart=/usr/local/bin/load-ddp-pppoe.sh
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable ddp-pppoe.service
```

---

## Verification

### 1. Check VPP logs for RSS remap

```bash
sudo journalctl -u vpp --no-pager | grep -i 'pppoe\|rss'
```

Expected:

```
dpdk: [0] applied i40e PPPoE RSS remap
dpdk: [0] updated i40e RSS hash config: ...pppoe...
```

### 2. Check device flags

```bash
sudo vppctl show hardware-interfaces eth2
```

Look for `i40e-pppoe-rss-remap` in the flags section.

### 3. Verify per-worker traffic distribution

```bash
sudo vppctl clear runtime
# ... generate traffic (iperf3 -P8 across PPPoE sessions) ...
sudo vppctl show runtime | grep -E 'Thread|dpdk-input'
```

You should see `dpdk-input` vectors on **all** worker threads, not just worker 0.

---

## Patch details

### VyOS patches (24 total, applied via `git am`)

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

### RSS fix patch

| File | Changes |
|------|---------|
| `dpdk.h` | +6 lines — `DPDK_DEVICE_FLAG_I40E_PPPOE_RSS_REMAP` flag (bit 2), `i40e_pppoe_rss_remap` config field, DEFAULT/OFF/ON macros |
| `init.c` | +38 lines — config parsing (`i40e-pppoe-rss-remap on/off`), default inheritance, `net_i40e` driver guard |
| `common.c` | +76 lines — `dpdk_i40e_apply_pppoe_rss_remap()` maps PCTYPEs `(1ULL<<15)`, `(1ULL<<16)`, `(1ULL<<17)` to flow types; `dpdk_i40e_update_rss_hash_conf()` adds `RTE_ETH_RSS_PPPOE` to RSS hash |

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `af_xdp` linker error (`libbpf.a` not built with `-fPIC`) | Build with `VPP_EXCLUDED_PLUGINS=af_xdp make pkg-deb-debug` |
| VPP won't start via `systemctl` | Make sure `interactive` is **not** in startup.conf |
| "Main heap allocation failure" | Kill stale VPP: `sudo killall -9 vpp_main`, clean hugepages: `sudo rm -f /dev/hugepages/vpp* /dev/shm/vpp*` |
| DDP not loaded | Check `sudo journalctl -u ddp-pppoe`, verify `dpdk-testpmd` path |
| RSS remap ignored (no log) | Verify NIC is i40e (`lspci -s 01:00.0 -v`), confirm `i40e-pppoe-rss-remap on` in startup.conf |
| Traffic still on one worker | Confirm DDP profile is loaded (`show hardware eth2` should show DDP), check you have >1 flow (need different IP tuples to hash differently) |

---

## Quick reference — full build from scratch

```bash
# 1. Clone
git clone https://gerrit.fd.io/r/vpp -b v25.06 vpp && cd vpp

# 2. Apply VyOS patches
git am /path/to/vyos-vpp-patches/patches/vpp/*.patch

# 3. Apply RSS fix
git apply /path/to/patches/0001-dpdk-i40e-add-opt-in-PPPoE-RSS-remap-for-Intel-DDP.patch

# 4. Build
VPP_EXCLUDED_PLUGINS=af_xdp make pkg-deb-debug

# 5. Install
sudo dpkg -i build-root/vpp_*.deb build-root/vpp-plugin-{dpdk,core}_*.deb

# 6. Configure startup.conf (add i40e-pppoe-rss-remap on)
# 7. sudo systemctl restart vpp
# 8. Verify: sudo vppctl show runtime | grep dpdk-input
```
