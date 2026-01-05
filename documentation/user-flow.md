# 🔄 AHCE User Flow & Content Types

**Version:** 1.0  
**Created:** 2026-01-05

---

## 📱 User Flow: Bagaimana Sistem Bekerja?

### Alur Lengkap (End-to-End)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           AHCE SYSTEM FLOW                                   │
└─────────────────────────────────────────────────────────────────────────────┘

  ┌──────────────────────────────────────────────────────────────────────────┐
  │ PHASE 1: CONTENT GENERATION (Automated - Daily 06:00 WIB)                │
  └──────────────────────────────────────────────────────────────────────────┘
  
     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌──────────┐
     │   TRIGGER   │────▶│   CONTENT   │────▶│     AI      │────▶│  QUEUE   │
     │  (Cron Job) │     │   SOURCE    │     │  GENERATOR  │     │   (DB)   │
     └─────────────┘     └─────────────┘     └─────────────┘     └──────────┘
                               │                    │
                               ▼                    ▼
                         ┌──────────┐        ┌──────────────┐
                         │• Trending│        │• Groq (Text) │
                         │• Promo   │        │• Flux (Image)│
                         │• Book    │        │• Watermark   │
                         │• Quran   │        └──────────────┘
                         └──────────┘

  ┌──────────────────────────────────────────────────────────────────────────┐
  │ PHASE 2: ADMIN APPROVAL (Human-in-the-loop)                              │
  └──────────────────────────────────────────────────────────────────────────┘

     ┌─────────────────────────────────────────────────────────────────────┐
     │                    2 CARA APPROVAL                                   │
     └─────────────────────────────────────────────────────────────────────┘
     
     ┌─────────────────────────┐      ┌─────────────────────────────────────┐
     │  OPSI A: TELEGRAM BOT   │  OR  │  OPSI B: WEB DASHBOARD (Budibase)   │
     │  (Mobile-Friendly)      │      │  (Full Control)                     │
     └─────────────────────────┘      └─────────────────────────────────────┘
               │                                      │
               ▼                                      ▼
     ┌─────────────────────────┐      ┌─────────────────────────────────────┐
     │  📱 Telegram Chat       │      │  🖥️ https://admin.hobit.my.id       │
     │                         │      │                                     │
     │  [Image Preview]        │      │  ┌─────────────────────────────┐   │
     │                         │      │  │  📋 Approval Queue          │   │
     │  Caption: "..."         │      │  ├─────────────────────────────┤   │
     │                         │      │  │ □ @jalanharamain - 07:00    │   │
     │  [✅ Approve]           │      │  │ □ @shifr.asia - 07:30       │   │
     │  [✏️ Edit]              │      │  │ □ @umrohkomunitas - 08:00   │   │
     │  [❌ Reject]            │      │  │ □ @bizzup.id - 08:30        │   │
     │                         │      │  │ □ @sohibot - 09:00          │   │
     └─────────────────────────┘      │  └─────────────────────────────┘   │
               │                      │                                     │
               │                      │  [Preview] [Edit] [Approve All]    │
               │                      └─────────────────────────────────────┘
               │                                      │
               └──────────────┬───────────────────────┘
                              ▼
                    ┌─────────────────┐
                    │  Status Update  │
                    │  draft → approved│
                    └─────────────────┘

  ┌──────────────────────────────────────────────────────────────────────────┐
  │ PHASE 3: PUBLISHING (Fase 1 = Manual, Fase 2 = Auto)                     │
  └──────────────────────────────────────────────────────────────────────────┘

     FASE 1 (Pilot):                    FASE 2 (Growth):
     ┌───────────────────────┐          ┌───────────────────────────┐
     │  Admin download       │          │  Auto-post via Meta API   │
     │  gambar + caption     │          │  at scheduled time        │
     │  lalu post manual     │          │                           │
     └───────────────────────┘          └───────────────────────────┘
```

---

## 🖥️ Dashboard Web (Budibase) - Menu Structure

```
┌─────────────────────────────────────────────────────────────────┐
│  🏠 AHCE Admin Dashboard                     👤 Reza  [Logout]  │
├──────────────────┬──────────────────────────────────────────────┤
│                  │                                              │
│  📊 Dashboard    │   📊 Overview                                │
│  ───────────────│   ┌────────┐ ┌────────┐ ┌────────┐           │
│  📋 Approval     │   │ 15     │ │ 12     │ │ 3      │           │
│     Queue        │   │ Pending│ │Approved│ │Rejected│           │
│  ───────────────│   └────────┘ └────────┘ └────────┘           │
│  📅 Calendar     │                                              │
│  ───────────────│   📈 Today's Performance                      │
│  👥 Accounts     │   ┌───────────────────────────────────────┐  │
│  ───────────────│   │ [Chart: Posts by Account]              │  │
│  📝 Content      │   └───────────────────────────────────────┘  │
│     Sources      │                                              │
│  ───────────────│   💰 API Cost This Month: $4.50 / $10.00     │
│  📈 Analytics    │                                              │
│  ───────────────│                                              │
│  ⚙️ Settings     │                                              │
│                  │                                              │
└──────────────────┴──────────────────────────────────────────────┘
```

---

## 📚 Content Sources (Expanded!)

Kamu benar - **Trend Scraper hanya salah satu sumber ide konten!** Berikut content sources yang bisa diimplementasi:

### Content Source Matrix

| Source Type | Trigger | Input | Output | Priority |
|-------------|---------|-------|--------|----------|
| **🔥 Trending Topics** | Auto (daily cron) | Google Trends API | Caption + Image | P0 |
| **📦 Product Promo** | Manual + Scheduled | Product data from DB | Promo post | P0 |
| **📖 Bedah Buku** | Weekly schedule | Book title + summary | Book review post | P1 |
| **📿 Tadabbur Quran** | Daily (morning) | Surah/Ayat selection | Reflection post | P1 |
| **💡 Tips & Tricks** | Bi-weekly | Category selection | Educational post | P2 |
| **📸 User Stories** | Manual submit | Customer testimonial | Testimonial post | P2 |
| **🗓️ Islamic Calendar** | Auto (calendar-based) | Hijri date events | Reminder post | P1 |

### Detailed Content Source Workflows

#### 1. 🔥 Trending Topics (Auto)
```
[Cron: 06:00] → [Fetch Google Trends] → [Filter by niche] → [AI Generate] → [Queue]
```

#### 2. 📦 Product Promo (Semi-Auto)
```
[Admin Input Product] → [Select Template] → [AI Enhance Copy] → [Generate Visual] → [Queue]
                           │
                           ├── Flash Sale Template
                           ├── New Arrival Template
                           ├── Bundling Template
                           └── Testimonial Template
