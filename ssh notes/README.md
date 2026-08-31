# 🔐 Two-Way Passwordless SSH Between AWS EC2 Instances

This guide explains how to configure **two-way passwordless SSH** between two AWS EC2 servers using **ED25519 SSH key pairs**.

```text
Server-A ───────────────► Server-B
   ▲                         │
   │                         │
   └─────────────────────────┘
              SSH
```
# 🏗️ Architecture

```text
                         AWS VPC
                            │
             ┌──────────────┴──────────────┐
             │                             │
             ▼                             ▼
      ┌──────────────┐              ┌──────────────┐
      │   Server-A   │              │   Server-B   │
      │ Ubuntu Linux │              │ Ubuntu Linux │
      │              │              │              │
      │ Private IP:  │              │ Private IP:  │
      │172.31.33.129 │              │172.31.44.128 │
      │              │              │              │
      │ server-a-key │              │ server-b-key │
      └──────┬───────┘              └───────┬──────┘
             │                              │
             │          SSH Port 22         │
             └──────────────────────────────┘
```

---

# 🔄 How SSH Authentication Works

## Server-A → Server-B

```text
Server-A
   │
   │ Private Key
   │ server-a-key
   ▼
Server-B
   │
   │ ~/.ssh/authorized_keys
   │
   │ Server-A Public Key
   ▼
Authentication
```

### Flow

```text
Server-A Private Key
        │
        ▼
   SSH Request
        │
        ▼
     Server-B
        │
        ▼
authorized_keys
        │
        ▼
Server-A Public Key
        │
        ▼
  Authentication ✅
```

---

## Server-B → Server-A

```text
Server-B
   │
   │ Private Key
   │ server-b-key
   ▼
Server-A
   │
   │ ~/.ssh/authorized_keys
   │
   │ Server-B Public Key
   ▼
Authentication
```

### Flow

```text
Server-B Private Key
        │
        ▼
   SSH Request
        │
        ▼
     Server-A
        │
        ▼
authorized_keys
        │
        ▼
Server-B Public Key
        │
        ▼
  Authentication ✅
```

---

# 🔐 Two-Way SSH Architecture

```text
                     AWS VPC
                        │
        ┌───────────────┴───────────────┐
        │                               │
        ▼                               ▼
 ┌──────────────┐                 ┌──────────────┐
 │   Server-A   │                 │   Server-B   │
 │ Ubuntu Linux │                 │ Ubuntu Linux │
 │              │                 │              │
 │ 172.31.33.129│                 │ 172.31.44.128│
 │              │                 │              │
 │ server-a-key │                 │ server-b-key │
 └───────┬──────┘                 └───────┬──────┘
         │                                │
         │          SSH — Port 22         │
         │                                │
         ├────────────────────────────────►
         │                                │
         │                                │
         ◄────────────────────────────────┤
                  SSH — Port 22
```

## 🔑 Key Relationship

```text
Server-A
│
├── server-a-key
│      └── Private Key 🔒
│
├── server-a-key.pub
│      └── Public Key 🔓
│
└── authorized_keys
       └── Contains Server-B Public Key


Server-B
│
├── server-b-key
│      └── Private Key 🔒
│
├── server-b-key.pub
│      └── Public Key 🔓
│
└── authorized_keys
       └── Contains Server-A Public Key
```

> **Important:** Private keys stay on their original server. Only public keys are exchanged.


## 🔑 Key Concepts

* **Public Key (`id_ed25519.pub`)**: Safe to share. It acts as the **"lock"** and is appended to the destination server's `authorized_keys` file.

* **Private Key (`id_ed25519`)**: **NEVER SHARE**. It acts as the **"key"** and must remain securely on the host server.

* **IP Addressing**: Always use **private IP addresses** for communication when both servers are inside the same AWS VPC.

### SSH Key Flow

```text
Server-A
   │
   │ id_ed25519.pub
   ▼
Server-B
   │
   │ ~/.ssh/authorized_keys
   ▼
Passwordless SSH
```

For the reverse direction:

```text
Server-B
   │
   │ id_ed25519.pub
   ▼
Server-A
   │
   │ ~/.ssh/authorized_keys
   ▼
Passwordless SSH
```

---

## 🛡️ Prerequisite: AWS Security Groups

Before running the SSH commands, make sure the AWS Security Groups allow network traffic between the two EC2 instances.

### Server-A Security Group

Allow inbound:

| Type | Protocol | Port | Source                                     |
| ---- | -------- | ---: | ------------------------------------------ |
| SSH  | TCP      |   22 | Server-B Security Group or private IP/CIDR |

### Server-B Security Group

Allow inbound:

