# Kubernetes Container Runtime (`containerd`) Installation & Documentation Navigation Guide

This guide documents everything completed so far for setting up **containerd** (the container runtime) using the official **Kubernetes** and **containerd** documentation.

> **Important Note on Worker vs. Master VMs:**
> Every node in a Kubernetes cluster (both **Worker** and **Master / Control Plane** nodes) runs pods and requires the exact same container runtime setup.
> * **Worker Node (`k8s-worker1`):** Completed up through `containerd` systemd cgroup configuration.
> * **Master Node (`k8s-master`):** Repeat the exact same runtime setup steps below (plus the `sysctl` prerequisites) before installing `kubeadm`.

---

## Part 1: Worker Node (`k8s-worker1`) — Completed Steps & Doc Navigation

### Step 1: Navigate to Container Runtimes in Kubernetes Docs
1. **Where to go in the docs:**
   * Open the official Kubernetes documentation (`kubernetes.io/docs/home/`).
   * In the top bar, click **Documentation**.
   * In the left-hand sidebar, navigate to:
     **Getting started** -> **Production environment** -> **Container Runtimes**
2. **How to use this page:**
   * Scroll down past the prerequisites to the **containerd** section.
   * **Middle-click** (open in a new tab) the blue link **"getting started with containerd"** so you keep your Kubernetes tab open for later.

---

### Step 2: Install `containerd` Binary (from `containerd` GitHub Docs)
1. **Where to go in the docs:**
   * On the opened `containerd` Getting Started page (`containerd/docs/getting-started.md`), look at **Option 1: From the official binaries** -> **Step 1: Installing containerd**.
   * **Middle-click** the link `https://github.com/containerd/containerd/releases`.
2. **How to get the download link from GitHub:**
   * Find the release tagged **Latest** (e.g., `v2.4.2`).
   * Scroll down to the **Assets** section (click to expand if collapsed).
   * Find `containerd-<VERSION>-linux-amd64.tar.gz` (ignore `.sha256sum` or `cri-containerd-*` files).
   * **Right-click** the blue filename -> **Copy link address** (do not left-click, or it will download to your Windows host instead of your VM).
3. **Commands run on `k8s-worker1`:**
   ```bash
   # Download the archive using your copied GitHub link
   wget https://github.com/containerd/containerd/releases/download/v2.4.2/containerd-2.4.2-linux-amd64.tar.gz

   # Extract into /usr/local (as shown in Step 1 of the doc, with sudo)
   sudo tar Cxzvf /usr/local containerd-2.4.2-linux-amd64.tar.gz
   ```

---

### Step 3: Set Up `containerd` as a `systemd` Service
1. **Where to go in the docs:**
   * Scroll down just below the `tar` command in **Step 1** to the **`systemd`** sub-section.
   * The doc instructs: *"download the `containerd.service` unit file from `https://raw.githubusercontent.com/containerd/containerd/main/containerd.service` into `/usr/local/lib/systemd/system/containerd.service`, and run the following commands:"*
2. **How to translate this sentence into commands:**
   * Create the target directory `/usr/local/lib/systemd/system` first using `mkdir -p`.
   * Use `wget -O <full-file-path> <URL>` (capital `-O` specifies the exact output file path, including `/containerd.service` at the end).
   * Run the `systemctl` commands shown in the doc's code block below that sentence.
3. **Commands run on `k8s-worker1`:**
   ```bash
   sudo mkdir -p /usr/local/lib/systemd/system
   sudo wget -O /usr/local/lib/systemd/system/containerd.service https://raw.githubusercontent.com/containerd/containerd/main/containerd.service
   sudo systemctl daemon-reload
   sudo systemctl enable --now containerd
   ```

---

### Step 4: Install `runc` (Low-Level Container Runtime)
1. **Where to go in the docs:**
   * Scroll down on `getting-started.md` to **Step 2: Installing runc**.
   * **Middle-click** `https://github.com/opencontainers/runc/releases`.
