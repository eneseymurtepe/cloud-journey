# ☁️ Cloud Journey

> From IT Support at Ford Otosan → Cloud Administrator/Engineer by end of 2026

Bu repo, IT Çözüm Merkezi'nden Cloud Engineer'a geçiş yolculuğumu belgeler.  
Odak: **Azure**, **Linux**, **Docker**, **Infrastructure as Code**, **Automation**.

---

## 🎯 Hedefler

- ✅ 2026 Q4: **AZ-900** sertifikası
- 🔄 2026 Q4: **AZ-104** çalışmaya başla
- 🎯 2027 Q1: **Azure Administrator** rolüne geçiş
- 🚀 2027 Q2: n8n + AI otomasyonlarını ikinci gelir kaynağına dönüştür

---

## 📅 Timeline

### Hafta 1 — İlk Üs Kuruldu (14–15 Temmuz 2026)

**Operation Phoenix** başlangıcı. İlk hafta görevleri tamamlandı.

**Yapılanlar:**
- Azure Resource Group oluşturuldu (`rg-eeymurte-test`)
- Virtual Network + Subnet konfigürasyonu (`10.0.0.0/16`, `10.0.0.0/24`)
- Network Security Group kuralları (SSH 22, HTTP 80, n8n 5678)
- Ubuntu 24.04 LTS VM (Standard_B2s, West Europe, Zone 1)
- SSH key yönetimi (Azure stored key, `.pem` local)
- Docker CE kurulumu (GPG, repo, containerd)
- n8n container port 80 mapping (`-p 80:5678`)
- İlk n8n workflow: Manual trigger → Edit Fields → Success ✅

**Öğrenilenler:**
- Cattle vs pets felsefesi — bozuk VM'i tamir etme, yenisini kur
- Azure CLI (`az vm run-command`, `az resource delete`)
- Extension deadlock troubleshooting (`AzureMonitorLinuxAgent`, `ChangeTracking-Linux`)
- SSH banner exchange debug (`ssh -v`, `nc -zv`)
- Enterprise subscription policy'lerinin VM size seçimini etkilemesi (B1s → B2s)
- `N8N_SECURE_COOKIE=false` — HTTPS olmadan development modu

**Kullanılan Teknolojiler:**
- Azure Portal + Cloud Shell + `az` CLI
- macOS Terminal (zsh), SSH, `curl`, `nc`
- Ubuntu 24.04 LTS, systemd, apt
- Docker CE 27.x
- n8n (self-hosted)

---

## 🧠 Reflection

İlk 48 saatte teori değil, **acı çekerek** öğrenmenin gücünü gördüm.  
Extension deadlock, SSH banner exchange, VM Agent teşhisi — kitaplarda yazmayan gerçek dünya senaryoları.

Cloud Engineer olmak, portal düğmelerine basmayı bilmek değil,  
**"portal yalan söylediğinde ARM API'ye danışabilmek."**

---

## 🛠️ Skills Being Developed

| Kategori | Araç/Konu |
|----------|-----------|
| Cloud | Azure Resource Manager, VNet, NSG, VM lifecycle |
| Linux | Ubuntu Server, systemd, apt, SSH, permissions |
| Container | Docker, volume management, port mapping |
| CLI | `az`, `bash`, `zsh` |
| Automation | n8n workflows, planned AI integration |
| Troubleshooting | Serial console, boot diagnostics, network debug |

---

## 📌 Coming Up

- Hafta 2: Storage Account + Blob backup for n8n data
- Hafta 3: AZ-900 çalışmaya başla + practice tests
- Hafta 4: n8n'de ilk gerçek automation (Reddit → OpenAI → Telegram)

---

**Contact:** Enes Eymürtepe | IT Support @ Ford Otosan | LinkedIn: [profil linkin]
