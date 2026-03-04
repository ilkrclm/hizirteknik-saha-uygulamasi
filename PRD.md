# PRD: Hızır Teknik — Saha Takip & Rapor Uygulaması

**Versiyon:** 1.0.0
**Tarih:** 04 Mart 2026
**Hazırlayan:** İlker Çalım
**Durum:** Final Draft

---

## 1. EXECUTIVE SUMMARY

Hızır Teknik, çok disiplinli teknik servis hizmetleri sunan bir usta/firma için geliştirilecek **mobil öncelikli PWA uygulamasıdır.** Uygulama; saha teknisyeninin günlük iş akışını — periyodik bakım, arıza tespiti, acil servis — uçtan uca dijitalleştirmeyi, AI destekli checklist ve arıza analizi ile sahada hızlı karar almayı, otomatik PDF rapor üretimi ve WhatsApp paylaşımını hedefler.

### Temel Problemler

- Bakım ziyaretlerinde gözlem, ölçüm ve öneriler kağıda veya hafızaya alınıyor → kayıp riski yüksek
- Arıza tespiti ve yapılacak iş kararları anlık not alınamıyor
- Müşteri bazlı iş geçmişi ve gelir takibi yapılamıyor
- Raporlar manuel hazırlanıyor, zaman kaybı yaşanıyor

### Çözüm

Sesli giriş + AI destekli, offline çalışabilen, otomatik rapor üreten saha uygulaması.

---

## 2. HEDEF KULLANICI

| Özellik                | Detay                                    |
| ---------------------- | ---------------------------------------- |
| **Birincil Kullanıcı** | Tek teknisyen / usta (İbrahim Bey)       |
| **Kullanım Ortamı**    | Saha (bina, kazan dairesi, teknik hacim) |
| **Cihaz**              | Android/iOS telefon öncelikli            |
| **Bağlantı**           | Zaman zaman offline çalışma zorunlu      |
| **Teknik Yetkinlik**   | Orta düzey — sade UI kritik              |
| **Gelecek**            | Ekip çalışması altyapısı hazır olacak    |

---

## 3. KAPSAM & HİZMET KATEGORİLERİ

Uygulama aşağıdaki tüm hizmet tiplerini kapsar:

### 3.1 Ana Hizmet Kategorileri

```
SERVICE_CATEGORIES = [
  {
    id: "elektrik_tesisati",
    label: "Elektrik Tesisatı",
    icon: "⚡",
    subcategories: [
      "Elektrik Arıza Tespiti & Onarımı",
      "Kaçak Akım Rölesi Montajı",
      "Şalter Montaj ve Değişimi",
      "Sigorta Kutusu Yenileme",
      "Tesisat Kabloları Yenileme",
      "Priz ve Anahtar Değişimi",
      "LED Aydınlatma Sistemleri",
      "Aydınlatma Tesisatı",
      "Spot / Avize / Dimmer Montajı",
      "Sensör Montajı",
      "Jeneratör Bağlantısı",
      "Elektrik Sayacı Montajı",
      "Zayıf Akım Tesisatı",
      "Kablo Kanalı Döşeme"
    ]
  },
  {
    id: "iklimlendirme_isitma",
    label: "İklimlendirme ve Isıtma",
    icon: "🔥",
    subcategories: [
      "Kazan Dairesi Bakım ve Onarımı",
      "Kaskad Sistemi Periyodik / Yıllık Bakım",
      "Kombi Montaj, Tamir ve Bakımı",
      "Merkezi Kalorifer Sistemi Kurulumu ve Bakımı",
      "Çift Yönlü İlaçlı Petek Temizliği",
      "Radyatör Montaj ve Değişimi",
      "Klima Montaj, Söküm ve Bakımı",
      "Isı İstasyonu Kurulum ve Bakımı",
      "Brülör Bakım ve Tamiri",
      "Yerden Isıtma Sistemi",
      "Otomasyon Sistemi Kurulumu",
      "Gaz Kaçağı Tespiti ve Onarımı",
      "Sıcak Su Sistemi Kurulumu",
      "Tesisat İzolasyonu"
    ]
  },
  {
    id: "su_tesisat",
    label: "Su ve Tesisat Sistemleri",
    icon: "🚿",
    subcategories: [
      "Su Deposu Periyodik Bakımı (Aylık/Yıllık)",
      "Hidrofor Sistemi Periyodik Bakımı (Aylık/Yıllık)",
      "Basınç Testi ve Kontrol",
      "Termal Kamera ile Kaçak Tespiti",
      "Tıkanıklık Açma",
      "Rögar ve Kanal Temizliği",
      "Tesisat Yenileme ve Tadilat",
      "Musluk, Batarya, Lavabo, Klozet Montajı",
      "Duşakabin Kurulumu",
      "Yağmur Suyu Drenajı"
    ]
  },
  {
    id: "havuz_sistemleri",
    label: "Havuz Sistemleri",
    icon: "🏊",
    subcategories: [
      "Havuz Kurulumu",
      "Havuz Periyodik Bakımı ve Temizliği",
      "Havuz Teknik Servisi ve Arıza"
    ]
  }
]
```

