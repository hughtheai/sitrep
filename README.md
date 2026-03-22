# ☀️ SITREP

**Your daily IT operations briefing, powered by AI.**

SITREP is a self-hosted virtual appliance that monitors your Microsoft 365 mailbox, analyzes IT-related emails with AI, and delivers a concise morning briefing to Discord or Microsoft Teams — so you walk into work already knowing what needs attention.

---

## What It Does

Every morning (or on-demand), AI Ops Briefing:

1. **Connects to your M365 mailbox** via Microsoft Graph API
2. **Scans the last 72 hours** of email for IT-relevant content — alerts, tickets, vendor notifications, backup reports, security events
3. **Analyzes with AI** (Anthropic Claude or OpenAI GPT-4) to categorize and summarize
4. **Delivers a structured briefing** to Discord or Teams with items sorted by priority:
   - 🔴 Critical — needs immediate attention
   - 🟡 Attention — review today
   - ℹ️ FYI — informational

---

## Screenshots

> Setup Wizard → Dashboard → Briefing in Discord

_(screenshots coming soon)_

---

## Requirements

- **Hypervisor:** Proxmox VE 7+, VMware ESXi, or any KVM/QEMU host
- **Resources:** 2 vCPU, 2GB RAM, 20GB disk
- **Network:** DHCP, outbound internet access
- **Microsoft 365:** An Azure AD app registration with `Mail.Read` permission
- **AI Provider:** Anthropic or OpenAI API key (free tier works for light usage)

---

## Installation

### 1. Download the appliance image

Download `ai-ops-briefing-0.1.0.qcow2` from the [Releases](../../releases) page.

### 2. Import into your hypervisor

**Proxmox:**
```bash
# Create a new VM (2 vCPU, 2GB RAM, SCSI controller)
qm create 100 --name ai-ops-briefing --memory 2048 --cores 2 \
  --net0 virtio,bridge=vmbr0 --scsihw virtio-scsi-pci

# Import the disk
qm importdisk 100 ai-ops-briefing-0.1.0.qcow2 local-lvm

# Attach and boot
qm set 100 --scsi0 local-lvm:vm-100-disk-0 --boot order=scsi0
qm start 100
```

**VMware / Other KVM:** Convert the QCOW2 to the appropriate format:
```bash
qemu-img convert -f qcow2 -O vmdk ai-ops-briefing-0.1.0.qcow2 ai-ops-briefing.vmdk
```

### 3. Complete the setup wizard

- Wait ~3 minutes for first-boot setup to complete
- Navigate to `https://<vm-ip>/` in your browser
- Accept the self-signed certificate warning
- Follow the 7-step setup wizard

### 4. Configure Microsoft 365

You'll need an Azure AD app registration:

1. Go to [Azure Portal](https://portal.azure.com) → Azure Active Directory → App registrations
2. Create a new registration
3. Add API permission: **Microsoft Graph → Mail.Read** (Application permission)
4. Grant admin consent
5. Create a client secret
6. Enter the Tenant ID, Client ID, Client Secret, and mailbox address in the wizard

---

## Default Credentials

| Item | Value |
|------|-------|
| Admin username | Set during wizard |
| Admin password | Set during wizard |
| OS root password | Synced to admin password during setup |

> ⚠️ **Change the default password** during first-time setup.

---

## What's in v0.1.0 (Alpha)

- ✅ Microsoft 365 email ingestion via Graph API
- ✅ AI analysis with Anthropic Claude or OpenAI GPT-4
- ✅ Discord delivery
- ✅ Web-based setup wizard
- ✅ Dashboard with run history
- ✅ On-demand briefing trigger
- ✅ QCOW2 virtual appliance (Proxmox/KVM)

**Coming soon:**
- Microsoft Teams delivery
- Scheduled automatic runs
- Multiple mailbox support
- SMS alerts for critical items
- OVA format for VMware

---

## Alpha Notice

This is an **alpha release**. It works, but expect rough edges. If something breaks or you have a feature request, please [open an issue](../../issues).

---

## Support

- 🐛 **Bug reports:** [GitHub Issues](../../issues)
- 💬 **Questions:** [GitHub Discussions](../../discussions)

---

## License

Free for personal and commercial use during the alpha period.

---

*Built with ☕ and too many late nights.*
