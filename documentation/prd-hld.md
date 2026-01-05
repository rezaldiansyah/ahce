# 📑 Project Documentation: AI-Driven Hyper-Local Content Engine (AHCE)
**Version:** 4.0 (Enhanced Baseline)  
**Project Lead:** Reza Aldiansyah, PMP  
**Status:** Inception Phase  
**Budget Constraint:** Max $10/Month (Operating Expense)  
**Last Updated:** 2026-01-05

---

## 1. Product Requirement Document (PRD) v4.0

### 1.1 Business Objective
Mengotomatisasi produksi dan distribusi konten media sosial untuk **5 akun bisnis** dengan biaya operasional minimal namun tetap menjaga kualitas kurasi manusia (*Human-in-the-loop*).

### 1.2 Managed Accounts (Phase 1)
| No | Account | Niche | Platform |
|----|---------|-------|----------|
| 1 | **jalanharamain** | Umroh & Haji Travel | Instagram, Facebook |
| 2 | **shifr.asia** | Tech & Innovation | Instagram, LinkedIn |
| 3 | **umrohkomunitas** | Islamic Community | Instagram, Facebook |
| 4 | **bizzup.id** | Business & Startup | Instagram, TikTok |
| 5 | **sohibot** | AI & Automation | Instagram, Twitter/X |

> **Note:** Fitur hyper-local untuk direktori UMKM (DepokPedia, TangselHub, BalikpapanLocal) dijadwalkan untuk **Fase 2 setelah Maret 2026**.

### 1.3 Phased Distribution Strategy
Untuk memitigasi risiko pemblokiran akun dan kerumitan birokrasi API Meta, distribusi dilakukan secara bertahap:

| Fase | Timeline | Strategy |
|------|----------|----------|
| **Fase 1 (Pilot)** | Jan-Feb 2026 | Pengiriman draf konten ke **Telegram Bot Admin**. Posting manual/semi-auto. |
| **Fase 2 (Growth)** | Mar-Apr 2026 | Implementasi **Long-lived User Access Token** untuk posting otomatis. |
| **Fase 3 (Scale)** | Mei 2026+ | Pengajuan Meta *Business Verification* + hyper-local content feature. |

### 1.4 Posting Schedule Strategy
**Target:** 2-3 posts/day/account = **10-15 posts/day total**

| Time Slot | Jam (WIB) | Rationale |
|-----------|-----------|-----------|
| **Morning** | 07:00 - 09:00 | Commute time, high mobile usage |
| **Lunch** | 12:00 - 13:00 | Break time engagement |
| **Evening** | 19:00 - 21:00 | Peak social media hours |

### 1.5 Key Functional Requirements

#### 1.5.1 Super Admin Dashboard
| Feature | Description | Priority |
|---------|-------------|----------|
| **Account Manager** | CRUD untuk 5 akun, termasuk credentials & brand voice | P0 |
| **Context Prompt CRUD** | Instruksi gaya bahasa per akun | P0 |
| **Approval Queue** | Review/edit draf sebelum tayang (single approver workflow) | P0 |
| **Content Calendar** | Penjadwalan visual per minggu/bulan | P0 |
| **Social Token Manager** | Monitor status koneksi API Meta/Twitter | P1 |
| **Unified Inbox** | Reply komentar dengan draf AI | P1 |
| **Analytics Dashboard** | Tracking engagement & growth metrics | P1 |

#### 1.5.2 Production Engine (AHCE)
| Feature | Description | Priority |
|---------|-------------|----------|
| **Trend Scraper** | Riset trending topics per niche | P0 |
| **AI Caption Generator** | Produksi teks dengan Groq (Llama 3 / DeepSeek-V3) | P0 |
| **AI Image Generator** | Produksi visual dengan Together.ai (Flux.1) | P0 |
| **Auto-Watermark** | Logo brand pada visual | P0 |
| **Rate Limiter** | Prevent API throttling (max 30 req/min Groq) | P0 |
| **Error Recovery** | Retry mechanism + admin alert | P0 |

#### 1.5.3 Analytics Dashboard
| Metric | Source | Visualization |
|--------|--------|---------------|
| **Follower Growth** | API/Manual Input | Line chart per akun |
| **Engagement Rate** | API/Manual Input | Bar chart comparison |
| **Content Performance** | Internal DB | Top 10 posts by engagement |
| **Posting Consistency** | Internal DB | Calendar heatmap |
| **Cost Tracking** | API Dashboard | Monthly spend vs budget |

