# Project Journal — Tarasa Historic Story Extractor

**Project Status: Completed — all planned milestones delivered. The system is live in production at https://tarasa-history.com**

## Project Details

- **Student Name:** Yousef Hasan Hamda
- **Student ID:** 324986116
- **Academic Advisor:** Mr. Boris Gorlik
- **Client:** Tarasa (Hi-Tech Company)
- **Start Date:** November 2025
- **Completion Date:** June 2026

## Timeline — Milestones

- Proposal Report — Due 10.12.2025 — Completed 07.01.2026 (Late)
- Alpha Report — Due 26.01.2026 — Completed
- Landing Page — Due 28.02.2026 — Completed
- Multi-language Support — Due 31.03.2026 — Completed
- Final Report — Due 02.07.2026 — Completed (June 2026)
- Final Exam — Due 12.07.2026 — Scheduled

## Meeting Summaries with Advisor

### Meeting #1 — 12/11/2025 (Kickoff Meeting)

**Location:** Advisor's Office, Azrieli College

- **Topics:** Project idea (finding historic stories on social media); intro to client (Tarasa); candidate technologies
- **Decisions:** Node.js + TypeScript backend; Next.js 14 dashboard; PostgreSQL database
- **Tasks done:** Researched Facebook scraping options; explored OpenAI API; prepared proposal report

### Meeting #2 — 03/12/2025

**Location:** Zoom

- **Topics:** Technology research review; system architecture; scraping module planning
- **Decisions:** Playwright over Puppeteer (more stable); Apify for group scraping; 3 scraping methods (Playwright, MBasic, Apify)
- **Tasks done:** Completed proposal report; built scraping POC; started database schema
- **Notes:** Proposal report submitted 28 days late due to workload; advisor approved continuation

### Meeting #3 — 24/12/2025

**Location:** Advisor's Office

- **Topics:** Scraping POC demo; Prisma database model review; classification module
- **Decisions:** GPT-4o-mini for cost efficiency; confidence score (0–100); Circuit Breaker pattern
- **Tasks done:** Completed classification module; started message generation; built basic dashboard

### Meeting #4 — 09/01/2026

**Location:** Zoom

- **Topics:** Classification module demo; message generation review; dashboard walkthrough
- **Decisions:** Hebrew/Arabic/English messages; 20 messages/day limit; human-like delays (2–6s)
- **Tasks done:** Completed message sending module; added charts & statistics; prepared alpha report

### Meeting #5 — 19/01/2026

**Location:** Advisor's Office

- **Topics:** Full system review; alpha report; future-work planning
- **Decisions:** Add Self-Healing system; plan landing page for story submission; add multi-language interface

### Meeting #6 — 06/02/2026 (Post-Alpha Planning)

**Location:** Advisor's Office

- **Topics:** Alpha report feedback; post-alpha development phase; production deployment strategy
- **Decisions:** Build standalone landing page (RTL + copy-to-clipboard); deploy on Railway; prioritize Prompt Editor & advanced search
- **Tasks done:** Incorporated alpha feedback; defined deployment plan; started landing page

### Meeting #7 — 05/03/2026

**Location:** Zoom

- **Topics:** Landing page demo; admin interface improvements; multi-language dashboard; advanced search
- **Decisions:** No-code Prompt Editor; Hebrew/Arabic/English dashboard; advanced search + CSV/Excel export
- **Tasks done:** Completed landing page; implemented Prompt Editor; multi-language dashboard; search + export

### Meeting #8 — 02/04/2026

**Location:** Advisor's Office

- **Topics:** Remote monitoring needs; Telegram bot for control; automated reporting
- **Decisions:** Build Telegram control bot (full control + free chat + alerts); automated email reports via Resend
- **Tasks done:** Implemented Telegram bot (menu, control, free chat, alerts); email reports module

### Meeting #9 — 07/05/2026

**Location:** Zoom

- **Topics:** Production deployment; system stability; client acceptance testing
- **Decisions:** Deploy to Railway (tarasa-history.com + SSL); acceptance testing with Tarasa; finalize Self-Healing
- **Tasks done:** Live deployment; custom domain + SSL; started acceptance testing; production fixes

### Meeting #10 — 11/06/2026

**Location:** Advisor's Office

- **Topics:** Final report structure; demo video; submission checklist
- **Decisions:** Report per college template; record demo video; update journal & task board; submit
- **Tasks done:** Final report draft; demo video recorded; journal & board updated; submission preparation

## Work Hours Tracking

