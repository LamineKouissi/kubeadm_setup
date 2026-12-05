# kubeadm_setup

Shell scripts that prepare a Linux host for Kubernetes and start a single control-plane node with `kubeadm`, with swap left on.

They follow the manual steps in the official guides for [container runtimes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/) and [installing kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/), one script per step, so each step can be read and rerun on its own.

## What you need

- An RPM-based distribution with `yum` and SELinux (for example Rocky Linux, AlmaLinux, CentOS Stream or Fedora). The package step does not work on Debian or Ubuntu.
- An `x86_64` host. Two of the scripts download `amd64` archives only.
- `curl`, `wget` and `tar`, and root access.

## Steps

Run the scripts in this order.

| Step | Script | What it does | Needs root |
| --- | --- | --- | --- |
| 1 | `install_containerd.sh` | Downloads the latest containerd release, checks its SHA-256 sum and unpacks it into `/usr/local` | uses `sudo` itself |
| 2 | `setup_containerd_unit.sh` | Installs the containerd systemd unit, then enables and starts the service | yes |
| 3 | `install_runc.sh` | Installs the latest runc binary into `/usr/local/sbin` (amd64, arm64 or arm) | yes |
| 4 | `install_cni_plugins.sh` | Downloads the latest CNI plugins, checks their SHA-256 sum and unpacks them into `/opt/cni/bin` | uses `sudo` itself |
| 5 | `install_kubeadm_kubectl_kubelet.sh` | Sets SELinux to permissive, adds the Kubernetes v1.31 package repository, installs `kubelet`, `kubeadm` and `kubectl`, and enables the kubelet | yes |
| 6 | `swapOn_kubeadm_init.sh` | Runs `kubeadm init` with `swapOnKubeletConfig.yaml` | yes |

```sh
./install_containerd.sh
sudo ./setup_containerd_unit.sh
sudo ./install_runc.sh
./install_cni_plugins.sh
sudo ./install_kubeadm_kubectl_kubelet.sh
# edit swapOnKubeletConfig.yaml first, see below
sudo ./swapOn_kubeadm_init.sh
```

## Edit the kubeadm configuration first

`swapOnKubeletConfig.yaml` started as the output of `kubeadm config print init-defaults`, so it still holds placeholder values. Change these before step 6:

| Field | Value in the file | Change it to |
| --- | --- | --- |
| `localAPIEndpoint.advertiseAddress` | `1.2.3.4` | The address of this host that other nodes can reach |
| `bootstrapTokens[0].token` | `abcdef.0123456789abcdef` | A token of your own (`kubeadm token generate`), or delete the entry to let kubeadm create one |
| `nodeRegistration.name` | `node` | The host name of this node |
| `kubernetesVersion` | `1.31.0` | The version that step 5 installed (`kubeadm version`) |

## Running with swap on

By default the kubelet refuses to start on a host that has swap enabled.
The kubelet section of `swapOnKubeletConfig.yaml` changes that with two settings:

```yaml
failSwapOn: false
memorySwap:
  swapBehavior: LimitedSwap
```

`failSwapOn: false` lets the kubelet start.
`LimitedSwap` lets Burstable pods use a share of the host's swap in proportion to their memory request; other pods do not use swap.
It needs cgroup v2. See [swap memory management](https://kubernetes.io/docs/concepts/architecture/nodes/#swap-memory) in the Kubernetes documentation.

## What the scripts do not do

- They do not load the kernel modules or set the `sysctl` values that pod networking needs, such as `net.ipv4.ip_forward`.
- They do not write `/etc/containerd/config.toml`. The kubelet configuration here uses the `systemd` cgroup driver, so containerd should be set to the same driver.
- They do not install a pod network add-on. The node stays `NotReady` until you install one.
- They do not open firewall ports.
- The runc download is not checked against a checksum.
- Every script installs the latest upstream release at the time it runs, except Kubernetes itself, which is pinned to the v1.31 repository.

## License

[GPL-2.0](LICENSE)