---

## 2. High-Level Design (HLD) v4.0

### 2.1 System Architecture
```
┌─────────────────────────────────────────────────────────────────┐
│                      ORACLE CLOUD (Free Tier)                   │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                     Docker Compose                         │  │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────────┐   │  │
│  │  │ Nginx   │  │  n8n    │  │Budibase │  │ PostgreSQL  │   │  │
│  │  │ (Proxy) │  │(Engine) │  │  (UI)   │  │    (DB)     │   │  │
│  │  └────┬────┘  └────┬────┘  └────┬────┘  └──────┬──────┘   │  │
│  │       │            │            │              │           │  │
│  │       └────────────┴────────────┴──────────────┘           │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
  ┌───────────┐        ┌───────────┐        ┌───────────┐
  │   Groq    │        │Together.ai│        │ Telegram  │
  │  (LLM)    │        │  (Image)  │        │   Bot     │
  └───────────┘        └───────────┘        └───────────┘
```

### 2.2 Tech Stack
| Layer | Technology | Purpose |
|-------|------------|---------|
| **Infrastructure** | Oracle Cloud Free Tier (4 OCPU, 24GB RAM) | Hosting |
| **Container** | Docker + Docker Compose | Orchestration |
| **Reverse Proxy** | Nginx + Let's Encrypt | HTTPS & routing |
| **Logic Engine** | n8n Community Edition | Workflow automation |
| **Frontend** | Budibase (Low-code) | Admin dashboard |
| **Database** | PostgreSQL 15 | Data persistence |
| **LLM API** | Groq (Llama 3 / DeepSeek-V3) | Caption generation |
| **Image API** | Together.ai (Flux.1 Schnell) | Visual generation |
| **Notification** | Telegram Bot API | Approval workflow |
| **Storage** | Cloudflare R2 (10GB free) | Image assets |

### 2.3 Database Schema
```sql
-- Accounts Table
CREATE TABLE accounts (
    id SERIAL PRIMARY KEY,
    handle VARCHAR(50) UNIQUE NOT NULL,
    display_name VARCHAR(100),
    niche VARCHAR(50),
    platforms JSONB,           -- ["instagram", "facebook"]
    brand_voice TEXT,          -- Prompt instructions
    hashtags JSONB,            -- Default hashtags
    logo_url TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Content Queue Table  
CREATE TABLE content_queue (
    id SERIAL PRIMARY KEY,
    account_id INTEGER REFERENCES accounts(id),
    content_type VARCHAR(20),   -- post, story, reel
    caption TEXT,
    image_url TEXT,
    scheduled_at TIMESTAMP,
    status VARCHAR(20) DEFAULT 'draft',  -- draft, pending, approved, published, failed
    approved_by VARCHAR(50),
    approved_at TIMESTAMP,
    published_at TIMESTAMP,
    engagement_data JSONB,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Content Calendar View
CREATE TABLE content_schedule (
    id SERIAL PRIMARY KEY,
    account_id INTEGER REFERENCES accounts(id),
    day_of_week INTEGER,        -- 0=Sunday, 6=Saturday
    time_slot VARCHAR(10),      -- morning, lunch, evening
    post_time TIME,
    is_active BOOLEAN DEFAULT true
);

-- Analytics Table
CREATE TABLE analytics_daily (
    id SERIAL PRIMARY KEY,
    account_id INTEGER REFERENCES accounts(id),
    date DATE,
    followers INTEGER,
    following INTEGER,
    posts_count INTEGER,
    likes_total INTEGER,
    comments_total INTEGER,
    engagement_rate DECIMAL(5,2),
    created_at TIMESTAMP DEFAULT NOW()
);

-- Error Logs Table
CREATE TABLE error_logs (
    id SERIAL PRIMARY KEY,
    workflow_name VARCHAR(100),
    error_message TEXT,
    retry_count INTEGER DEFAULT 0,
    resolved BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT NOW()
);
```

### 2.4 n8n Workflow Design