```

#### 3. 📖 Bedah Buku (Scheduled)
```
[Input: Book Title] → [AI Summarize Key Points] → [Generate Quote Card] → [Queue]
        │
        ├── Book: "Atomic Habits"
        ├── Key Insight: "1% better every day"
        └── Visual: Quote card with book cover
```

#### 4. 📿 Tadabbur Quran (Daily)
```
[Cron: 05:00] → [Select Today's Ayat] → [AI Generate Reflection] → [Arabic Calligraphy] → [Queue]
                        │
                        ├── Source: Pre-defined ayat list
                        ├── Translation: Indonesian
                        └── Reflection: AI-generated tadabbur
```

#### 5. 🗓️ Islamic Calendar Events (Auto)
```
[Check Hijri Date] → [Match Event Database] → [Generate Reminder] → [Queue]
        │
        ├── Jumat → Jumatan reminder
        ├── Senin/Kamis → Puasa sunnah reminder
        ├── 10 Dzulhijjah → Idul Adha countdown
        └── Ramadhan → Sahur/Iftar schedule
```

---

## 🎛️ Admin Dashboard: Content Source Manager

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  📝 Content Sources                                                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐             │
│  │ 🔥 Trending      │ │ 📦 Product Promo │ │ 📖 Bedah Buku    │             │
│  │ ──────────────── │ │ ──────────────── │ │ ──────────────── │             │
│  │ Status: ✅ Active│ │ Status: ✅ Active│ │ Status: ✅ Active│             │
│  │ Schedule: Daily  │ │ Schedule: Manual │ │ Schedule: Weekly │             │
│  │ Last Run: 06:00  │ │ Products: 12     │ │ Next: Sunday     │             │
│  │ [Configure]      │ │ [Add Product]    │ │ [Select Book]    │             │
│  └──────────────────┘ └──────────────────┘ └──────────────────┘             │
│                                                                              │
│  ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐             │
│  │ 📿 Tadabbur      │ │ 🗓️ Islamic Cal   │ │ 💡 Tips & Tricks │             │
│  │ ──────────────── │ │ ──────────────── │ │ ──────────────── │             │
│  │ Status: ✅ Active│ │ Status: ✅ Active│ │ Status: ⏸️ Paused│             │
│  │ Schedule: Daily  │ │ Schedule: Auto   │ │ Schedule: Weekly │             │
│  │ Ayat Pool: 114   │ │ Events: 24       │ │                  │             │
│  │ [Manage Ayat]    │ │ [View Calendar]  │ │ [Activate]       │             │
│  └──────────────────┘ └──────────────────┘ └──────────────────┘             │
│                                                                              │
│  [+ Add New Content Source]                                                  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 🔄 Quick Create Flow (Manual Content)

Selain automated content, admin juga bisa create content secara manual:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  ✨ Quick Create Content                                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Select Account:  [🔽 @jalanharamain          ]                              │
│                                                                              │
│  Content Type:    ○ Trending  ● Promo  ○ Book  ○ Tadabbur  ○ Custom         │
│                                                                              │
│  ─────────────────────────────────────────────────────────────────────────  │
│                                                                              │
│  📦 Product/Topic:  [Paket Umroh Reguler Maret 2026    ]                    │
│                                                                              │
│  💰 Price:          [Rp 28.500.000                      ]                    │
│                                                                              │
│  🎯 Highlight:      [Include visa, hotel bintang 4, muthawwif]              │
│                                                                              │
│  📅 Schedule:       [🔽 Tomorrow 07:00 WIB              ]                    │
│                                                                              │
│  ─────────────────────────────────────────────────────────────────────────  │
│                                                                              │
│  [🤖 Generate with AI]    [Preview]    [Save as Draft]                      │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 📊 Summary: Approval Options

| Method | Best For | Access |
|--------|----------|--------|
| **Telegram Bot** | Quick approval on-the-go, mobile | Chat with @AHCEAdminBot |
| **Web Dashboard** | Full control, bulk actions, analytics | https://admin.hobit.my.id |

**Recommendation:** 
- **Pagi hari (quick check):** Telegram Bot
- **Weekly review & planning:** Web Dashboard

---

*Dokumen ini menjelaskan user flow dan content sources untuk AHCE platform.*
