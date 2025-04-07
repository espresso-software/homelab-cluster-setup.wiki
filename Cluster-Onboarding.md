# Prereq
- Create DNS entry in Gateway for K8s VIP (do not rely on DNS pods)
# Firewall Rules
| Usage | Ports | Protocol | Source | Destination |
|-------|-------|----------|--------|-------------|
| Bastion SSH | 22 | TCP | Bastions | Nodes |
| Proxy | 80, 443 | TCP | *Any* | Proxy VIP |
| Pods | *Any* | *Any* | Pod CIDR | Nodes |
| Services | *Any* | *Any* | Service CIDR | Nodes |
| Kubernetes API | 6443, 16443 | TCP | Workers | Managers |
| Kubelet | 10250 | TCP | Nodes | Nodes |
| Calico BGP | 179 | TCP | Nodes | Nodes |
| Calico Typha | 5473 | TCP | Workers | Managers |
| Calico VXLAN | 4789 | UDP | Nodes | Nodes |
| Calico Wireguard | 51820, 51821 | UDP | Nodes | Nodes |
| MetalLB | 7946 | TCP/UDP | Nodes | Nodes |
| Traefik | 80, 443 | TCP | *Internal* | Traefik IP |


  