- Week 1 (10–16/11) — 15h — Initial research, requirements meeting, scope
- Week 2 (17–23/11) — 18h — Technology research, tool comparison, architecture
- Week 3 (24–30/11) — 22h — Dev environment setup, POC, Node.js/TypeScript
- Week 4 (01–07/12) — 28h — Scraping module, Playwright, Facebook automation
- Week 5 (08–14/12) — 24h — Database schema (Prisma), migrations, data modeling
- Week 6 (15–21/12) — 26h — AI classification (OpenAI), prompt engineering, testing
- Week 7 (22–28/12) — 28h — Classification completion, Circuit Breaker, dashboard start
- Week 8 (29/12–04/01) — 30h — Message generation, multi-language, templates
- Week 9 (05–11/01) — 32h — Message sending, Messenger integration, rate limiting
- Week 10 (12–18/01) — 26h — Charts, Self-Healing system, Cron Jobs
- Week 11 (19–21/01) — 18h — Testing, bug fixes, refactoring, performance
- Week 12 (22–26/01) — 20h — Alpha report writing, diagrams, documentation
- Week 13 (27/01–02/02) — 16h — Post-alpha refactoring, deployment planning
- Week 14 (03–09/02) — 18h — Landing page development, RTL support
- Week 15 (10–16/02) — 16h — Landing page completion, Clipboard API + fallback
- Week 16 (17–23/02) — 14h — Admin Prompt Editor interface
- Week 17 (24/02–02/03) — 18h — Multi-language Dashboard (He/Ar/En)
- Week 18 (03–09/03) — 20h — Advanced search + CSV/Excel export
- Week 19 (10–16/03) — 16h — Search refinements, testing
- Week 20 (17–23/03) — 18h — Telegram Bot: commands and /menu control panel
- Week 21 (24–30/03) — 20h — Telegram Bot: free chat + real-time alerts
- Week 22 (31/03–06/04) — 18h — Automated email reports (Resend)
- Week 23 (07–13/04) — 16h — Email report formatting, Self-Healing improvements
- Week 24 (14–20/04) — 14h — Classification/quality scoring refinements
- Week 25 (21–27/04) — 16h — Duplicate-detection exploration, testing
- Week 26 (28/04–04/05) — 18h — Production deployment to Railway, environment config
- Week 27 (05–11/05) — 20h — Domain + SSL (tarasa-history.com), Cloudflare, migrations
- Week 28 (12–18/05) — 16h — Production bug fixes, monitoring, stability
- Week 29 (19–25/05) — 14h — Acceptance testing with the client
- Week 30 (26/05–01/06) — 16h — Performance tuning, documentation
- Week 31 (02–08/06) — 18h — Final report writing
- Week 32 (09–15/06) — 20h — Presentation, demo video, submission prep

**TOTAL: 629 hours** (Alpha phase: 287h · Post-alpha phase: 342h)

## Problems and Solutions

### Problem #1 — Facebook Rate Limiting
- **Date:** 28/11/2025
- **Description:** Facebook blocks rapid requests — receiving 429 errors.
- **Solution:** Added random delays (1–3s), implemented 3 fallback scraping methods, limited to 100 posts per session.
- **Time to Solve:** 8 hours

### Problem #2 — OpenAI API Timeouts
- **Date:** 20/12/2025
- **Description:** OpenAI API requests occasionally fail with timeouts.
- **Solution:** Implemented Circuit Breaker pattern with retry logic and cooldown periods.
- **Time to Solve:** 6 hours

### Problem #3 — Inaccurate Language Detection
- **Date:** 02/01/2026
- **Description:** Difficulty detecting mixed-language texts (Hebrew + English).
- **Solution:** Created regex-based RTL detection for Hebrew and Arabic characters.
- **Time to Solve:** 4 hours

### Problem #4 — Prisma Migration Conflicts
- **Date:** 06/01/2026
- **Description:** Migration conflicts when adding new fields to the schema.
- **Solution:** Reset migrations in development, created a unified migration, documented the schema.
- **Time to Solve:** 3 hours

### Problem #5 — Dashboard Performance Issues
- **Date:** 10/01/2026
- **Description:** Slow loading with large datasets (1000+ posts).
- **Solution:** Implemented pagination, lazy loading, and optimized database queries.
- **Time to Solve:** 5 hours

### Problem #6 — Facebook Session Expiration in Production
- **Date:** 18/02/2026
- **Description:** Authenticated Facebook sessions expire periodically and break scraping/sending; a non-technical admin needs to renew access without touching code.
- **Solution:** Added session-validity checks surfaced in the dashboard and Telegram bot, plus a guided renewal flow so the admin can refresh the session without technical setup.
- **Time to Solve:** 7 hours

### Problem #7 — Prisma Migrations on Railway Deployment
- **Date:** 30/04/2026
- **Description:** Database migrations failed during Railway deployment and the server did not bind correctly.
- **Solution:** Added `prisma migrate deploy` to the release step and bound the server to 0.0.0.0; verified environment configuration.
- **Time to Solve:** 5 hours

