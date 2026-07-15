# ☁️ Cloud Journey

Hands-on Azure learning journey — from theory to production-ready labs.

Bu repo, Azure kavramlarını hands-on öğrenirken tuttuğum notları,
karşılaştığım problemleri ve çözüm yollarını belgeler.

---

## 🎯 Öğrenme Hedefleri

- 📚 **2026 Q4:** AZ-900 Azure Fundamentals sertifikası
- 📚 **2027 Q1:** AZ-104 Azure Administrator konularını derinlemesine çalışma
- 🐳 Docker + containerization pratiği
- 🔧 Infrastructure as Code temelleri
- 🤖 n8n ile workflow automation

---

## 📅 Weekly Progress

### Week 01 — Foundation Lab (Temmuz 2026)

**Kurulum:**
- Azure Resource Group, VNet, Subnet, NSG
- Ubuntu 24.04 LTS VM (Standard_B2s, West Europe)
- SSH key management + hardening
- Docker CE + n8n container deployment
- İlk n8n workflow

**Öğrenilen Kavramlar:**
- Azure Resource Manager hierarchy (RG → VNet → Subnet → NIC → VM)
- NSG rule priorities ve inbound/outbound traffic mantığı
- "Cattle vs Pets" felsefesi
- Extension lifecycle ve troubleshooting
- Azure CLI ile SSH alternatifleri (`az vm run-command`)

📁 Detaylı notlar: ./week-01/

---

## 🛠️ Kullanılan Teknolojiler

| Kategori | Araçlar |
|----------|---------|
| Cloud | Microsoft Azure |
| OS | Ubuntu 24.04 LTS |
| Container | Docker CE, containerd |
| CLI | Azure CLI (`az`), Cloud Shell |
| Automation | n8n (self-hosted) |
| Documentation | Markdown, GitHub |

---

## 🧠 Learning Philosophy

> "Read → do → break → fix" döngüsü.  
> Not okumak yerine kaynak kurup bozup düzeltmek,  
> her konuyu 10 kat kalıcı yapıyor.

Bu repo bir **learning in public** projesi — her hafta ilerlemem burada.

---

## 📌 Coming Up

- Week 02: Azure Storage Account + Blob backup
- Week 03: AZ-900 practice + hands-on labs
- Week 04: n8n workflow automation projeleri

---

**License:** MIT (educational use)