### 3.2 İş Tipleri

| Kod         | Tip             | Açıklama                  | Öncelik   |
| ----------- | --------------- | ------------------------- | --------- |
| `periodic`  | Periyodik Bakım | Sözleşmeli, takvime bağlı | Normal    |
| `fault`     | Arıza & Onarım  | Çağrı bazlı, tek seferlik | Normal    |
| `emergency` | Acil Servis     | Çağrı bazlı, öncelikli    | 🔴 Yüksek |
| `oneoff`    | Tekil İş        | Kurulum, tadilat, montaj  | Normal    |

---

## 4. KULLANICI HİKAYELERİ (USER STORIES)

### 4.1 Müşteri & Sözleşme Yönetimi

```
US-01: Teknisyen olarak yeni müşteri ekleyebilmeliyim;
        ad, adres, telefon, müşteri tipi bilgileriyle.

US-02: Müşteriye sözleşme bağlayabilmeliyim;
        kategori, periyot (aylık/yıllık), ücret ve tarih aralığıyla.

US-03: Bir müşterinin hem sözleşmeli bakımı
        hem de arıza çağrısı olabilmeli, bunlar ayrı iş kayıtları olmalı.

US-04: Sözleşme süresi dolmak üzere olduğunda
        uygulama beni uyarmalı.
```

### 4.2 Periyodik Bakım

```
US-05: Bakıma gittiğimde ilgili müşteriyi ve sözleşmeyi seçip
        yeni bakım kaydı açabilmeliyim.

US-06: Bakım kategorisini ve sistem detaylarını sesli anlatınca
        AI otomatik checklist oluşturmalı.

US-07: Checklist maddelerini teker teker işaretleyebilmeli,
        ölçüm değeri girebilmeli, fotoğraf ekleyebilmeliyim.

US-08: Açıklama, Düşünceler, Tavsiyeler, Tespit Edilen Sorunlar
        alanlarını sesli konuşarak doldurabilirim.

US-09: Bakım tamamlandığında PDF rapor oluşturup
        WhatsApp ile müşteriye gönderebilmeliyim.
```

### 4.3 Arıza & Acil Servis

```
US-10: Müşteri aradığında hızlıca yeni arıza kaydı açabilmeliyim.

US-11: Acil servisi normal arızadan ayırt edebilmeli,
        acil kayıtlar kırmızı/öncelikli görünmeli.

US-12: Sahada arıza tespitimi sesli girebilmeli,
        AI bana olası nedenler, yapılacak işler
        ve gerekli malzeme listesi önerebilmeli.

US-13: Malzeme ve ekipmanları kütüphaneden seçebilmeli
        ya da manuel ekleyebilmeliyim.

US-14: İşçilik + malzeme + acil farkı ayrı ayrı girilip
        toplam otomatik hesaplanmalı.

US-15: İş tamamlandığında PDF oluşturup WhatsApp'a gönderebilmeliyim.
```

### 4.4 Arşiv & Raporlama

```
US-16: Geçmiş işleri müşteri adı, tarih, iş tipi,
        kategori ile filtreleyip arayabilmeliyim.

US-17: Bir müşteriye tıklayınca o müşteriye yapılan
        tüm işleri, toplam cirosunu görebilmeliyim.

US-18: Aylık ve yıllık gelir özetini görebilmeliyim.

US-19: Dashboard'da bugünkü ve bekleyen işleri görebilmeliyim.
```

