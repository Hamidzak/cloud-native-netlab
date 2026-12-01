# Cloud-Native Network Lab

A hands-on lab combining data center networking with Kubernetes:

1. **Kubernetes + BGP** – Cilium BGP peering with top-of-rack switches (AS-per-rack, ECMP, LoadBalancer IPs)
2. **Network as code** – NetBox as source of truth, Python/Jinja2 config generation, GitLab CI validation and deployment
3. **EVPN-VXLAN fabric** – leaf-spine underlay/overlay, with Kubernetes nodes attached
4. **Tooling in Go** – a Prometheus exporter for BGP session health

Built with containerlab, FRR, kind and Cilium. Each phase has its own folder and write-up.