2. **How to get the download link from GitHub:**
   * Scroll past any pre-releases (`-rc`) to the release marked **Latest** (e.g., `v1.5.3`).
   * Under **Assets**, find `runc.amd64` (match the `runc.<ARCH>` naming shown in the doc's `install` command; do not pick `runc-1.5.3.tar.xz` source code).
   * **Right-click** `runc.amd64` -> **Copy link address**.
3. **Commands run on `k8s-worker1`:**
   ```bash
   wget https://github.com/opencontainers/runc/releases/download/v1.5.3/runc.amd64
   sudo install -m 755 runc.amd64 /usr/local/sbin/runc

   # Verify installation
   runc --version
   ```

---

### Step 5: Install Base CNI Plugins (Local Pod Network Wiring)
* **Why we install this:** `containerd` has no built-in networking. These low-level binaries (`bridge`, `loopback`, `host-local`, `portmap`) allow `containerd` to create virtual Ethernet cables and assign local IPs to pods on a single VM. *(Note: This is **not** Calico/Flannel—cluster-wide CNI add-ons are installed later after `kubeadm init`.)*
1. **Where to go in the docs:**
   * Scroll down on `getting-started.md` to **Step 3: Installing CNI plugins**.
   * **Middle-click** `https://github.com/containernetworking/plugins/releases`.
2. **How to get the download link from GitHub:**
   * Under the **Latest** release (e.g., `v1.10.0`), expand **Assets**.
   * Find `cni-plugins-linux-amd64-v1.10.0.tgz` (matching `cni-plugins-<OS>-<ARCH>-<VERSION>.tgz` in the doc).
   * **Right-click** the `.tgz` link -> **Copy link address**.
3. **Commands run on `k8s-worker1`:**
   ```bash
   wget https://github.com/containernetworking/plugins/releases/download/v1.10.0/cni-plugins-linux-amd64-v1.10.0.tgz
   sudo mkdir -p /opt/cni/bin
   sudo tar Cxzvf /opt/cni/bin cni-plugins-linux-amd64-v1.10.0.tgz
   ```

---

### Step 6: Configure `systemd` Cgroup Driver (Back in Kubernetes Docs)
* **Why we configure this:** Both `kubelet` and `containerd` must use the same `systemd` cgroup driver to manage container CPU/memory limits cleanly without conflicts.
1. **Where to go in the docs:**
   * Switch back to your **Kubernetes -> Container Runtimes** tab.
   * Under **containerd**, look at **Configuring the systemd cgroup driver** and scroll to **Containerd versions 2.x:**.
2. **Commands & `vim` edits run on `k8s-worker1`:**
   ```bash
   # Generate the default containerd config file
   sudo mkdir -p /etc/containerd
   containerd config default | sudo tee /etc/containerd/config.toml > /dev/null

   # Open config.toml in vim
   sudo vim /etc/containerd/config.toml
   ```
   **Inside `vim`:**
   1. Press `Esc`, type `/SystemdCgroup`, and press `Enter` to jump to `[plugins.'io.containerd.cri.v1.runtime'.containerd.runtimes.runc.options]`.
   2. Move the cursor to `false`, press `i` (Insert mode), and change `SystemdCgroup = false` to `SystemdCgroup = true`.
   3. Press `Esc`, type `:wq`, and press `Enter` to save and exit.

   ```bash
   # Restart and verify containerd
   sudo systemctl restart containerd
   sudo systemctl status containerd --no-pager
   ```

---

### Step 7: Remaining Prerequisite on `k8s-worker1` (Before `kubeadm`)
1. **Where to go in the docs:**
   * Scroll to the top of the **Kubernetes -> Container Runtimes** page (or click **Enable IPv4 packet forwarding** in the right-hand outline).
2. **Commands to run on `k8s-worker1`:**
   ```bash
   cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
   overlay
   br_netfilter
   EOF

   sudo modprobe overlay
   sudo modprobe br_netfilter

   cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
   net.bridge.bridge-nf-call-iptables  = 1
   net.bridge.bridge-nf-call-ip6tables = 1
   net.ipv4.ip_forward                 = 1
   EOF

   sudo sysctl --system
   ```

---
---

## Part 2: Master Node (`k8s-master`) — Exact Setup Checklist

Your **Master Node** needs the **exact same container runtime and kernel networking setup** as `k8s-worker1` before you move on to the **Installing kubeadm** page in the Kubernetes docs.

### 1. Where to look in the docs
* **Kernel & IPv4 forwarding:** `kubernetes.io` -> **Container Runtimes** -> Top section (*Install and configure prerequisites*).
* **Binaries (`containerd`, `runc`, CNI plugins):** `containerd` GitHub `getting-started.md` -> **Option 1** (Steps 1, 2, and 3).
* **Cgroup driver:** `kubernetes.io` -> **Container Runtimes** -> *Configuring the systemd cgroup driver* -> *Containerd versions 2.x*.

### 2. Full Command Sequence for Master Node (`k8s-master`)

```bash
# --- 1. Kernel Modules & IPv4 Forwarding (Kubernetes Docs: Top of Container Runtimes) ---
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sudo sysctl --system

# --- 2. Download & Extract containerd (containerd Docs: Step 1) ---
wget https://github.com/containerd/containerd/releases/download/v2.4.2/containerd-2.4.2-linux-amd64.tar.gz
sudo tar Cxzvf /usr/local containerd-2.4.2-linux-amd64.tar.gz

# --- 3. Configure systemd Service for containerd (containerd Docs: Step 1 -> systemd) ---
sudo mkdir -p /usr/local/lib/systemd/system
sudo wget -O /usr/local/lib/systemd/system/containerd.service https://raw.githubusercontent.com/containerd/containerd/main/containerd.service
sudo systemctl daemon-reload
sudo systemctl enable --now containerd

# --- 4. Download & Install runc (containerd Docs: Step 2) ---
wget https://github.com/opencontainers/runc/releases/download/v1.5.3/runc.amd64
sudo install -m 755 runc.amd64 /usr/local/sbin/runc

# --- 5. Download & Install Base CNI Plugins (containerd Docs: Step 3) ---
wget https://github.com/containernetworking/plugins/releases/download/v1.10.0/cni-plugins-linux-amd64-v1.10.0.tgz
sudo mkdir -p /opt/cni/bin
sudo tar Cxzvf /opt/cni/bin cni-plugins-linux-amd64-v1.10.0.tgz

# --- 6. Enable SystemdCgroup = true (Kubernetes Docs: Configuring the systemd cgroup driver) ---
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml > /dev/null
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/g' /etc/containerd/config.toml
sudo systemctl restart containerd

# --- 7. Verify Master Node Runtime Setup ---
sudo systemctl status containerd --no-pager
runc --version
grep -n "SystemdCgroup" /etc/containerd/config.toml
```

---

## Where to Navigate Next in Kubernetes Docs (Both Nodes)
Once both **Worker** and **Master** nodes pass the verification checks above:
1. Open the left-hand sidebar on `kubernetes.io/docs/`.
2. Navigate to: **Getting started** -> **Production environment** -> **Installing Kubernetes with deployment tools** -> **Bootstrapping clusters with kubeadm** -> **Installing kubeadm**.
3. Follow that page on **both VMs** to disable swap and install `kubelet`, `kubeadm`, and `kubectl`