---

## 5. FONKSİYONEL GEREKSİNİMLER

### 5.1 Auth Modülü

- Tek kullanıcı, PIN veya şifre ile giriş
- Oturum kalıcı (her açılışta giriş istemez)
- İleride çok kullanıcı / ekip için Supabase Auth altyapısı hazır olacak

### 5.2 Müşteri Modülü

| Alan           | Tip                                   | Zorunlu |
| -------------- | ------------------------------------- | ------- |
| Ad / Firma Adı | text                                  | ✅      |
| Yetkili Kişi   | text                                  | ❌      |
| Telefon        | text                                  | ✅      |
| Adres          | text                                  | ✅      |
| Müşteri Tipi   | enum: site_yonetimi, bireysel, isyeri | ✅      |
| Notlar         | text                                  | ❌      |

### 5.3 Sözleşme Modülü

| Alan             | Tip                              | Zorunlu |
| ---------------- | -------------------------------- | ------- |
| Müşteri          | relation                         | ✅      |
| Başlık           | text                             | ✅      |
| Kategori         | enum (service categories)        | ✅      |
| Periyot          | enum: monthly, yearly, quarterly | ✅      |
| Ücret            | decimal                          | ✅      |
| Başlangıç Tarihi | date                             | ✅      |
| Bitiş Tarihi     | date                             | ✅      |
| Durum            | enum: active, passive, expired   | ✅      |
| Notlar           | text                             | ❌      |

### 5.4 İş (Job) Modülü

#### 5.4.1 Ortak Alanlar (Tüm iş tipleri)

| Alan              | Tip                                      | Zorunlu |
| ----------------- | ---------------------------------------- | ------- |
| Müşteri           | relation                                 | ✅      |
| Sözleşme          | relation (nullable)                      | ❌      |
| İş Tipi           | enum: periodic, fault, emergency, oneoff | ✅      |
| Kategori          | enum (service categories)                | ✅      |
| Alt Kategori      | text                                     | ✅      |
| Başlık            | text                                     | ✅      |
| Durum             | enum: open, in_progress, done, invoiced  | ✅      |
| Planlanan Tarih   | datetime                                 | ✅      |
| Tamamlanma Tarihi | datetime                                 | ❌      |
| Açıklama          | text (STT destekli)                      | ❌      |
| Düşünceler        | text (STT destekli)                      | ❌      |
| Tavsiyeler        | text (STT destekli)                      | ❌      |
| Fotoğraflar       | file[]                                   | ❌      |
| İşçilik Ücreti    | decimal                                  | ❌      |
| Toplam Malzeme    | decimal (auto)                           | ❌      |
| Acil Fark Ücreti  | decimal                                  | ❌      |
| Genel Toplam      | decimal (auto)                           | ❌      |
| Ödeme Durumu      | enum: pending, paid, overdue             | ✅      |

#### 5.4.2 Periyodik Bakıma Özel Alanlar

| Alan                    | Tip                 |
| ----------------------- | ------------------- |
| AI Checklist (üretilen) | jsonb               |
| Checklist Yanıtları     | jsonb               |
| Tespit Edilen Sorunlar  | text (STT destekli) |

#### 5.4.3 Arıza/Acil'e Özel Alanlar

| Alan                | Tip                 |
| ------------------- | ------------------- |
| Arıza Tespiti       | text (STT destekli) |
| AI Analiz Sonucu    | jsonb               |
| Yapılan İş          | text (STT destekli) |
| Kullanılan Cihazlar | text                |

### 5.5 Malzeme & İş Kalemleri

```
Her iş kaydına bağlı, n adet kalem eklenebilir:
- Kalem tipi: material | equipment | labor
- Ad, miktar, birim (adet/mt/kg/lt), birim fiyat
- Toplam otomatik hesaplanır
- Kütüphaneden seçim veya manuel giriş
```

### 5.6 Fotoğraf Modülü