### Problem #8 — Cloudflare SSL Handshake on Custom Domain
- **Date:** 08/05/2026
- **Description:** SSL errors when mapping the custom domain tarasa-history.com through Cloudflare.
- **Solution:** Configured the correct Cloudflare SSL mode and DNS records to establish a valid end-to-end HTTPS connection.
- **Time to Solve:** 4 hours

### Problem #9 — Embedding the Next.js Dashboard inside Express
- **Date:** 13/05/2026
- **Description:** Routing conflicts when serving the Next.js 14 dashboard from the Express backend.
- **Solution:** Configured a custom server / proper request handling so the API and dashboard routes coexist without conflicts.
- **Time to Solve:** 4 hours

## Completed Work — Alpha Phase

**Scraping Module**
- Multi-Scraper architecture with 3 methods (Playwright, MBasic, Apify)
- Automatic group type detection (public/private)
- Author details extraction (name, profile link, profile picture)
- Rate-limiting handling with exponential backoff
- Error recovery and retry mechanisms

**AI Classification Module**
- Full integration with GPT-4o-mini
- Confidence score (0–100) for each post
- Circuit Breaker for failure prevention
- Batch processing for efficiency
- Classification caching to reduce API calls

**Message Generation Module**
- Automatic language detection (Hebrew/Arabic/English)
- Personalized messages in the author's native language
- Dynamic link generation with post reference
- Template system for different message types

**Message Sending Module**
- Facebook Messenger automation
- Daily quotas (20 messages maximum)
- Human-like delays (2–6 seconds, randomized)
- Session management and cookie handling
- Delivery-status tracking

**Dashboard**
- Full admin interface in Next.js 14
- Interactive charts (activity, classification distribution)
- Real-time debug console for monitoring
- Post management with filters and search
- Responsive design for all devices

**Infrastructure**
- PostgreSQL database with Prisma ORM
- Automated Cron Jobs for scheduling
- Self-Healing system for error detection and recovery
- Comprehensive logging with Winston
- Environment-based configuration

## Completed Work — Post-Alpha Phase (February–June 2026)

**Landing Page**
- Standalone story-submission landing page
- Full RTL support (Hebrew/Arabic)
- Copy-text button (Clipboard API + fallback)
- Mobile-responsive design

**Admin Tools**
- No-code Prompt Editor (adjust AI prompts without changing code)
- Multi-language Dashboard (Hebrew / Arabic / English)
- Advanced search (author, text, date, group) + CSV/Excel export

**Telegram Control Bot**
- Full remote control via /menu (Status & Health, Run Now, Posts, Messages, Groups, Session, Settings, Prompts, Search, Logs, Backup)
- Free-chat mode — ask the bot any question about the system
- Real-time alerts on important events

**Reporting & Automation**
- Automated email reports to the admin via Resend (author, group, confidence, date, text, links)
- Self-Healing improvements for error detection and recovery

**Deployment (Production)**
- Deployed to Railway with the custom domain tarasa-history.com + SSL
- Database migrations, environment configuration, continuous uptime
- Acceptance testing with the client (Tarasa)

**Deliverables**
- Final report, presentation, and demo video

## Project Status

Completed. All planned milestones were delivered. The system runs live in production at https://tarasa-history.com and has been validated by the client over an extended period of active use.

## Learning Resources

**Official Documentation Studied:** Playwright, OpenAI API, Prisma ORM, Next.js 14, Express.js, Tailwind CSS, Winston Logger, PostgreSQL, Telegram Bot API, Resend, Railway.

**New Tools Learned:**
- Playwright — browser automation, more stable than Puppeteer
- Prisma — modern ORM with excellent TypeScript support
- Recharts — React charting library
- Winston — professional logging system
- Apify — web scraping platform
- Telegram Bot API — remote control and notifications
- Railway — production deployment platform

## Insights and Lessons Learned

**What I Learned:**
- Architecture Planning — invest time in planning before coding
- Circuit Breaker Pattern — critical when working with external APIs
- Multi-Strategy Pattern — enables fallback when one strategy fails
- TypeScript Strict Mode — prevents many bugs during development
- Documentation — writing docs during development saves time later
- Production ≠ Local — deployment surfaced new issues (sessions, SSL, migrations) that required dedicated debugging

**What I Would Do Differently:**
- Start the proposal report earlier (it was submitted late)
- Write unit tests from the beginning
- Document code while developing, not at the end
- Set up a CI/CD pipeline earlier in the project

**Advisor Quote:** "The project demonstrates impressive architecture and proper use of modern technologies. Continue at this pace."

## Contact Information

- **GitHub Repository:** https://github.com/yousef-hamda/tarasa-historic-extractor
- **Student Email:** yousef.hamda@student.jce.ac.il
- **Advisor Email:** boris.gorlik@jce.ac.il