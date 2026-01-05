# 📅 AHCE Project Plan - Detailed WBS & Timeline

**Version:** 1.0  
**Project Lead:** Reza Aldiansyah, PMP  
**Created:** 2026-01-05  
**Target Completion:** 2026-02-28 (8 weeks)

---

## 📋 Executive Summary

### Infrastructure: Oracle Cloud Free Tier (Always Free)
| Resource | Spec | Status |
|----------|------|--------|
| **VM Instance** | VM.Standard.A1.Flex (ARM) | 🆕 To create |
| **OCPU** | 4 cores | 🆕 To create |
| **RAM** | 24 GB | 🆕 To create |
| **Storage** | 100 GB Boot Volume | 🆕 To create |
| **Region** | Singapore (ap-singapore-1) | Recommended |
| **n8n** | Docker container | 🆕 To deploy |
| **PostgreSQL** | Docker container | 🆕 To deploy |
| **Budibase** | Docker container | 🆕 To deploy |
| **Cloudflare R2** | 10GB free | ✅ Account ready |
| **Domain** | hobit.my.id | ✅ Subdomain TBD |

> **Cost:** $0/month (Oracle Always Free) + ~$7/month (API costs) = **~$7/month total**

> 📖 **Setup Guide:** See [oracle-setup-guide.md](oracle-setup-guide.md) for detailed instructions.

---