- Her iş kaydına birden fazla fotoğraf eklenebilir
- Fotoğraf kameradan çekilebilir veya galeriden seçilebilir
- Her fotoğrafa açıklama (caption) eklenebilir
- Checklist maddesine özel fotoğraf bağlanabilir
- Supabase Storage'da saklanır
- Offline modda cihazda bekler, bağlantı gelince sync olur

### 5.7 PDF Rapor Modülü

#### Rapor Bölümleri

```
┌─────────────────────────────────────┐
│  [LOGO]   HİZIR TEKNİK              │
│           Adres | Tel | Tarih       │
├─────────────────────────────────────┤
│  MÜŞTERİ BİLGİLERİ                 │
│  Müşteri adı, adres, yetkili        │
├─────────────────────────────────────┤
│  İŞ BİLGİLERİ                      │
│  Tip, kategori, tarih, iş no        │
├─────────────────────────────────────┤
│  KONTROL LİSTESİ (Periyodik için)   │
│  ✅ Madde 1 → Değer                 │
│  ✅ Madde 2 → Değer                 │
├─────────────────────────────────────┤
│  AÇIKLAMA                           │
│  DÜŞÜNCELER                         │
│  TAVSİYELER                         │
│  TESPİT EDİLEN SORUNLAR             │
├─────────────────────────────────────┤
│  FOTOĞRAFLAR (grid)                 │
├─────────────────────────────────────┤
│  MALİYET TABLOSU                    │
│  İşçilik | Malzeme | Acil Fark      │
│  TOPLAM: ₺___                       │
├─────────────────────────────────────┤
│  Ödeme Durumu | İmza Alanı          │
└─────────────────────────────────────┘
```

### 5.8 AI Modülü

#### 5.8.1 Checklist Üretici

```
SYSTEM PROMPT:
Sen 25 yıllık deneyimli bir teknik servis uzmanısın.
Kullanıcının anlattığı sistem ve bakım bilgilerine göre
profesyonel, sahada kullanılabilir bir kontrol listesi oluştur.

Her checklist maddesi şu JSON formatında olsun:
{
  "id": "unique_id",
  "title": "Kontrol adı",
  "type": "measurement | visual | operation | test",
  "unit": "bar | A | V | °C | Hz | null",
  "expected_range": "min-max veya null",
  "required": true | false,
  "note": "varsa açıklama"
}

Kullanıcı Girdisi: {user_voice_input}
Kategori: {category}
Alt Kategori: {subcategory}
Önceki Bakım Notu: {previous_job_notes}
```

#### 5.8.2 Arıza Analiz

```
SYSTEM PROMPT:
Sen 25 yıllık deneyimli bir teknik servis uzmanısın.
Teknisyenin sahada yaptığı arıza tespitine göre analiz yap.

Şu JSON formatında döndür:
{
  "possible_causes": [
    { "rank": 1, "cause": "...", "probability": "high|medium|low" }
  ],
  "action_plan": [
    { "step": 1, "action": "..." }
  ],
  "required_materials": [
    { "name": "...", "quantity": "...", "unit": "..." }
  ],
  "required_tools": ["..."],
  "estimated_duration": "... saat",
  "safety_warnings": ["..."]
}

Arıza Tespiti: {fault_description}
Kategori: {category}
Sistem Detayı: {system_detail}
```

### 5.9 Speech-to-Text Modülü

- **Birincil:** Web Speech API (tarayıcı native, ücretsiz, online)
- **Yedek:** OpenAI Whisper API (daha doğru, özellikle teknik terimler için)
- Dil: Türkçe (`tr-TR`)
- Her metin alanının yanında 🎤 mikrofon butonu
- Kayıt sırasında görsel geri bildirim (dalga animasyonu)
- Metin düzenlenebilir (STT sonrası elle düzeltme)
- Checklist başlatma: Sesli anlatım → AI'a gönder → Checklist üret

### 5.10 Offline Modül

- Uygulama tamamen offline açılabilir (PWA Service Worker)
- Offline'da oluşturulan/güncellenen kayıtlar IndexedDB'de (Dexie.js) bekler
- İnternet gelince otomatik Supabase'e sync olur
- Sync durumu kullanıcıya gösterilir (bekleyen X kayıt)
- Fotoğraflar offline'da cihazda bekler, sync'te upload edilir
- Conflict resolution: Son yazılan kazanır (single user)