| Type | Protocol | Port | Source                                     |
| ---- | -------- | ---: | ------------------------------------------ |
| SSH  | TCP      |   22 | Server-A Security Group or private IP/CIDR |

> **Recommended:** If both EC2 instances are in the same VPC, use **Security Group references** as the source rather than exposing port 22 broadly.

---

# 🏁 Quick Reference

## Terminal A — Server-A

```bash
ssh-keygen -t ed25519

ssh-copy-id ubuntu@<SERVER_B_PRIVATE_IP>

ssh ubuntu@<SERVER_B_PRIVATE_IP>

```

## Terminal B — Server-B

```bash
ssh-keygen -t ed25519

ssh-copy-id ubuntu@<SERVER_A_PRIVATE_IP>

ssh ubuntu@<SERVER_A_PRIVATE_IP>
```
**Server-A**
```bash
ssh -i ~/.ssh/server-a-key ubuntu@172.31.44.128
```
**Server-B**

```bash
ssh -i ~/.ssh/server-b-key ubuntu@172.31.33.129
```

# 🛠️ Step-by-Step Implementation

# Phase 1: Server-A → Server-B

## Step 1: Connect to Server-A

From your local machine, connect to Server-A using your initial AWS key pair:

```bash
ssh -i your-key.pem ubuntu@<SERVER_A_PUBLIC_IP>
```

After connecting, you should see something similar to:

```text
ubuntu@server-a:~$
```

You are now working inside:

```text
Terminal A
└── Server-A
```

---

## Step 2: Generate an SSH Key Pair on Server-A

Inside **Server-A**, run:

```bash
ssh-keygen -t ed25519
```

You will be asked:

```text
Enter file in which to save the key (/home/ubuntu/.ssh/id_ed25519):
```

Press:

```text
Enter
```

Then:

```text
Enter passphrase (empty for no passphrase):
```

For this lab, press:

```text
Enter
```

Again:

```text
Enter same passphrase again:
```

Press:

```text
Enter
```

### Verify the SSH keys

```bash
ls -la ~/.ssh
```

You should see:

```text
id_ed25519
id_ed25519.pub
```

### 🔐 Remember

```text
id_ed25519
    ↓
PRIVATE KEY
❌ NEVER SHARE
```

```text
id_ed25519.pub
    ↓
PUBLIC KEY
✅ Safe to copy to the destination server
```

---

## Step 3: Copy Server-A's Public Key to Server-B

### Method 1 — `ssh-copy-id` (Recommended)

From **Server-A**:

```bash
ssh-copy-id ubuntu@<SERVER_B_PRIVATE_IP>
```

Example:

```bash
ssh-copy-id ubuntu@10.0.2.25
```

If you see:

```text
Are you sure you want to continue connecting
(yes/no/[fingerprint])?
```

Type:

```text
yes
```

If password authentication is enabled, enter Server-B's password when prompted.

---

### Method 2 — Manual Configuration

If `ssh-copy-id` is unavailable or fails:

### 1. Display Server-A's public key

```bash
cat ~/.ssh/id_ed25519.pub
```

Copy the **entire output**.

It will look similar to:

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA... ubuntu@server-a
```

### 2. Connect to Server-B

Then on Server-B:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys
```

Paste Server-A's public key on a new line.

Save and exit.

Then set the correct permissions:

```bash
chmod 600 ~/.ssh/authorized_keys
```

---

## Step 4: Test Server-A → Server-B

From **Server-A**, run:

```bash
ssh ubuntu@<SERVER_B_PRIVATE_IP>
```

Example:

```bash
ssh ubuntu@10.0.2.25
```

If successful, your prompt should change to something similar to:

```text
ubuntu@server-b:~$
```

### ✅ Phase 1 Complete

```text
Server-A
   │
   │ Passwordless SSH
   ▼
Server-B
```

---

# Phase 2: Server-B → Server-A

Now configure the reverse SSH direction.

```text
Server-B ───────────────► Server-A
```

---

## Step 5: Generate an SSH Key Pair on Server-B

While connected to **Server-B**, run:

```bash
ssh-keygen -t ed25519
```

Press **Enter** for all location and passphrase prompts.

Verify:

```bash
ls -la ~/.ssh
```

You should see:

```text
id_ed25519
id_ed25519.pub
```

> **Important:** Server-B creates its **own separate key pair**. Do not copy Server-A's private key to Server-B.

---

## Step 6: Copy Server-B's Public Key to Server-A

### Method 1 — `ssh-copy-id` (Recommended)

From **Server-B**:

```bash
ssh-copy-id ubuntu@<SERVER_A_PRIVATE_IP>
```