## 🗓️ Project Timeline Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        AHCE Project Timeline (8 Weeks)                       │
├─────────────────────────────────────────────────────────────────────────────┤
│ Week 1     │ Week 2     │ Week 3     │ Week 4     │ Week 5     │ Week 6     │
│ Jan 6-12   │ Jan 13-19  │ Jan 20-26  │ Jan 27-Feb2│ Feb 3-9    │ Feb 10-16  │
├────────────┼────────────┼────────────┼────────────┼────────────┼────────────┤
│ █████████  │            │            │            │            │            │
│ INFRA      │ ███████████████████████ │            │            │            │
│ EXTEND     │ GOVERNANCE UI           │            │            │            │
│            │            │ ███████████████████████████████████  │            │
│            │            │ AI ENGINE DEVELOPMENT               │            │
│            │            │            │            │ ███████████████████████ │
│            │            │            │            │ DISTRIBUTION & TEST     │
├────────────┴────────────┴────────────┴────────────┴────────────┴────────────┤
│ Week 7     │ Week 8     │                                                    │
│ Feb 17-23  │ Feb 24-28  │                                                    │
├────────────┼────────────┤                                                    │
│ ███████████████████████ │                                                    │
│ PILOT & ROLLOUT         │                                                    │
└─────────────────────────┴────────────────────────────────────────────────────┘
```

---

## 📊 Detailed Work Breakdown Structure (WBS)

### WBS 1.0: Oracle Cloud Infrastructure Setup *(Week 1: Jan 6-12)*

> 📖 Reference: [oracle-setup-guide.md](oracle-setup-guide.md)

| ID | Task | Duration | Owner | Dependencies | Deliverable |
|----|------|----------|-------|--------------|-------------|
| 1.1 | Create Oracle Cloud account | 1 hr | Reza | - | Account verified |
| 1.2 | Create ARM VM (4 OCPU, 24GB) | 1 hr | Reza | 1.1 | VM running with public IP |
| 1.3 | Configure Security List (firewall) | 30 min | Reza | 1.2 | Ports 22,80,443,5678,10000 open |
| 1.4 | SSH access & install Docker | 1 hr | Reza | 1.3 | Docker + Compose installed |
| 1.5 | Deploy PostgreSQL container | 1 hr | Reza | 1.4 | PostgreSQL running |
| 1.6 | Create AHCE database & schema | 2 hrs | Reza | 1.5 | All tables created |
| 1.7 | Deploy n8n container | 1 hr | Reza | 1.5 | n8n accessible |
| 1.8 | Deploy Budibase container | 1 hr | Reza | 1.5 | Budibase accessible |
| 1.9 | Configure Nginx + SSL | 2 hrs | Reza | 1.7, 1.8 | HTTPS with subdomains |
| 1.10 | Setup Cloudflare R2 bucket | 1 hr | Reza | - | Storage ready |
| 1.11 | Create Telegram Bot (AHCE Admin) | 30 min | Reza | - | Bot token obtained |
| 1.12 | Document environment variables | 1 hr | Reza | 1.6-1.11 | .env template created |

**Week 1 Milestone:** ✅ Full infrastructure running on Oracle Cloud

---

### WBS 2.0: Governance UI Development *(Week 2-3: Jan 13-26)*

#### 2.1 Database & API Layer
| ID | Task | Duration | Owner | Dependencies | Deliverable |
|----|------|----------|-------|--------------|-------------|
| 2.1.1 | Seed 5 account data | 1 hr | Reza | 1.4 | Initial account records |
| 2.1.2 | Create Budibase datasource | 1 hr | Reza | 2.1.1 | DB connection established |
| 2.1.3 | Build internal API queries | 2 hrs | Reza | 2.1.2 | CRUD queries ready |

#### 2.2 Account Manager Module
| ID | Task | Duration | Owner | Dependencies | Deliverable |
|----|------|----------|-------|--------------|-------------|
| 2.2.1 | Account list page | 3 hrs | Reza | 2.1.3 | Table with 5 accounts |
| 2.2.2 | Account detail/edit form | 4 hrs | Reza | 2.2.1 | Full CRUD form |
| 2.2.3 | Brand voice editor | 3 hrs | Reza | 2.2.2 | Rich text prompt editor |
| 2.2.4 | Hashtag manager | 2 hrs | Reza | 2.2.2 | Tag input component |

#### 2.3 Content Calendar Module
| ID | Task | Duration | Owner | Dependencies | Deliverable |
|----|------|----------|-------|--------------|-------------|
| 2.3.1 | Calendar view component | 4 hrs | Reza | 2.1.3 | Monthly calendar UI |
| 2.3.2 | Schedule configuration | 3 hrs | Reza | 2.3.1 | Time slot settings |
| 2.3.3 | Drag-drop scheduling | 4 hrs | Reza | 2.3.2 | Interactive scheduling |

#### 2.4 Approval Queue Module
| ID | Task | Duration | Owner | Dependencies | Deliverable |
|----|------|----------|-------|--------------|-------------|
| 2.4.1 | Queue list page | 3 hrs | Reza | 2.1.3 | Pending items list |
| 2.4.2 | Content preview modal | 4 hrs | Reza | 2.4.1 | Image + caption preview |
| 2.4.3 | Approve/Edit/Reject actions | 3 hrs | Reza | 2.4.2 | Action buttons working |
| 2.4.4 | Bulk approval feature | 2 hrs | Reza | 2.4.3 | Multi-select approve |

#### 2.5 Analytics Dashboard Module
| ID | Task | Duration | Owner | Dependencies | Deliverable |
|----|------|----------|-------|--------------|-------------|
| 2.5.1 | Dashboard layout | 2 hrs | Reza | 2.1.3 | Widget grid layout |
| 2.5.2 | Follower growth chart | 3 hrs | Reza | 2.5.1 | Line chart component |
| 2.5.3 | Engagement comparison | 3 hrs | Reza | 2.5.1 | Bar chart component |
| 2.5.4 | Content performance table | 2 hrs | Reza | 2.5.1 | Top posts table |
| 2.5.5 | Cost tracking widget | 2 hrs | Reza | 2.5.1 | Budget vs actual |
| 2.5.6 | Manual data entry form | 2 hrs | Reza | 2.5.1 | Input form for metrics |

**Week 2-3 Milestone:** ✅ Complete Admin Dashboard UI

---

### WBS 3.0: AI Engine Development - n8n Workflows *(Week 3-5: Jan 20 - Feb 9)*

> **⚙️ Semua task di WBS 3.0 adalah pembuatan n8n workflow!**

#### 3.1 API Integrations
| ID | Task | Duration | Owner | Dependencies | Deliverable |
|----|------|----------|-------|--------------|-------------|
| 3.1.1 | Groq API credential setup | 1 hr | Reza | - | API key configured in n8n |
| 3.1.2 | Together.ai API setup | 1 hr | Reza | - | API key configured in n8n |
| 3.1.3 | Test API connections | 1 hr | Reza | 3.1.1, 3.1.2 | Both APIs verified |

#### 3.2 n8n Workflow: Trend Scraper
| ID | Task | Duration | Owner | Dependencies | Deliverable |
|----|------|----------|-------|--------------|-------------|
| 3.2.1 | Google Trends scraper node | 4 hrs | Reza | 3.1.3 | Trending topics fetched |
| 3.2.2 | Niche-specific filtering | 3 hrs | Reza | 3.2.1 | Relevant trends only |
| 3.2.3 | Topic storage to DB | 2 hrs | Reza | 3.2.2 | Topics saved |

#### 3.3 n8n Workflow: Caption Generator (Groq LLM)
| ID | Task | Duration | Owner | Dependencies | Deliverable |
|----|------|----------|-------|--------------|-------------|
| 3.3.1 | Prompt template builder | 3 hrs | Reza | 3.1.1 | Dynamic prompt system |
| 3.3.2 | Groq LLM call node | 3 hrs | Reza | 3.3.1 | Caption generated |
| 3.3.3 | Caption post-processing | 2 hrs | Reza | 3.3.2 | Hashtags added, formatted |
| 3.3.4 | Fallback template system | 2 hrs | Reza | 3.3.3 | Backup captions ready |

#### 3.4 n8n Workflow: Image Generator (Together.ai)
| ID | Task | Duration | Owner | Dependencies | Deliverable |
|----|------|----------|-------|--------------|-------------|
| 3.4.1 | Image prompt builder | 3 hrs | Reza | 3.1.2 | Visual prompt from topic |
| 3.4.2 | Together.ai Flux.1 call | 3 hrs | Reza | 3.4.1 | Image generated |
| 3.4.3 | Image download & storage | 2 hrs | Reza | 3.4.2 | Saved to Cloudflare R2 |
| 3.4.4 | Stock image fallback | 2 hrs | Reza | 3.4.3 | Backup image system |

#### 3.5 n8n Workflow: Auto Watermark
| ID | Task | Duration | Owner | Dependencies | Deliverable |
|----|------|----------|-------|--------------|-------------|
| 3.5.1 | Upload 5 brand logos | 1 hr | Reza | 1.7 | Logos in R2 storage |
| 3.5.2 | Sharp.js watermark node | 4 hrs | Reza | 3.4.3 | Logo overlay working |
| 3.5.3 | Position configuration | 2 hrs | Reza | 3.5.2 | Configurable placement |

#### 3.6 n8n Workflow: Rate Limiting & Error Handling
| ID | Task | Duration | Owner | Dependencies | Deliverable |
|----|------|----------|-------|--------------|-------------|
| 3.6.1 | Request queue system | 3 hrs | Reza | 3.3, 3.4 | Queue implemented |
| 3.6.2 | Exponential backoff | 2 hrs | Reza | 3.6.1 | Retry logic working |
| 3.6.3 | Error logging workflow | 2 hrs | Reza | 3.6.2 | Errors saved to DB |
| 3.6.4 | Admin alert (Telegram) | 2 hrs | Reza | 3.6.3 | Critical error alerts |

#### 3.7 n8n Workflow: Master Production Pipeline
| ID | Task | Duration | Owner | Dependencies | Deliverable |
|----|------|----------|-------|--------------|-------------|
| 3.7.1 | Combine all sub-workflows | 4 hrs | Reza | 3.2-3.6 | Main pipeline working |
| 3.7.2 | Cron trigger setup | 1 hr | Reza | 3.7.1 | Daily 06:00 WIB trigger |
| 3.7.3 | Per-account loop logic | 2 hrs | Reza | 3.7.2 | Iterate 5 accounts |
| 3.7.4 | Save to content_queue | 2 hrs | Reza | 3.7.3 | DB insert working |

**Week 3-5 Milestone:** ✅ AI Content Production Engine Complete

---

### WBS 4.0: Distribution & Integration *(Week 5-6: Feb 3-16)*

#### 4.1 n8n Workflow: Telegram Approval Bot
| ID | Task | Duration | Owner | Dependencies | Deliverable |
|----|------|----------|-------|--------------|-------------|
| 4.1.1 | Bot command handlers | 3 hrs | Reza | 1.8 | /start, /queue, /stats |
| 4.1.2 | Content preview message | 4 hrs | Reza | 4.1.1 | Image + caption preview |
| 4.1.3 | Inline keyboard (Approve/Edit/Reject) | 4 hrs | Reza | 4.1.2 | Buttons working |
| 4.1.4 | Edit flow via Telegram | 3 hrs | Reza | 4.1.3 | Caption edit dialog |
| 4.1.5 | Approval callback handling | 3 hrs | Reza | 4.1.3 | Status update in DB |

#### 4.2 n8n Workflow: Content Scheduling
| ID | Task | Duration | Owner | Dependencies | Deliverable |
|----|------|----------|-------|--------------|-------------|
| 4.2.1 | Time slot calculator | 2 hrs | Reza | 3.7 | Next slot determination |
| 4.2.2 | Content assignment logic | 2 hrs | Reza | 4.2.1 | Auto-assign to slots |
| 4.2.3 | Manual override feature | 2 hrs | Reza | 4.2.2 | Reschedule option |

#### 4.3 Integration Testing
| ID | Task | Duration | Owner | Dependencies | Deliverable |
|----|------|----------|-------|--------------|-------------|
| 4.3.1 | End-to-end test (1 account) | 4 hrs | Reza | 4.1, 4.2 | Full cycle verified |
| 4.3.2 | Error scenario testing | 3 hrs | Reza | 4.3.1 | Fallbacks verified |
| 4.3.3 | Performance testing | 2 hrs | Reza | 4.3.2 | Response times OK |
| 4.3.4 | Bug fixes | 4 hrs | Reza | 4.3.1-4.3.3 | Issues resolved |

**Week 5-6 Milestone:** ✅ Distribution System Ready

---

### WBS 5.0: Pilot & Rollout *(Week 7-8: Feb 17-28)*

#### 5.1 Pilot Phase (1 Account)
| ID | Task | Duration | Owner | Dependencies | Deliverable |
|----|------|----------|-------|--------------|-------------|
| 5.1.1 | Configure jalanharamain fully | 2 hrs | Reza | 4.3 | Complete brand setup |
| 5.1.2 | Run 7-day pilot | 7 days | Reza | 5.1.1 | 14-21 posts generated |
| 5.1.3 | Daily monitoring | 30 min/day | Reza | 5.1.2 | Issues logged |
| 5.1.4 | Cost tracking | - | Reza | 5.1.2 | API spend recorded |
| 5.1.5 | Quality assessment | 2 hrs | Reza | 5.1.2 | Approval rate calculated |

#### 5.2 Optimization
| ID | Task | Duration | Owner | Dependencies | Deliverable |
|----|------|----------|-------|--------------|-------------|
| 5.2.1 | Prompt tuning | 3 hrs | Reza | 5.1 | Better output quality |
| 5.2.2 | Performance optimization | 2 hrs | Reza | 5.1 | Faster generation |
| 5.2.3 | UX improvements | 2 hrs | Reza | 5.1 | Dashboard tweaks |

#### 5.3 Rollout (4 Remaining Accounts)
| ID | Task | Duration | Owner | Dependencies | Deliverable |
|----|------|----------|-------|--------------|-------------|
| 5.3.1 | Configure shifr.asia | 1 hr | Reza | 5.2 | Account ready |
| 5.3.2 | Configure umrohkomunitas | 1 hr | Reza | 5.2 | Account ready |
| 5.3.3 | Configure bizzup.id | 1 hr | Reza | 5.2 | Account ready |
| 5.3.4 | Configure sohibot | 1 hr | Reza | 5.2 | Account ready |
| 5.3.5 | Full system go-live | 1 day | Reza | 5.3.1-5.3.4 | All 5 accounts active |

#### 5.4 Documentation & Handover
| ID | Task | Duration | Owner | Dependencies | Deliverable |
|----|------|----------|-------|--------------|-------------|
| 5.4.1 | Create SOP document | 4 hrs | Reza | 5.3 | Operations manual |
| 5.4.2 | Troubleshooting guide | 2 hrs | Reza | 5.3 | Common issues & fixes |
| 5.4.3 | Backup & recovery procedure | 2 hrs | Reza | 5.3 | DR documentation |

**Week 7-8 Milestone:** ✅ System Go-Live & Operational

---

## ⏱️ Daily/Weekly Commitment Estimate

| Week | Estimated Hours | Key Focus |
|------|-----------------|-----------|
| Week 1 | 15 hrs | Infrastructure extension |
| Week 2 | 20 hrs | UI Development (Part 1) |
| Week 3 | 25 hrs | UI Development (Part 2) + AI Engine start |
| Week 4 | 25 hrs | AI Engine development |
| Week 5 | 20 hrs | AI Engine completion + Distribution start |
| Week 6 | 15 hrs | Distribution + Testing |
| Week 7 | 10 hrs | Pilot + Monitoring |
| Week 8 | 10 hrs | Rollout + Documentation |
| **Total** | **~140 hrs** | **~17.5 hrs/week average** |

---

## 🎯 Key Milestones & Checkpoints

| Date | Milestone | Success Criteria |
|------|-----------|------------------|
| **Jan 12** | Infrastructure Ready | All services running, accessible |
| **Jan 26** | Dashboard Complete | CRUD + Calendar + Approval UI working |
| **Feb 9** | AI Engine Ready | Can generate caption + image automatically |
| **Feb 16** | Distribution Ready | Telegram approval flow working |
| **Feb 23** | Pilot Complete | 7 days successful content for 1 account |
| **Feb 28** | Go-Live | All 5 accounts producing content |

---

## 📝 Immediate Next Actions (This Week)

1. **[ ] Audit VPS** - Check current resources, PostgreSQL status
2. **[ ] Install Budibase** - Add container to existing Docker setup
3. **[ ] Create DB Schema** - Run SQL scripts for AHCE tables
4. **[ ] Create Telegram Bot** - Get bot token from BotFather
5. **[ ] Setup Cloudflare R2** - Create bucket for image storage

---

*Dokumen ini akan di-update setiap minggu dengan progress aktual.*
