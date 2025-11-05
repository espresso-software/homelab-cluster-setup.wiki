# Prereq
- Create DNS entry in Gateway for K8s VIP (do not rely on DNS pods)

# Adding a Node
1. Create a host var file with the standard naming format `<cluster>-<role><##><type>.yml`
> *cluster*: the cluster name
>
> *role*: `mgr` or `wkr`
>
> *##*: the node number (start with `01`)
>
> *type*: indicate the node type, `vl` - virtual linux, `pl` - physical linux, `vw` - virtual windows, `pw` - physical windows
2. Add the host entry to the proper cluster in the `inventory/hosts.yml` file
3. Merge the changes to `main`
4. Run [deploy cluster nodes](https://github.com/espresso-software/homelab-cluster-setup/actions/workflows/deploy-nodes.yml) for the node's cluster
5. Run [deploy cluster middleware](https://github.com/espresso-software/homelab-cluster-setup/actions/workflows/deploy-middleware.yml) for the node's cluster
> **NOTE** Steps 4 and 5 will happen automatically if this is the test cluster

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

  