---

## 6. FONKSİYONEL OLMAYAN GEREKSİNİMLER

| Gereksinim          | Detay                                               |
| ------------------- | --------------------------------------------------- |
| **Performans**      | İlk yükleme < 3 sn, sayfa geçişleri < 300ms         |
| **Offline**         | Tüm core özellikler internet olmadan çalışmalı      |
| **Güvenlik**        | Supabase RLS aktif, tüm veriler kullanıcıya özel    |
| **Responsive**      | Mobile-first, 320px'den itibaren                    |
| **PWA**             | Installable, splash screen, app icon                |
| **Erişilebilirlik** | Büyük dokunma hedefleri (min 44px), okunabilir font |
| **Veri Yedek**      | Supabase otomatik backup                            |

---

## 7. TEKNİK MİMARİ

### 7.1 Stack

| Katman         | Teknoloji                 | Versiyon | Neden                          |
| -------------- | ------------------------- | -------- | ------------------------------ |
| **Framework**  | React                     | 18+      | Ekosistem, PWA uyumu           |
| **Build**      | Vite                      | 5+       | Hızlı geliştirme               |
| **PWA**        | Vite PWA Plugin + Workbox | Latest   | Offline, install               |
| **UI Library** | shadcn/ui                 | Latest   | Accessible, customizable       |
| **Styling**    | Tailwind CSS              | 3+       | Mobile-first utility           |
| **State**      | Zustand                   | 4+       | Basit, offline uyumlu          |
| **Offline DB** | Dexie.js                  | 3+       | IndexedDB wrapper              |
| **Backend**    | Supabase                  | Latest   | DB + Auth + Storage + Realtime |
| **AI**         | OpenAI GPT-4o             | Latest   | Checklist + Arıza analiz       |
| **STT**        | Web Speech API + Whisper  | -        | Sesli giriş                    |
| **PDF**        | @react-pdf/renderer       | Latest   | Rapor üretimi                  |
| **Router**     | React Router              | 6+       | SPA routing                    |
| **Forms**      | React Hook Form + Zod     | Latest   | Validasyon                     |
| **Date**       | date-fns                  | Latest   | Tarih işlemleri                |

### 7.2 Proje Klasör Yapısı

```
src/
├── app/                    # Route sayfaları
│   ├── dashboard/
│   ├── customers/
│   ├── contracts/
│   ├── jobs/
│   ├── archive/
│   └── settings/
│
├── components/
│   ├── ui/                 # shadcn base components
│   ├── layout/             # Header, Nav, Layout
│   ├── customers/          # CustomerCard, CustomerForm
│   ├── contracts/          # ContractCard, ContractForm
│   ├── jobs/               # JobCard, JobForm, Checklist
│   ├── ai/                 # AIChecklist, FaultAnalysis
│   ├── stt/                # VoiceInput component
│   ├── pdf/                # PDFTemplate
│   └── shared/             # PhotoUpload, PriceTable
│
├── hooks/
│   ├── useVoiceInput.ts    # STT hook
│   ├── useAI.ts            # OpenAI hook
│   ├── useOfflineSync.ts   # Dexie ↔ Supabase sync
│   ├── useCamera.ts        # Fotoğraf çekme
│   └── usePDF.ts           # PDF üretme
│
├── lib/
│   ├── supabase.ts         # Supabase client
│   ├── dexie.ts            # Offline DB schema
│   ├── openai.ts           # AI client
│   ├── prompts.ts          # AI system prompts
│   └── pdf-templates.ts    # PDF şablonları
│
├── stores/
│   ├── authStore.ts
│   ├── customerStore.ts
│   ├── jobStore.ts
│   └── syncStore.ts
│
├── types/
│   └── index.ts            # Tüm TypeScript tipleri
│
└── utils/
    ├── formatters.ts       # Para, tarih formatlama
    ├── validators.ts       # Form validasyonları
    └── whatsapp.ts         # WhatsApp deep link
```

### 7.3 Veritabanı Şeması (Supabase / PostgreSQL)

