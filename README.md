# i2i Academy — Introduction to Cloud

## Overview

Setting up a VM on Google Cloud Platform, verifying network connectivity via ping, and performing basic Linux file operations over SSH.

---

## Environment

| Component   | Detail                          |
|-------------|---------------------------------|
| Cloud       | Google Cloud Platform (GCP)     |
| VM Name     | i2i-homework-vm                 |
| Machine     | E2 Micro                        |
| OS          | Debian GNU/Linux 13             |
| Zone        | europe-west1-b                  |
| External IP | 34.140.117.33                   |

---

## Steps

**1. VM Setup** — Created GCP project and provisioned an E2 Micro VM instance with Debian 13.

**2. Firewall** — Added `default-allow-icmp` rule to allow ping from external hosts.

**3. Ping Test** — Verified connectivity from local machine to the VM's public IP.

```bash
ping 34.140.117.33
# 12 packets transmitted, 12 received, 0% packet loss, avg 68.4 ms
```

**4. SSH Connection** — Connected to the VM via gcloud CLI.

```bash
gcloud compute ssh i2i-homework-vm --zone=europe-west1-b --project=i2i-homework-project-500914
```

**5. File Creation** — Ran `hello_vm.sh` on the VM to create and read a text file.

```bash
bash hello_vm.sh
# Hello i2i Academy!
```

---

## Project Structure

```
.
├── README.md       
├── hello_vm.sh     # File creation and verification script   
```

