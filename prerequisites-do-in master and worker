# Kubernetes Prerequisites – Master & Worker Nodes

**Run all commands on BOTH Master and Worker nodes.**

## 1. Update Ubuntu

```bash
sudo apt update
sudo apt upgrade -y
```

## 2. Disable Swap

```bash
sudo swapoff -a
sudo nano /etc/fstab
```

Comment out the swap entry by adding `#` at the beginning.

Verify:

```bash
free -h
```

## 3. Load Kernel Modules

Create the configuration file:

```bash
sudo tee /etc/modules-load.d/k8s.conf <<EOF
overlay
br_netfilter
EOF
```

Load the modules:

```bash
sudo modprobe overlay
sudo modprobe br_netfilter
```

Verify:

```bash
lsmod | grep overlay
lsmod | grep br_netfilter
```

## 4. Configure Network Parameters

Create the sysctl configuration file:

```bash
sudo tee /etc/sysctl.d/k8s.conf <<EOF
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
```

Apply configuration:

```bash
sudo sysctl --system
```

Verify:

```bash
sysctl net.bridge.bridge-nf-call-iptables
sysctl net.bridge.bridge-nf-call-ip6tables
sysctl net.ipv4.ip_forward
```

## 5. Final Verification

```bash
free -h

lsmod | grep -E 'overlay|br_netfilter'

sysctl net.bridge.bridge-nf-call-iptables
sysctl net.bridge.bridge-nf-call-ip6tables
sysctl net.ipv4.ip_forward
```

---

**Next Step:** Install and configure containerd on both Master and Worker nodes.
