# Prereq
- Create DNS entry in Gateway for K8s VIP (do not rely on DNS pods)
# Firewall Rules
| Usage | Ports | Protocol | Source | Destination |
|-------|-------|----------|--------|-------------|
| Bastion SSH | 22 | TCP | Bastions | Nodes |
| Proxy (HTTP) | 80 | TCP | *Any* | Proxy VIP |
| Proxy (HTTPS) | 443 | TCP | *Any* | Proxy VIP |
| Pods | *Any* | *Any* | Pod CIDR | Nodes |
| Services | *Any* | *Any* | Service CIDR | Nodes |
| Kubernetes API (VIP) | 6443 | TCP | Workers | Managers |
| Kubernetes API (Nodes) | 16443 | TCP | Workers | Managers |
| Kubelet | 10250 | TCP | Nodes | Nodes |
| Calico BGP | 179 | TCP | Nodes | Nodes |
| Calico Typha | 5473 | TCP | Workers | Managers |
| Calico VXLAN | 4789 | UDP | Nodes | Nodes |
| Calico Wireguard (IPv4) | 51820 | UDP | Nodes | Nodes |
| Calico Wireguard (IPv6) | 51820 | UDP | Nodes | Nodes |
| MetalLB | 7946 | TCP/UDP | Nodes | Nodes |

  