```sql
-- =====================
-- CUSTOMERS
-- =====================
CREATE TABLE customers (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name        TEXT NOT NULL,
  contact     TEXT,
  phone       TEXT NOT NULL,
  address     TEXT NOT NULL,
  type        TEXT CHECK (type IN ('site_yonetimi','bireysel','isyeri')) NOT NULL,
  notes       TEXT,
  created_at  TIMESTAMPTZ DEFAULT NOW(),
  updated_at  TIMESTAMPTZ DEFAULT NOW()
);

-- =====================
-- CONTRACTS
-- =====================
CREATE TABLE contracts (
  id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  customer_id  UUID REFERENCES customers(id) ON DELETE CASCADE,
  title        TEXT NOT NULL,
  category     TEXT NOT NULL,
  subcategory  TEXT,
  period       TEXT CHECK (period IN ('monthly','yearly','quarterly')) NOT NULL,
  price        DECIMAL(10,2) NOT NULL,
  start_date   DATE NOT NULL,
  end_date     DATE NOT NULL,
  status       TEXT CHECK (status IN ('active','passive','expired')) DEFAULT 'active',
  notes        TEXT,
  created_at   TIMESTAMPTZ DEFAULT NOW(),
  updated_at   TIMESTAMPTZ DEFAULT NOW()
);

-- =====================
-- JOBS
-- =====================
CREATE TABLE jobs (
  id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  customer_id         UUID REFERENCES customers(id) ON DELETE CASCADE,
  contract_id         UUID REFERENCES contracts(id) ON DELETE SET NULL,
  job_type            TEXT CHECK (job_type IN ('periodic','fault','emergency','oneoff')) NOT NULL,
  category            TEXT NOT NULL,
  subcategory         TEXT NOT NULL,
  title               TEXT NOT NULL,
  status              TEXT CHECK (status IN ('open','in_progress','done','invoiced')) DEFAULT 'open',
  scheduled_date      TIMESTAMPTZ NOT NULL,
  completed_date      TIMESTAMPTZ,
  -- Rapor alanları
  description         TEXT,
  thoughts            TEXT,
  recommendations     TEXT,
  findings            TEXT,
  action_taken        TEXT,
  used_devices        TEXT,
  -- AI verileri
  ai_checklist        JSONB,
  checklist_data      JSONB,
  ai_fault_analysis   JSONB,
  -- Fiyatlandırma
  labor_price         DECIMAL(10,2) DEFAULT 0,
  material_total      DECIMAL(10,2) DEFAULT 0,
  emergency_fee       DECIMAL(10,2) DEFAULT 0,
  total_price         DECIMAL(10,2) DEFAULT 0,
  payment_status      TEXT CHECK (payment_status IN ('pending','paid','overdue')) DEFAULT 'pending',
  -- Meta
  created_at          TIMESTAMPTZ DEFAULT NOW(),
  updated_at          TIMESTAMPTZ DEFAULT NOW()
);

-- =====================
-- JOB ITEMS (Malzeme/Ekipman)
-- =====================
CREATE TABLE job_items (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  job_id      UUID REFERENCES jobs(id) ON DELETE CASCADE,
  item_type   TEXT CHECK (item_type IN ('material','equipment','labor')) NOT NULL,
  name        TEXT NOT NULL,
  quantity    DECIMAL(10,3) NOT NULL DEFAULT 1,
  unit        TEXT NOT NULL DEFAULT 'adet',
  unit_price  DECIMAL(10,2) NOT NULL DEFAULT 0,
  total_price DECIMAL(10,2) GENERATED ALWAYS AS (quantity * unit_price) STORED,
  created_at  TIMESTAMPTZ DEFAULT NOW()
);

-- =====================
-- JOB PHOTOS
-- =====================
CREATE TABLE job_photos (
  id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  job_id            UUID REFERENCES jobs(id) ON DELETE CASCADE,
  checklist_item_id TEXT,
  storage_path      TEXT NOT NULL,
  url               TEXT NOT NULL,
  caption           TEXT,
  taken_at          TIMESTAMPTZ DEFAULT NOW()
);

-- =====================
-- MATERIALS LIBRARY
-- =====================
CREATE TABLE materials (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name          TEXT NOT NULL,
  unit          TEXT NOT NULL DEFAULT 'adet',
  default_price DECIMAL(10,2) DEFAULT 0,
  category      TEXT,
  created_at    TIMESTAMPTZ DEFAULT NOW()
);

-- =====================
-- PAYMENTS
-- =====================
CREATE TABLE payments (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  job_id      UUID REFERENCES jobs(id) ON DELETE CASCADE,
  customer_id UUID REFERENCES customers(id) ON DELETE CASCADE,
  amount      DECIMAL(10,2) NOT NULL,
  method      TEXT CHECK (method IN ('nakit','havale','kart')) NOT NULL,
  paid_at     TIMESTAMPTZ DEFAULT NOW(),
  notes       TEXT
);

-- =====================
-- INDEXES
-- =====================
CREATE INDEX idx_jobs_customer ON jobs(customer_id);
CREATE INDEX idx_jobs_status ON jobs(status);
CREATE INDEX idx_jobs_type ON jobs(job_type);
CREATE INDEX idx_jobs_scheduled ON jobs(scheduled_date);
CREATE INDEX idx_contracts_customer ON contracts(customer_id);
CREATE INDEX idx_contracts_status ON contracts(status);
```

