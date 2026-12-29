# Student Workbook & Prompt Pack: Google Antigravity Express Workshop (EN & TR)

> [!TIP]
> **What You Need Today:**
> 1. Your corporate laptop with an assigned **Gemini Enterprise** license (Standard, Plus, or Pay-as-you-go)
> 2. Your workshop inventory file: `sample_kit_list_anatolia_retail.csv`
> 3. Optional (if prompted during auto-assignment): your **Google Cloud Project ID** and **License Region** (`Global`, `United States`, or `Europe`)

---

# Part 1: Student Workbook (English)

## Lab 1 (20 min): Install & Activate Google Antigravity Desktop App

> [!IMPORTANT]
> **Today's workshop uses ONLY the Google Antigravity Desktop App.** **Do NOT install the legacy standalone "Antigravity IDE"** — it is a consumer-only product and is not supported for Gemini Enterprise accounts.

### Step 1.1 — Install the Antigravity Desktop App
1. Open [antigravity.google/download](https://antigravity.google/download) and download the **Antigravity Desktop App** installer for your OS (**macOS**, **Windows**, or **Linux** — **v2.41.1 or newer**).
2. Run the installer and launch **Antigravity**.
3. Create your local workshop folder and place `sample_kit_list_anatolia_retail.csv` inside it:
   ```bash
   mkdir -p ~/turkcell-antigravity-lab
   # Copy sample_kit_list_anatolia_retail.csv into ~/turkcell-antigravity-lab/
   ```
4. Open **`~/turkcell-antigravity-lab`** as your workspace folder in the Antigravity Desktop App.

### Step 1.2 — Activate Your Assigned Gemini Enterprise License
1. On the welcome screen:
   * **If you see two buttons (`Continue with Google` and `Use business account`):** Click **Use business account** → **Continue with Google Cloud**. *(Do **not** click `Continue with Google` on that screen—it routes to personal consumer quota!)*
   * **If you see the newer unified login screen (single `Continue with Google` button on v2.41.1+):** Sign in with your corporate email and select your organization's **Gemini Enterprise** plan under **Your plans**.
   * **If your organization uses Enterprise SSO (Workforce Identity Federation / BYOID):** Expand **Use advanced SSO config**, paste the provider path from your IT admin, and complete SSO sign-in.
2. Complete browser OAuth and accept Google Cloud Terms of Service if prompted.
3. On **Select billing model / Select your license**, choose your assigned **Gemini Enterprise** card. *(If it does not appear automatically, click **Other License**, enter your **Google Cloud Project ID**, and pick your **Region**: `Global`, `United States`, or `Europe`.)*

### Step 1.3 — Self-Verification Checkpoint
* [ ] Open **Settings > General** and confirm **Your Plan** shows `Gemini Enterprise Standard`, `Gemini Enterprise Plus`, or `Gemini Enterprise Pay-as-you-go` and **`Managed by your organization`**.
* [ ] Open the **Auxiliary Pane** so you can inspect live terminal commands, changed files, and Markdown Artifacts side-by-side with the chat.

---

## Lab 2 (15 min): Practice Slash Commands (`/`) & Auxiliary Pane

### Step 2.1 — Explore the `/` Menu & Try `/antigravity-guide` (5 min)
Make sure the **Auxiliary Pane** is open, type `/` in the prompt box to inspect the built-in command menu, then run **Prompt 2.1**:

#### Prompt 2.1 — Live Product Q&A with `/antigravity-guide`
```text
/antigravity-guide Briefly explain in 5 bullet points how /grill-me, /plan, /compact, and the Auxiliary Pane help cloud presales engineers produce accurate architecture and TCO deliverables.
```

### Step 2.2 — Preview a Read-Only `/plan` Without Editing Files (5 min)
Use `/plan` so Antigravity inspects your folder safely and proposes a structured plan Artifact before running or changing anything:

#### Prompt 2.2 — Read-Only Plan Preview
```text
/plan Inspect the files currently inside this workspace folder and propose a 3-step plan to audit the on-premises server inventory without creating or modifying any files yet.
```

### Step 2.3 — Review the Artifact & Verify Local Python (5 min)
Review the generated Markdown plan Artifact in the Auxiliary Pane, then confirm Python is ready for Lab 3:

#### Prompt 2.3 — Environment Smoke Check
```text
Check the local Python version in this workspace terminal and confirm you can read the header row and row count of sample_kit_list_anatolia_retail.csv using Python.
```
* [ ] **Checkpoint:** Auxiliary Pane is open, `/plan` Artifact was reviewed, and Python printed the exact row count (**16 servers**).

---

## Lab 3 (50 min): Capstone — Cloud Architecture & Pricing for AnatoliaCart

### Customer Brief: AnadoluPerakende A.Ş. ("AnatoliaCart")
* **Profile:** Turkish omnichannel retailer (45 stores + high-traffic e-commerce storefront) exiting an aging Istanbul VMware DC within 9 months.
* **Inventory:** `sample_kit_list_anatolia_retail.csv` (**16 VMs**, **172 vCPU**, **656 GB RAM**, **13.4 TB** storage across Web, Order APIs, Windows ERP, PostgreSQL, SQL Server, MySQL, Redis, Nightly ETL, File/Media storage, and Non-Prod).
* **Constraints:** Handle **4× Efsane Cuma traffic spikes**; target **`europe-west3` (Frankfurt)** today with clean portability for the planned **Google Cloud Türkiye region**; deliver **Option A (Lift & Shift)** vs. **Option B (Right-Sized + Managed Services)** across **On-Demand, 1-Yr CUD, and 3-Yr CUD**.

### Step 3.1 (10 min) — Discovery & Presales Trap Audit
#### Prompt 3.1
```text
/grill-me Act as a Senior Google Cloud Presales Architect. Write and run a Python script to inspect sample_kit_list_anatolia_retail.csv—never do arithmetic in prose. 
First print the exact totals (VM count, Prod vs. Non-Prod count, total vCPU, RAM GB, storage GB) and flag every right-sizing opportunity (low peak CPU/RAM), database modernization candidate, 
non-prod scheduling opportunity, nightly batch workload, static media storage waste, and Microsoft SQL Server / Windows licensing risk (including Software Assurance / BYOL). 
Then ask me 4 targeted clarifying questions to lock our sizing assumptions before designing the architecture.
```
*(Suggested answers: Target region `europe-west3`, Checkout DB RTO < 15 min / RPO < 5 min, Open to auditing SQL Server Enterprise vs. Standard + Software Assurance BYOL, Non-Prod weekdays 08:00–20:00 TRT.)*

### Step 3.2 (10 min) — Dual Target Architecture Mapping
#### Prompt 3.2
```text
/plan Using our confirmed assumptions, create anatoliacart_architecture_proposal.md containing:
1. A server-by-server mapping table covering all 16 servers comparing Option A (Rapid Lift & Shift IaaS on Compute Engine in europe-west3) vs. 
Option B (Right-Sized + Managed Services: Cloud Run, GKE Autopilot, Cloud SQL HA, Memorystore Redis HA, Cloud Storage + Cloud CDN + Filestore Basic, scheduled Non-Prod & ETL).
2. Clear architectural justification for workloads kept on Compute Engine (e.g., legacy Windows ERP) and where managed services improve SLA/operations (e.g., Cloud SQL Enterprise Plus HA 99.99% SLA for checkout PostgreSQL).
3. Landing Zone security (Cloud Armor, HA VPN to Istanbul HQ, Cloud Monitoring) and future portability notes for the planned Google Cloud Türkiye region.
```

### Step 3.3 (10 min) — Layered Architecture Diagram
#### Prompt 3.3
```text
Generate a clean, layered Mermaid architecture diagram for Option B in architecture_option_b.md. Organize it into 5 clear subgraphs: Edge & Security, Hybrid Connectivity (Istanbul HQ <-> HA VPN), Application Tier, Data & Storage Tier, and Non-Prod & Operations.
```

### Step 3.4 (15 min) — Python-Verified TCO & Pricing Calculator BOM Export
#### Prompt 3.4
```text
Now produce the full financial comparison and customer deliverables:
1. Write and execute calculate_tco.py using illustrative europe-west3 list rates to calculate monthly and annual USD costs for Option A and Option B across On-Demand, 1-Year CUD, and 3-Year CUD.
2. Pricing rules: Apply CUD discounts ONLY to CUD-eligible compute—never to Windows/SQL Server OS/DB licenses or standard storage. Model Non-Prod in Option B on a 260 hrs/month weekday schedule with SQL Server Developer Edition ($0 license), and nightly ETL on 120 hrs/month.
3. Export a Google Cloud Pricing Calculator-ready Bill of Materials to anatoliacart_calculator_bom.csv (listing every service, SKU/tier, vCPU/RAM/storage, hours/month, and estimated monthly cost).
4. Create executive_summary_cfo_cto.md with a headline TCO comparison table, top 5 savings drivers ranked by monthly dollar impact, an explicit Assumptions / Licensing / Risks table, and a clear note to validate final customer-binding quotes in https://cloud.google.com/products/calculator (or Google Cloud Migration Center for 100+ VM portfolios).
```

### Bonus Challenge *(If You Finish Early!)*
```text
The customer CFO asks: "What if we keep SQL Server 2019 Enterprise via Software Assurance / BYOL on Sole-Tenant Nodes AND run Non-Prod 10 hours/day instead of 12?" Update calculate_tco.py, re-run it to verify exact totals, and summarize the trade-offs in 5 bullets.
```

---
---

# Bölüm 2: Katılımcı Çalışma Kitabı ve Prompt Paketi (Türkçe)

> [!TIP]
> **Bugün İhtiyacınız Olanlar:**
> 1. Atanmış **Gemini Enterprise** lisansına (Standard, Plus veya Pay-as-you-go) sahip kurumsal bilgisayarınız
> 2. Workshop sunucu envanteri dosyası: `sample_kit_list_anatolia_retail.csv`
> 3. İsteğe bağlı (otomatik atama sorarsa): **Google Cloud Project ID** ve **Lisans Bölgesi** (`Global`, `United States` veya `Europe`)

---

## Lab 1 (20 dk): Google Antigravity Masaüstü Uygulaması Kurulumu ve GE Aktivasyonu

> [!IMPORTANT]
> **Bu workshop'ta YALNIZCA Google Antigravity Masaüstü Uygulaması kullanılacaktır.** **Eski bağımsız "Antigravity IDE" uygulamasını KURMAYIN** — bireysel kullanıma yöneliktir ve Gemini Enterprise kapsamında desteklenmez.

### Adım 1.1 — Antigravity Masaüstü Uygulamasını Kurun
1. [antigravity.google/download](https://antigravity.google/download) adresinden işletim sisteminize (**macOS**, **Windows** veya **Linux**) uygun **Antigravity Desktop App** (**v2.41.1 veya üzeri**) kurulum dosyasını indirip kurun.
2. Çalışma klasörünüzü oluşturun ve `sample_kit_list_anatolia_retail.csv` dosyasını içine kopyalayın:
   ```bash
   mkdir -p ~/turkcell-antigravity-lab
   # sample_kit_list_anatolia_retail.csv dosyasını ~/turkcell-antigravity-lab/ içine kopyalayın
   ```
3. **`~/turkcell-antigravity-lab`** klasörünü Antigravity Masaüstü Uygulaması içinde açın.

### Adım 1.2 — Atanmış Gemini Enterprise Lisansınızla Giriş Yapın
1. Karşılama ekranında:
   * **İki buton (`Continue with Google` ve `Use business account`) görüyorsanız:** **Use business account** → **Continue with Google Cloud** seçin. *(Bu ekranda asla `Continue with Google` butonuna tıklamayın!)*
   * **Yeni tekli giriş ekranı görüyorsanız (v2.41.1+):** Kurumsal e-postanızla giriş yapın ve **Your plans** altından kurumunuzun **Gemini Enterprise** planını seçin.
   * **Kurumsal SSO (Workforce Identity Federation / BYOID) kullanılıyorsa:** **Use advanced SSO config** alanını açın, BT'nin paylaştığı sağlayıcı yolunu yapıştırıp giriş yapın.
2. Tarayıcıdaki kimlik doğrulamayı tamamlayın ve istenirse Google Cloud Hizmet Şartları'nı onaylayın.
3. **Select billing model / Select your license** ekranında atanmış **Gemini Enterprise** kartınızı seçin. *(Otomatik görünmezse **Other License** → **Google Cloud Project ID** ve **Region**: `Global`, `United States` veya `Europe` girin.)*

### Adım 1.3 — Doğrulama Kontrol Listesi
* [ ] **Settings > General** altında **Your Plan** alanında `Gemini Enterprise Standard`, `Gemini Enterprise Plus` veya `Gemini Enterprise Pay-as-you-go` ve **`Managed by your organization`** yazdığını doğrulayın.
* [ ] Değişen dosyaları, canlı terminal komutlarını ve Markdown Artifact planlarını takip etmek için **Auxiliary Pane** panelini açın.

---

## Lab 2 (15 dk): Slash (`/`) Komutları ve Auxiliary Pane Alıştırması

### Adım 2.1 — `/` Menüsünü İnceleyin ve `/antigravity-guide` Çalıştırın (5 dk)
**Auxiliary Pane** panelini açın, mesaj kutusuna `/` yazıp komut listesini görün ve **Prompt 2.1**'i çalıştırın:

#### Prompt 2.1 — `/antigravity-guide` Denemesi
```text
/antigravity-guide /grill-me, /plan, /compact komutlarının ve Auxiliary Pane panelinin bulut satış öncesi mühendislerinin hatasız mimari ve TCO teklifleri üretmesine nasıl yardımcı olduğunu 5 kısa maddede Türkçe açıkla.
```

### Adım 2.2 — Dosya Değiştirmeden Salt Okunur `/plan` Önizlemesi (5 dk)
#### Prompt 2.2 — Salt Okunur Plan Önizlemesi
```text
/plan Bu çalışma klasöründeki mevcut dosyaları incele ve henüz hiçbir dosya oluşturmadan veya değiştirmeden on-prem sunucu envanterini analiz etmek için 3 adımlı bir plan öner.
```

### Adım 2.3 — Artifact Planını İnceleyin ve Yerel Python'u Doğrulayın (5 dk)
#### Prompt 2.3 — Ortam Kontrolü
```text
Bu çalışma alanının terminalinde yerel Python sürümünü kontrol et ve Python kullanarak sample_kit_list_anatolia_retail.csv dosyasının sütun başlıklarını ve kesin sunucu sayısını yazdır.
```
* [ ] **Kontrol Noktası:** Auxiliary Pane açık, `/plan` Artifact belgesi incelendi ve Python **16 sunucu** çıktısını doğruladı.

---

## Lab 3 (50 dk): Uygulama — AnadoluPerakende (AnatoliaCart) Mimari ve Maliyet Labı

### Adım 3.1 (10 dk) — Envanter Analizi ve Maliyet Tuzaklarını Yakalama
```text
/grill-me Kıdemli bir Google Cloud Satış Öncesi Mimarı olarak hareket et. sample_kit_list_anatolia_retail.csv dosyasını bir Python betiği yazıp çalıştırarak incele — asla metin içinde zihinden toplama yapma. Önce kesin toplamları (sunucu sayısı, Prod/Non-Prod dağılımı, toplam vCPU, RAM GB, depolama GB) yazdır ve tespit ettiğin tüm right-sizing (düşük CPU/RAM pikleri), veritabanı modernizasyonu, non-prod zamanlama, gece çalışan batch ETL, statik medya depolama israfı ve Microsoft SQL Server / Windows lisanslama (Software Assurance / BYOL dahil) fırsatlarını listele. Ardından mimariye geçmeden önce boyutlandırma varsayımlarımızı netleştirmek için bana 4 hedefli soru sor.
```

### Adım 3.2 (10 dk) — İki Seçenekli Hedef Mimari Tasarımı
```text
/plan Onayladığımız varsayımları kullanarak anatoliacart_architecture_proposal_tr.md dosyasını oluştur:
1. 16 sunucunun tamamı için Seçenek A (europe-west3 Compute Engine üzerinde Hızlı Lift & Shift) ile Seçenek B (Doğru Boyutlandırılmış + Yönetilen Servisler: Cloud Run, GKE Autopilot, Cloud SQL HA, Memorystore Redis HA, Cloud Storage + Cloud CDN + Filestore Basic, zamanlanmış Non-Prod ve ETL) arasında sunucu bazlı eşleştirme tablosu.
2. Compute Engine üzerinde bırakılan iş yükleri (ör. legacy Windows ERP) ve yönetilen servislerin SLA/operasyon faydaları (ör. checkout PostgreSQL için Cloud SQL Enterprise Plus HA %99,99 SLA) için net gerekçeler.
3. Landing Zone güvenliği (Cloud Armor, İstanbul merkez ofise HA VPN, Cloud Monitoring) ve planlanan Google Cloud Türkiye bölgesine geçiş hazırlığı hakkında kısa bir bölüm.
```

### Adım 3.3 (10 dk) — Katmanlı Mimari Diyagramı
```text
Seçenek B için architecture_option_b.md dosyasında 5 net katmanlı (Edge & Security, Hybrid Connectivity, Application Tier, Data & Storage Tier, Non-Prod & Operations) bir Mermaid mimari diyagramı oluştur.
```

### Adım 3.4 (15 dk) — Python ile Doğrulanmış TCO ve Pricing Calculator BOM Çıktısı
```text
Şimdi finansal karşılaştırmayı ve müşteri teslimat dosyalarını oluştur:
1. europe-west3 örnek liste fiyatlarıyla calculate_tco.py betiğini yazıp çalıştır; Seçenek A ve B için On-Demand, 1 Yıllık CUD ve 3 Yıllık CUD aylık/yıllık USD maliyetlerini hesapla.
2. Fiyatlandırma kuralları: CUD indirimlerini YALNIZCA CUD kapsamındaki hesaplama (compute) maliyetlerine uygula — Windows/SQL Server lisanslarına veya standart depolamaya uygulama. Seçenek B'de Non-Prod sunucularını ayda 260 saat çalışma planı ve SQL Server Developer Edition ($0 lisans) ile, gece ETL sunucusunu ayda 120 saat olarak modelle.
3. Google Cloud Pricing Calculator için hazır anatoliacart_calculator_bom.csv (BOM) dosyasını üret.
4. executive_summary_cfo_cto_tr.md dosyasında yönetici özeti, aylık dolar etkisine göre sıralı en büyük 5 tasarruf kalemi, Varsayımlar/Lisanslama/Riskler tablosu ve nihai müşteri tekliflerinin https://cloud.google.com/products/calculator (veya 100+ VM projelerinde Google Cloud Migration Center) üzerinden doğrulanması notunu ekle.
```

### Bonus Görev *(Erken Bitirenler İçin!)*
```text
Müşteri CFO'su şunu sordu: "SQL Server 2019 Enterprise lisanslarımızı Software Assurance / BYOL ile Sole-Tenant Nodes üzerinde kullanıp Non-Prod sunucularını günde 12 saat yerine 10 saat çalıştırsak toplam maliyet nasıl değişir?" calculate_tco.py dosyasını güncelleyip çalıştır ve artı/eksilerini 5 maddede özetle.
```