Example:

```bash
ssh-copy-id ubuntu@10.0.1.20
```

---

### Method 2 — Manual Configuration

If `ssh-copy-id` is unavailable:

### 1. Display Server-B's public key

```bash
cat ~/.ssh/id_ed25519.pub
```

Copy the complete output.

### 2. Connect to Server-A

On Server-A:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys
```

Paste Server-B's public key on a new line.

Save and exit.

Then:

```bash
chmod 600 ~/.ssh/authorized_keys
```

---

## Step 7: Test Server-B → Server-A

From **Server-B**, run:

```bash
ssh ubuntu@<SERVER_A_PRIVATE_IP>
```

Example:

```bash
ssh ubuntu@10.0.1.20
```

If successful, your prompt should change to:

```text
ubuntu@server-a:~$
```

### ✅ Phase 2 Complete

```text
Server-B
   │
   │ Passwordless SSH
   ▼
Server-A
```

---

# 🌐 Example Network

Suppose your EC2 instances have these private IP addresses:

```text
Server-A
Private IP: 10.0.1.20

Server-B
Private IP: 10.0.2.25
```

Then use:

### Server-A → Server-B

```bash
ssh ubuntu@10.0.2.25
```

### Server-B → Server-A

```bash
ssh ubuntu@10.0.1.20
```

---

# 🔄 Final Architecture

After completing both phases:

```text
              SSH
Server-A ───────────────► Server-B
   ▲                         │
   │                         │
   │                         │
   └─────────────────────────┘
              SSH
```

Or:

```text
┌─────────────────┐              ┌─────────────────┐
│    Server-A     │              │    Server-B     │
│                 │              │                 │
│ id_ed25519      │              │ id_ed25519      │
│ id_ed25519.pub  │─────────────►│ authorized_keys │
│                 │              │                 │
│ authorized_keys │◄─────────────│ id_ed25519.pub  │
│                 │              │                 │
└─────────────────┘              └─────────────────┘
```

---

# 🔐 SSH Directory Structure

Each server should have:

```text
~/.ssh/
│
├── id_ed25519
│   └── 🔒 Private Key
│
├── id_ed25519.pub
│   └── 🔓 Public Key
│
└── authorized_keys
    └── 🔑 Trusted Public Keys
```

Recommended permissions:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

---

# ⚠️ Security Rules

## ❌ Never Share the Private Key

Never copy:

```text
~/.ssh/id_ed25519
```

to another server.

Do **not** do:

```text
Server-A
   │
   └── id_ed25519 ─────────► Server-B
                              ❌
```

Instead, copy only:

```text
Server-A
   │
   └── id_ed25519.pub ─────► Server-B
                              ✅
```

---

## ✅ Public Keys Can Be Shared

It is normal and expected to copy:

```text
id_ed25519.pub
```

to:

```text
~/.ssh/authorized_keys
```

on the destination server.

---

# 🧪 Final Verification Checklist

* [ ] **Server-A key pair created**
* [ ] **Server-B key pair created**
* [ ] Server-A's public key added to Server-B
* [ ] Server-B's public key added to Server-A
* [ ] `~/.ssh` has permission `700`
* [ ] `~/.ssh/authorized_keys` has permission `600`
* [ ] AWS Security Groups allow TCP port `22`
* [ ] Private IPs are used for same-VPC communication
* [ ] Server-A can SSH to Server-B
* [ ] Server-B can SSH to Server-A
* [ ] No `.pem` file is required for the server-to-server SSH connections

---

# 🚀 Complete Lab

## Terminal A — Server-A

```bash
# Generate SSH key pair
ssh-keygen -t ed25519

# Copy public key to Server-B
ssh-copy-id ubuntu@<SERVER_B_PRIVATE_IP>

# Test
ssh ubuntu@<SERVER_B_PRIVATE_IP>
```

## Terminal B — Server-B

```bash
# Generate SSH key pair
ssh-keygen -t ed25519

# Copy public key to Server-A
ssh-copy-id ubuntu@<SERVER_A_PRIVATE_IP>

# Test
ssh ubuntu@<SERVER_A_PRIVATE_IP>
```

---

# 🧠 Remember This

The most important rule is:

```text
Each server creates its OWN key pair.

Server-A
   │
   └── Public Key ──────► Server-B

Server-B
   │
   └── Public Key ──────► Server-A
```

Never exchange private keys:

```text
Private Key
    ↓
🔒 KEEP IT ON ITS ORIGINAL SERVER
```

### One-Line Summary

> **Create a key pair on each server → exchange only the public keys → add each public key to the other server's `authorized_keys` → verify SSH in both directions.**