### 7.4 Offline Sync Mimarisi

```
[KULLANICI AKSİYONU]
        ↓
[Dexie.js - IndexedDB]  ← Her zaman önce buraya yaz
        ↓
[Sync Engine]
  - Online mı? → Supabase'e gönder → Dexie'yi güncelle
  - Offline mı? → Kuyrukta beklet (sync_queue tablosu)
        ↓
[Bağlantı gelince]
  - Kuyruktaki işlemleri sırayla Supabase'e gönder
  - Başarılı → Dexie'de sync_status = 'synced'
  - Hatalı → Retry logic (3 deneme)
```

---

## 8. EKRAN AKIŞI & UX KURALLARI

### 8.1 Navigation Yapısı

```
Bottom Navigation Bar (Mobil):
  🏠 Ana Sayfa | 👥 Müşteriler | 🔧 İşler | 📁 Arşiv | ⚙️ Ayarlar
```

### 8.2 Ana Sayfa (Dashboard)

```
┌─────────────────────────────┐
│ 🌅 Günaydın, İbrahim Bey      │
│ 4 Mart 2026, Çarşamba       │
├─────────────────────────────┤
│ [🚨 YENİ ACİL] [+ YENİ İŞ] │  ← Floating Action Buttons
├─────────────────────────────┤
│ 📅 BUGÜNKÜ İŞLER (3)        │
│ ┌─────────────────────────┐ │
│ │ 🔴 ACİL - Hidrofor      │ │
│ │ Site A • 09:00          │ │
│ └─────────────────────────┘ │
│ ┌─────────────────────────┐ │
│ │ 📋 Bakım - Kazan Dairesi│ │
│ │ Site B • 14:00          │ │
│ └─────────────────────────┘ │
├─────────────────────────────┤
│ ⏳ BEKLEYEN İŞLER (2)       │
├─────────────────────────────┤
│ 💰 MART 2026 GELİR          │
│ ₺ 12.450 / 8 iş             │
└─────────────────────────────┘
```

### 8.3 Yeni İş Oluşturma — Akış Kuralları

- **Acil Servis** → Kırmızı tema, minimum alan, hızlı kayıt önce → detay sonra
- **Periyodik Bakım** → Sözleşmeden müşteri otomatik dolar, AI checklist zorunlu adım
- **Arıza** → Arıza tespiti STT ile girilir, AI analiz opsiyonel ama önerilen
- Her formda **"Taslak Kaydet"** butonu — veri kaybı olmasın

### 8.4 UX Kuralları

- Minimum yazı, maksimum dokunma
- Her kritik aksiyon için onay dialogu
- Hata mesajları Türkçe ve anlaşılır
- Yükleme durumları her zaman gösterilmeli
- Offline badge: Sağ üstte turuncu "Çevrimdışı" göstergesi
- Sync badge: "X kayıt bekliyor" göstergesi

---

## 9. PDF RAPOR ŞEKLİ

### 9.1 Rapor Tipleri

