# 🔧 Oracle Cloud Free Tier Setup Guide

**For:** AHCE Project Infrastructure  
**Created:** 2026-01-05

---

## 📋 Pre-requisites

- Email address (Gmail recommended)
- Phone number for verification
- Credit/Debit card (untuk verifikasi, **TIDAK akan dicharge**)

---

## 🚀 Step 1: Create Oracle Cloud Account

### 1.1 Go to Oracle Cloud Free Tier Page
```
https://www.oracle.com/cloud/free/
```

### 1.2 Click "Start for Free"

### 1.3 Fill Registration Form

| Field | Value |
|-------|-------|
| Country | Indonesia |
| Email | your-email@gmail.com |
| First Name | [Your first name] |
| Last Name | [Your last name] |

### 1.4 Verify Email
- Check inbox for verification email
- Click verification link

### 1.5 Set Password
- Min 12 characters
- Include: uppercase, lowercase, number, special char

### 1.6 Choose Home Region ⚠️ IMPORTANT

**Recommended (in priority order):**
1. **Indonesia (North) - Batam** (ap-jakarta-1) ← Best latency, jika tersedia
2. **Singapore** (ap-singapore-1) ← Fallback option
3. **Tokyo** (ap-tokyo-1) ← Alternative

> ⚠️ **WARNING:** Home region CANNOT be changed later!

> 💡 **Tip:** Cek apakah Always Free ARM (Ampere A1) tersedia di region yang dipilih. Jika Indonesia region tidak support atau sold out, pilih Singapore.

### 1.7 Add Payment Method
- Enter credit/debit card details
- Oracle akan charge **$0.00** atau **$1.00** (refunded)
- This is for identity verification only

### 1.8 Complete Registration
- Wait 5-10 minutes for account provisioning
- You'll receive confirmation email

---

## 🖥️ Step 2: Create ARM VM (Always Free)

### 2.1 Login to Oracle Cloud Console
```
https://cloud.oracle.com/
```

### 2.2 Navigate to Compute > Instances

### 2.3 Click "Create Instance"

### 2.4 Configure Instance

| Setting | Value |
|---------|-------|
| **Name** | ahce-server |
| **Compartment** | (root) |
| **Image** | Oracle Linux 8 atau Ubuntu 22.04 |
| **Shape** | VM.Standard.A1.Flex (ARM) |
| **OCPU** | 4 (max free) |
| **Memory** | 24 GB (max free) |

### 2.5 Configure Networking

| Setting | Value |
|---------|-------|
| VCN | Create new VCN |
| Subnet | Public subnet |
| Public IPv4 | Assign |

### 2.6 Add SSH Key
```bash
# Generate SSH key (if you don't have one)
ssh-keygen -t rsa -b 4096 -f ~/.ssh/ahce_oracle
```

- Upload the **public key** (`.pub` file)
- Or paste the public key content

### 2.7 Configure Boot Volume

| Setting | Value |
|---------|-------|
| Size | 100 GB (free up to 200 GB) |
| VPU | 10 (balanced) |

### 2.8 Click "Create"
- Wait 2-5 minutes for instance to provision
- Note the **Public IP Address**

---

## 🔓 Step 3: Configure Security List (Firewall)

### 3.1 Go to Networking > Virtual Cloud Networks

### 3.2 Click your VCN > Security Lists > Default

### 3.3 Add Ingress Rules

| Port | Protocol | Source | Description |
|------|----------|--------|-------------|
| 22 | TCP | 0.0.0.0/0 | SSH |
| 80 | TCP | 0.0.0.0/0 | HTTP |
| 443 | TCP | 0.0.0.0/0 | HTTPS |
| 5678 | TCP | 0.0.0.0/0 | n8n |
| 10000 | TCP | 0.0.0.0/0 | Budibase |

---

## 🔌 Step 4: Connect to Server

```bash
# SSH to your new server
ssh -i ~/.ssh/ahce_oracle ubuntu@<PUBLIC_IP>

# Or for Oracle Linux
ssh -i ~/.ssh/ahce_oracle opc@<PUBLIC_IP>
```

---

## 🐳 Step 5: Install Docker

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Add user to docker group
sudo usermod -aG docker $USER

# Install Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# Verify installation
docker --version
docker-compose --version

# Logout and login again for group changes
exit
```

---

## ✅ Verification Checklist

- [ ] Oracle Cloud account created
- [ ] ARM VM running (4 OCPU, 24GB RAM)
- [ ] Public IP assigned
- [ ] Security rules configured
- [ ] SSH access working
- [ ] Docker installed

---

## 🎯 Next: Deploy AHCE Stack

After completing this setup, proceed to deploy:
1. PostgreSQL container
2. n8n container  
3. Budibase container
4. Nginx reverse proxy

See `project-plan.md` WBS 1.0 for detailed tasks.

---

*Guide ini untuk setup Oracle Cloud Free Tier infrastructure untuk AHCE project.*
