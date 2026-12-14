# Virtualization (with Multipass)

## 🧠 Explained Simply

Virtualization is turning one building into many apartments. Your laptop is the building (the **host**). A program called a **hypervisor** is the landlord who divides it into apartments: **virtual machines (VMs)**. Each apartment has its own front door, kitchen and furniture (its own operating system), and what happens in one apartment doesn't affect the others.

That's why it's the first module: a VM is a **safe place to learn and break Linux** without touching your real computer. If you break it, delete it and get a fresh one in a minute.

## 🔑 Key Concepts

- **Host vs guest:** the host is your real machine; the guest is the VM running inside it
- **Hypervisor:** the software that creates and runs VMs
  - **Type 1 (bare metal):** runs directly on the hardware, used in data centres and the cloud (KVM, VMware ESXi, Hyper-V)
  - **Type 2 (hosted):** runs as an app on your laptop (VirtualBox, VMware Workstation/Fusion)
- **Resources:** each VM gets a share of the host's CPU (vCPUs), memory (RAM) and disk
- **Images:** a ready-made operating system template you start VMs from (e.g. Ubuntu 24.04)
- **Snapshots:** a save point you can roll back to
- **Cloud-init:** a config file that sets up a VM automatically on first boot (packages, users, files). The same tool configures cloud servers on AWS, GCP and Azure.
- **VMs vs containers:** a VM has its own full operating system; a container shares the host's. You'll meet containers in [module 05](../05-containers-kubernetes/).

> **Fun fact:** every cloud server you'll ever launch on AWS, GCP or Azure is a virtual machine. Learning VMs locally is learning the cloud in miniature.

## 🧰 Why Multipass?

[Multipass](https://canonical.com/multipass) by Canonical creates Ubuntu VMs with **one command**. It's free, runs on macOS, Windows and Linux, and uses your system's built-in hypervisor, so there's nothing else to set up.

| Your computer | Install | Hypervisor it uses |
|---|---|---|
| macOS | `brew install --cask multipass` (or the installer from the website) | QEMU (built in) |
| Windows | `winget install Canonical.Multipass` (or the installer) | Hyper-V, or VirtualBox on Windows Home |
| Linux | `sudo snap install multipass` | KVM |

Check it works:

```bash
multipass version
```

## 🛠️ Lab

**Goal:** Create an Ubuntu VM, work inside it, take a snapshot, break something on purpose, roll back, then clean up.

### 1. See which images are available

```bash
multipass find
```

### 2. Launch your first VM

```bash
multipass launch 24.04 --name devbox --cpus 2 --memory 2G --disk 10G
```

That gives you an Ubuntu 24.04 VM called `devbox` with 2 vCPUs, 2 GB of RAM and a 10 GB disk.

### 3. Look at it from the outside (host)

```bash
multipass list            # all VMs, their state and IP address
multipass info devbox     # CPU, memory, disk usage, image
```

### 4. Go inside it (guest)

```bash
multipass shell devbox
```

You're now in Linux. Try:

```bash
whoami                    # ubuntu
hostname                  # devbox
lsb_release -a            # which Ubuntu version
nproc && free -h && df -h # the CPUs, RAM and disk you gave it
exit                      # back to your laptop
```

### 5. Run a command without going in

```bash
multipass exec devbox -- uname -a
```

### 6. Share files between host and VM

```bash
mkdir -p ~/labs
multipass mount ~/labs devbox:/home/ubuntu/labs   # a shared folder
echo "hello from my laptop" > notes.txt
multipass transfer notes.txt devbox:/home/ubuntu/ # copy one file in
```

### 7. Take a snapshot, break it, roll back

```bash
multipass exec devbox -- bash -c 'echo "my important work" > /home/ubuntu/important.txt'

multipass stop devbox                       # snapshots need the VM stopped
multipass snapshot devbox --name clean      # the save point
multipass start devbox

multipass exec devbox -- rm /home/ubuntu/important.txt   # "oops": delete it on purpose
multipass exec devbox -- cat /home/ubuntu/important.txt  # error: it's gone

multipass stop devbox
multipass restore devbox.clean --destructive  # roll back to the save point
multipass start devbox
multipass exec devbox -- cat /home/ubuntu/important.txt  # it's back
```

> Snapshots need Multipass 1.13 or newer (`multipass version`).

This is why engineers love VMs: **mistakes are cheap.**

### 8. Automate the setup with cloud-init

Instead of installing tools by hand every time, describe them in a file. See [`cloud-init/devbox.yaml`](cloud-init/devbox.yaml).

```bash
multipass launch 24.04 --name devbox2 --cloud-init cloud-init/devbox.yaml
multipass exec devbox2 -- tree --version   # already installed on first boot
```

### 9. Clean up

```bash
multipass delete devbox devbox2
multipass purge           # frees the disk space
multipass list            # nothing left
```

## ✅ Check yourself

- Can you explain the difference between the **host** and the **guest**?
- What's the difference between a **type 1** and a **type 2** hypervisor?
- Why would you take a **snapshot** before trying something risky?
- What does **cloud-init** do, and where else is it used?

## 🧯 Troubleshooting

| Problem | Fix |
|---|---|
| `launch failed: ... timed out` | Run it again. The first launch downloads the image and can be slow. |
| Not enough memory | Lower it: `--memory 1G`. Close other apps. |
| Windows: Hyper-V not available | Windows Home has no Hyper-V. Install VirtualBox, then `multipass set local.driver=virtualbox`. |
| VM stuck in "Unknown" state | `multipass restart devbox`, or restart the Multipass service/app. |

## 🎥 Watch

- TikTok: [@lovethoballe](https://www.tiktok.com/@lovethoballe)
- Instagram: [@lovethoballe](https://www.instagram.com/lovethoballe/)
- YouTube: [@lovethoballe-sre](https://www.youtube.com/@lovethoballe-sre)

## ➡️ Next

[Linux](../01-linux/): you now have a safe VM to practise every Linux lab in.