| Tip                    | Tetikleyici      | İçerik                                               |
| ---------------------- | ---------------- | ---------------------------------------------------- |
| Periyodik Bakım Raporu | Bakım tamamlandı | Checklist + Açıklama + Tavsiyeler + Fotoğraf + Fiyat |
| Arıza Servis Raporu    | Arıza kapatıldı  | Tespit + Yapılan İş + Malzeme + Fiyat                |
| Acil Servis Raporu     | Acil kapatıldı   | Tespit + Yapılan İş + Malzeme + Acil Fark + Fiyat    |

### 9.2 WhatsApp Paylaşım

```javascript
// PDF oluştur → Blob → Share API
const shareViaWhatsApp = async (pdfBlob, customerPhone) => {
  if (navigator.share) {
    await navigator.share({
      files: [new File([pdfBlob], 'rapor.pdf', { type: 'application/pdf' })],
      title: 'Hızır Teknik Servis Raporu',
    })
  } else {
    // Fallback: WhatsApp deep link
    window.open(`https://wa.me/90${customerPhone}`)
  }
}
```

---

## 10. OFFLINE DAVRANIŞ KURALLARI:

- AI gerektiren işlem tetiklendiğinde →
  "Bağlantı yok" uyarısı göster
- "Şablondan devam et" seçeneği sun
- Online olunca "AI ile yeniden analiz et"
  butonu göster
- Checklist önceden üretildiyse →
  offline'da sorunsuz kullanılabilir

---

## 11. GELİŞTİRME FAZLARI

| Faz               | Kapsam                                            | Öncelik   |
| ----------------- | ------------------------------------------------- | --------- |
| **Faz 1** — Temel | Auth, Müşteri CRUD, Sözleşme CRUD, Temel İş Kaydı | 🔴 Kritik |
| **Faz 2** — Saha  | Checklist UI, Fotoğraf, STT entegrasyonu          | 🔴 Kritik |
| **Faz 3** — AI    | GPT-4o checklist üretici, arıza analiz            | 🟠 Yüksek |
| **Faz 4** — Rapor | PDF üretimi, WhatsApp paylaşım                    | 🟠 Yüksek |
| **Faz 5** — Arşiv | Gelişmiş arama, filtre, gelir raporları           | 🟡 Orta   |
| **Faz 6** — PWA   | Offline sync, push notification, install prompt   | 🟡 Orta   |
| **Faz 7** — Ekip  | Çok kullanıcı, rol yönetimi                       | 🔵 Düşük  |

---

## 12. ORTAM DEĞİŞKENLERİ

```env
# Supabase
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=

# OpenAI
VITE_OPENAI_API_KEY=

# App
VITE_APP_NAME=Hızır Teknik
VITE_APP_VERSION=1.0.0
VITE_COMPANY_NAME=Hızır Teknik
VITE_COMPANY_PHONE=05327751250
VITE_COMPANY_ADDRESS=Şehit Osman Avcı Mh. 1404 Cd. Vera City 2/122 Eryaman, Etimesgut / ANKARA
```

---

## 13. BAŞARILI ÜRÜN KRİTERLERİ (Definition of Done)

```
✅ Müşteri eklenebilir, düzenlenebilir, silinebilir
✅ Sözleşme oluşturulabilir ve müşteriye bağlanabilir
✅ 4 iş tipi (periodic, fault, emergency, oneoff) oluşturulabilir
✅ Sesli giriş tüm metin alanlarında çalışır
✅ AI checklist üretir ve kullanıcı doldurabilir
✅ AI arıza analizi yapar
✅ Fotoğraf eklenebilir (kamera + galeri)
✅ PDF rapor oluşturulabilir
✅ PDF WhatsApp ile paylaşılabilir
✅ Offline çalışır, sync olur
✅ Arşiv aranabilir ve filtrelenebilir
✅ Dashboard bugünkü işleri gösterir
✅ Gelir özeti görülebilir
✅ PWA olarak telefona kurulabilir
```

---

> **Bu PRD, uygulamanın tüm iş mantığını, teknik mimarisini, veri modelini ve UX kurallarını kapsamaktadır. Geliştirmeye Faz 1'den başlanmalı, her faz tamamlandıktan sonra bir sonrakine geçilmelidir. Herhangi bir LLM veya geliştirici bu dökümanı okuyarak uygulamayı sıfırdan inşa edebilir.**
