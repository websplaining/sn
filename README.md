# Session Node

One-command setup for a single Session service node on a VPS.

```bash
curl -sL https://sessionaiagent.com/sn/setup.sh | bash
```

Landing page: <https://sessionaiagent.com/sn/>

## Requirements

- Ubuntu 22.04+ (latest LTS recommended) or Debian 11+
- 1 vCPU, 4 GB RAM
- ~20 GB SSD (the pruned chain is about 1.5 GB today)
- 100 Mbps or faster
- Root access on a fresh VPS

## What it does

1. Updates the OS and opens the node ports in `ufw`
   (22020 tcp+udp, 22021/tcp, 22022/tcp, 22025/tcp, 1090/udp, 1190/udp)
2. Adds the official Session apt repository (`deb.session.foundation`)
3. Auto-detects your public IPv4
4. Configures Arbitrum One RPC providers: dRPC primary, plus 1RPC and Alchemy backups
5. Installs `session-service-node` (oxend, storage server, Lokinet router, Session router)
6. Downloads the pruned blockchain and waits for sync
7. Shows node status and component pings
8. Lets you add more backup RPC providers before registering
9. Asks for your operator ETH address and runs `oxend register`

## RPC providers

The installer uses `https://arbitrum.drpc.org` as the primary Arbitrum One RPC,
with `https://public.1rpc.io/arb` and
`https://arb-mainnet.g.alchemy.com/public` as backups. It probes each endpoint
and warns if one cannot serve log queries.

Public endpoints often rate-limit Arbitrum `eth_getLogs` requests (which is what
`oxend` uses to track staking events). If you see recurring `L2` or
`eth_getLogs` warnings, add a provider you trust:

```bash
nano /etc/oxen/oxen.conf      # one l2-provider=https://... line per provider
systemctl restart oxen-node
```

A tested public backup is `https://arb1.arbitrum.io/rpc`. For production, your
own Alchemy/Infura/QuickNode URL is the most reliable option.

## After setup

Finish on the staking portal: <https://stake.getsession.org/> ->
*Your Prepared Registrations* -> stake.

- 25,000 SESH (single contributor) or 6,250 SESH (multicontributor)
- plus a small amount of ETH on Arbitrum One for gas
- the node appears on the network in about 9-12 minutes

Back up your keys (keep them secret):

```bash
oxen-sn-keys show /var/lib/oxen/key_ed25519
oxen-sn-keys show /var/lib/oxen/key_bls
```

## Dry run

```bash
SN_DRY_RUN=1 bash setup.sh
```

Detects your environment and prints the planned steps without changing anything.

## Running more than one node

See [multi-sn](https://github.com/websplaining/multi-sn) or
<https://sessionaiagent.com/multi-sn/>. It checks your hardware and caps the node
count to what the VPS can safely run.