#### Main Workflow: Content Production Pipeline
```
[Cron Trigger: Daily 06:00]
        │
        ▼
[Loop: For Each Account]
        │
        ▼
[Fetch Account Config from DB]
        │
        ▼
[Scrape Trending Topics]
        │
        ├── Fail → [Log Error] → [Retry 3x] → [Alert Telegram]
        │
        ▼
[Rate Limiter Check]
        │
        ▼
[Generate Caption via Groq]
        │
        ├── Fail → [Log Error] → [Use Fallback Template]
        │
        ▼
[Generate Image via Together.ai]
        │
        ├── Fail → [Log Error] → [Use Stock Image]
        │
        ▼
[Apply Watermark]
        │
        ▼
[Upload to Cloudflare R2]
        │
        ▼
[Save to content_queue (status: pending)]
        │
        ▼
[Send Preview to Telegram Bot]
        │
        ▼
[Wait for Approval via Telegram Callback]
        │
        ├── Approved → [Update status: approved] → [Schedule Post]
        │
        └── Rejected → [Update status: draft] → [Back to Queue]
```

#### Approval Flow (Telegram)
```
Admin receives: 
┌──────────────────────────────────┐
│ 📱 New Content Draft             │
│                                  │
│ Account: @jalanharamain          │
│ Scheduled: 07:00 WIB             │
│                                  │
│ [Image Preview]                  │
│                                  │
│ Caption:                         │
│ "Jalan menuju Baitullah..."      │
│                                  │
│ [✅ Approve] [✏️ Edit] [❌ Reject]│
└──────────────────────────────────┘
```

### 2.5 Rate Limiting Strategy
| Service | Free Tier Limit | Strategy |
|---------|-----------------|----------|
| **Groq** | 30 req/min, 7000 tokens/day | Queue requests, batch processing |
| **Together.ai** | Pay-per-image (~$0.003/image) | Generate 15 images/day max |
| **Telegram** | 30 msg/sec | Not a concern for this use case |

### 2.6 Error Recovery Matrix
| Error Type | Recovery Action | Escalation |
|------------|-----------------|------------|
| API Rate Limit | Wait + Retry (exponential backoff) | After 5 retries |
| API Auth Fail | Refresh token, alert admin | Immediate |
| Image Gen Fail | Use stock image from library | Log for review |
| Caption Gen Fail | Use template-based caption | Log for review |
| DB Connection Fail | Retry 3x, then halt workflow | Immediate alert |

---

## 3. Project Management Plan (PMP) v4.0

### 3.1 Work Breakdown Structure (WBS)
| WBS | Deliverable | Duration | Dependencies |
|-----|-------------|----------|--------------|
| **1.0** | **Infrastructure Setup** | 1 week | - |
| 1.1 | Oracle Cloud VM provisioning | 1 day | - |
| 1.2 | Docker + Docker Compose setup | 1 day | 1.1 |
| 1.3 | PostgreSQL deployment | 0.5 day | 1.2 |
| 1.4 | n8n deployment | 0.5 day | 1.3 |
| 1.5 | Budibase deployment | 0.5 day | 1.3 |
| 1.6 | Nginx + SSL configuration | 1 day | 1.4, 1.5 |
| 1.7 | Cloudflare R2 setup | 0.5 day | - |
| **2.0** | **Governance UI** | 1.5 weeks | 1.0 |
| 2.1 | DB Schema creation | 0.5 day | 1.3 |
| 2.2 | Account Manager CRUD | 2 days | 2.1 |
| 2.3 | Prompt Manager CRUD | 1 day | 2.1 |
| 2.4 | Content Calendar UI | 2 days | 2.1 |
| 2.5 | Approval Queue UI | 2 days | 2.1 |
| 2.6 | Analytics Dashboard | 2 days | 2.1 |
| **3.0** | **AI Engine** | 2 weeks | 2.0 |
| 3.1 | Groq API integration | 1 day | - |
| 3.2 | Together.ai integration | 1 day | - |
| 3.3 | Trend Scraper workflow | 2 days | 3.1 |
| 3.4 | Caption Generator workflow | 2 days | 3.1 |
| 3.5 | Image Generator workflow | 2 days | 3.2 |
| 3.6 | Watermark workflow | 1 day | 3.5 |
| 3.7 | Rate Limiter implementation | 1 day | 3.3, 3.4, 3.5 |
| 3.8 | Error Recovery workflow | 1 day | 3.7 |
| **4.0** | **Distribution** | 1.5 weeks | 3.0 |
| 4.1 | Telegram Bot setup | 1 day | - |
| 4.2 | Approval workflow (Telegram) | 2 days | 4.1 |
| 4.3 | Scheduling workflow | 2 days | 3.8 |
| 4.4 | End-to-end integration test | 2 days | 4.2, 4.3 |
| **5.0** | **Pilot & Rollout** | 2 weeks | 4.0 |
| 5.1 | Pilot: 1 account (jalanharamain) | 1 week | 4.4 |
| 5.2 | Bug fixes & optimization | 3 days | 5.1 |
| 5.3 | Rollout: remaining 4 accounts | 4 days | 5.2 |

