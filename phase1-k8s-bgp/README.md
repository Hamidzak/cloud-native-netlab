# Phase 1 – Kubernetes + BGP

Connect a Kubernetes cluster to a routed data center network the way bare-metal clusters do it in production: every node speaks BGP to its top-of-rack (ToR) switch, advertises its pod CIDR and LoadBalancer IPs, and traffic is load-balanced across racks with ECMP.

## Why this matters

In the cloud, the provider makes Services and Pods reachable from outside the cluster. On bare metal and on-prem there is no cloud load balancer, so the cluster has to tell the physical network where things are. The common answer is BGP from the nodes to the fabric. This phase builds that pattern end to end.

## Topology

```
                    +-----------+
                    |  spine    |  AS 65000
                    +-----------+
                     /         \
             +--------+       +--------+
             |  tor1  |       |  tor2  |
             | AS65101|       | AS65102|
             +--------+       +--------+
              /      \          /      \
        worker1   worker2   worker3   control-plane
        (rack1, AS 65011)   (rack2, AS 65012)

   client (outside the cluster) ── spine
```

- **Fabric:** FRR containers in containerlab (spine, tor1, tor2), eBGP everywhere.
- **Cluster:** kind with 4 nodes, default CNI disabled, Cilium installed with the BGP Control Plane enabled.
- **Racks:** nodes are labelled `rack=rack1` / `rack=rack2`. All nodes in a rack share one private AS (AS-per-rack) and peer with their own ToR.
- **Client:** a plain Linux container behind the spine, used to test reachability from "outside".

All addresses and AS numbers are private lab values.

## IP plan

| Purpose | Range |
|---|---|
| Fabric point-to-point links | 10.0.0.0/24 (/31 per link) |
| Rack 1 node uplinks | 10.1.1.0/24 |
| Rack 2 node uplinks | 10.1.2.0/24 |
| Pod CIDRs (cluster pool) | 10.244.0.0/16 |
| LoadBalancer IP pool | 172.20.0.0/24 |
| Client network | 192.168.100.0/24 |

## Milestones

1. **Fabric up** – spine and ToRs running FRR, eBGP sessions established, client reachable from the ToRs.
2. **Cluster up** – kind cluster without a CNI, extra interfaces wired from each node to its ToR, Cilium installed with the BGP Control Plane enabled.
3. **BGP peering** – Cilium BGP cluster/peer/advertisement configuration selecting nodes by rack label. Sessions up on both sides (`cilium bgp peers`, `vtysh -c "show bgp summary"`).
4. **Pod reachability** – each node advertises its pod CIDR; the client can reach a pod IP directly through the fabric.
5. **LoadBalancer Services** – Cilium LB-IPAM pool, a `type: LoadBalancer` Service, its IP advertised over BGP and reachable from the client.
6. **ECMP across racks** – Service backends in both racks, multiple equal-cost paths visible on the spine, traffic spread across them.
7. **Failure testing** – take down a ToR or a node uplink, measure how long traffic takes to recover, and tune timers.
8. **Optional: MetalLB comparison** – the same LoadBalancer setup with MetalLB in BGP mode, and notes on the trade-offs.

## Things to understand (not just configure)

- Why eBGP with AS-per-rack instead of a full iBGP mesh between nodes.
- What Cilium advertises vs. what it installs: the Cilium BGP Control Plane advertises routes but does not program routes it receives into the node's routing table, which affects how pod-to-pod traffic is routed (tunnel vs. native routing).
- How ECMP hashing decides which path a flow takes, and what that means for long-lived connections during failover.
- What happens to in-flight connections when a backend node disappears.

## Repo layout (planned)

```
phase1-k8s-bgp/
  README.md            this file
  topology.clab.yml    containerlab topology (fabric + client + links to kind nodes)
  kind-config.yaml     kind cluster definition (no default CNI)
  cilium-values.yaml   Helm values for Cilium
  bgp/                 Cilium BGP and LB-IPAM resources
  frr/                 FRR configs for spine, tor1, tor2
  Makefile             up / down / test targets
  NOTES.md             troubleshooting log and design decisions
```

## Status

- [ ] 1. Fabric up
- [ ] 2. Cluster up
- [ ] 3. BGP peering
- [ ] 4. Pod reachability
- [ ] 5. LoadBalancer Services
- [ ] 6. ECMP across racks
- [ ] 7. Failure testing
- [ ] 8. MetalLB comparison (optional)
