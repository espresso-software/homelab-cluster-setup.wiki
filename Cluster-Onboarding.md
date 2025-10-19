# Prereq
- Create DNS entry in Gateway for K8s VIP (do not rely on DNS pods)
# Firewall Rules
| Usage | Ports | Protocol | Source | Destination |
|-------|-------|----------|--------|-------------|
| Pods | *Any* | *Any* | Pods| Nodes |
| Services | *Any* | *Any* | Services | Nodes |
| Kubernetes API | 6443, 16443 | TCP | Workers | Managers |
| Kubelet | 10250 | TCP | Nodes | Nodes |
| Cilium etcd access | 2379, 2380 | TCP | Workers | Managers |
| Cilium VXLAN | 8472 | UDP | Nodes | Nodes |
| Cilium healthcheck | 4240 | TCP | Nodes | Nodes |
| Cilium healthcheck |  | ICMP 0 | Nodes | Nodes |
| Cilium healthcheck |  | ICMP 8 | Nodes | Nodes |
| Cilium Wireguard | 51820, 51821 | UDP | Nodes | Nodes |
| MetalLB | 7946 | TCP/UDP | Nodes | Nodes |
| Traefik | 80, 443 | TCP | *Internal* | Traefik IP |


  