### 3.2 Timeline Overview
```
Week 1:     [████████] Infrastructure
Week 2-3:   [████████████████] Governance UI  
Week 3-5:   [████████████████████████] AI Engine
Week 5-6:   [████████████████] Distribution
Week 7-8:   [████████████████] Pilot & Rollout
```

### 3.3 Cost Baseline (Monthly Allocation)
| Item | Cost | Strategy |
|------|------|----------|
| **Server & DB** | $0.00 | Oracle Cloud Always Free Tier |
| **LLM API (Groq)** | $0.00 - $2.50 | Free tier first, upgrade if needed |
| **Image API (Together.ai)** | $4.50 | ~1500 images/month @ $0.003/image |
| **Storage (Cloudflare R2)** | $0.00 | 10GB free tier |
| **Domain/SSL** | $0.00 | Let's Encrypt + existing domain |
| **Buffer** | $3.00 - $5.50 | Emergency fund |
| **Total** | **≤ $10.00** | |

### 3.4 Risk Register
| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| API rate limit | High | Medium | Implement queue & backoff |
| Account ban by Meta | Critical | Low | Start with Telegram-only (Phase 1) |
| Single approver bottleneck | Medium | High | Batch approval, scheduled time blocks |
| AI hallucination | High | Medium | Human review mandatory |
| Oracle Free Tier limits | Medium | Low | Monitor usage, have backup plan |

---

## 4. Appendix

### 4.1 Prompt Template Structure (Per Account)
```json
{
  "account_id": "jalanharamain",
  "brand_voice": "Spiritual, inspiring, menggunakan bahasa Indonesia yang santun dan menyentuh hati. Sering mengutip hadits atau ayat Al-Quran.",
  "target_audience": "Muslim Indonesia usia 30-55 tahun yang berencana umroh/haji",
  "content_pillars": [
    "Tips persiapan umroh",
    "Kisah inspiratif jamaah",
    "Info promo paket",
    "Doa dan dzikir"
  ],
  "hashtags": ["#Umroh2026", "#JalanHaramain", "#BaitullahCalling"],
  "cta_templates": [
    "Hubungi kami untuk info lebih lanjut! 📞",
    "Daftar sekarang, kursi terbatas! 🕋",
    "Tag sahabatmu yang ingin berangkat bareng! 💕"
  ],
  "visual_style": {
    "primary_color": "#2E7D32",
    "secondary_color": "#FFD700",
    "font_style": "Arabic-inspired, elegant",
    "imagery": "Kaabah, masjid, jamaah, pemandangan Makkah/Madinah"
  }
}
```

### 4.2 Docker Compose (Production)
```yaml
version: '3.8'

services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./ssl:/etc/nginx/ssl
    depends_on:
      - n8n
      - budibase
    restart: always

  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: ahce
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql
    restart: always

  n8n:
    image: n8nio/n8n:latest
    environment:
      - N8N_HOST=${N8N_HOST}
      - N8N_PORT=5678
      - N8N_PROTOCOL=https
      - WEBHOOK_URL=https://${N8N_HOST}/
      - DB_TYPE=postgresdb
      - DB_POSTGRESDB_HOST=postgres
      - DB_POSTGRESDB_PORT=5432
      - DB_POSTGRESDB_DATABASE=ahce
      - DB_POSTGRESDB_USER=${DB_USER}
      - DB_POSTGRESDB_PASSWORD=${DB_PASSWORD}
      - GENERIC_TIMEZONE=Asia/Jakarta
    volumes:
      - n8n_data:/home/node/.n8n
    depends_on:
      - postgres
    restart: always

  budibase:
    image: budibase/budibase:latest
    environment:
      - MAIN_PORT=10000
      - JWT_SECRET=${JWT_SECRET}
      - MINIO_ACCESS_KEY=${MINIO_ACCESS_KEY}
      - MINIO_SECRET_KEY=${MINIO_SECRET_KEY}
    volumes:
      - budibase_data:/data
    restart: always

volumes:
  postgres_data:
  n8n_data:
  budibase_data:
```

---

*Dokumen ini merupakan baseline resmi v4.0. Perubahan pada scope atau budget harus melalui proses change request.*