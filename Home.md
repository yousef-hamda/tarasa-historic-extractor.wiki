<html><head></head><body><h1>Project Journal — Tarasa Historic Story Extractor</h1>
<p><strong>Project Status: Completed ✅ — all planned milestones delivered. The system is live in production at https://tarasa-history.com.</strong></p>
<hr>
<h2>Project Details</h2>
<ul>
<li><strong>Student Name:</strong> Yousef Hasan Hamda</li>
<li><strong>Student ID:</strong> 324986116</li>
<li><strong>Academic Advisor:</strong> Mr. Boris Gorlik</li>
<li><strong>Client:</strong> Tarasa (Hi-Tech Company)</li>
<li><strong>Start Date:</strong> November 2025</li>
<li><strong>Completion Date:</strong> June 2026</li>
</ul>
<hr>
<h2>Timeline — Milestones</h2>

Milestone | Due | Status
-- | -- | --
Proposal Report | 10.12.2025 | ✅ Completed 07.01.2026 (Late)
Alpha Report | 26.01.2026 | ✅ Completed
Landing Page | 28.02.2026 | ✅ Completed
Multi-language Support | 31.03.2026 | ✅ Completed
Final Report | 02.07.2026 | ✅ Completed (June 2026)
Final Exam | 12.07.2026 | 🗓️ Scheduled


<p><strong>TOTAL: 629 hours</strong> (Alpha phase: 287h · Post-alpha phase: 342h)</p>
<hr>
<h2>Problems and Solutions</h2>
<h3>Problem #1 — Facebook Rate Limiting</h3>
<ul>
<li><strong>Date:</strong> 28/11/2025</li>
<li><strong>Description:</strong> Facebook blocks rapid requests — receiving 429 errors.</li>
<li><strong>Solution:</strong> Added random delays (1–3s), implemented 3 fallback scraping methods, limited to 100 posts per session.</li>
<li><strong>Time to Solve:</strong> 8 hours</li>
</ul>
<h3>Problem #2 — OpenAI API Timeouts</h3>
<ul>
<li><strong>Date:</strong> 20/12/2025</li>
<li><strong>Description:</strong> OpenAI API requests occasionally fail with timeouts.</li>
<li><strong>Solution:</strong> Implemented Circuit Breaker pattern with retry logic and cooldown periods.</li>
<li><strong>Time to Solve:</strong> 6 hours</li>
</ul>
<h3>Problem #3 — Inaccurate Language Detection</h3>
<ul>
<li><strong>Date:</strong> 02/01/2026</li>
<li><strong>Description:</strong> Difficulty detecting mixed-language texts (Hebrew + English).</li>
<li><strong>Solution:</strong> Created regex-based RTL detection for Hebrew and Arabic characters.</li>
<li><strong>Time to Solve:</strong> 4 hours</li>
</ul>
<h3>Problem #4 — Prisma Migration Conflicts</h3>
<ul>
<li><strong>Date:</strong> 06/01/2026</li>
<li><strong>Description:</strong> Migration conflicts when adding new fields to the schema.</li>
<li><strong>Solution:</strong> Reset migrations in development, created a unified migration, documented the schema.</li>
<li><strong>Time to Solve:</strong> 3 hours</li>
</ul>
<h3>Problem #5 — Dashboard Performance Issues</h3>
<ul>
<li><strong>Date:</strong> 10/01/2026</li>
<li><strong>Description:</strong> Slow loading with large datasets (1000+ posts).</li>
<li><strong>Solution:</strong> Implemented pagination, lazy loading, and optimized database queries.</li>
<li><strong>Time to Solve:</strong> 5 hours</li>
</ul>
<h3>Problem #6 — Facebook Session Expiration in Production</h3>
<ul>
<li><strong>Date:</strong> 18/02/2026</li>
<li><strong>Description:</strong> Authenticated Facebook sessions expire periodically and break scraping/sending; a non-technical admin needs to renew access without touching code.</li>
<li><strong>Solution:</strong> Added session-validity checks surfaced in the dashboard and Telegram bot, plus a guided renewal flow so the admin can refresh the session without technical setup.</li>
<li><strong>Time to Solve:</strong> 7 hours</li>
</ul>
<h3>Problem #7 — Prisma Migrations on Railway Deployment</h3>
<ul>
<li><strong>Date:</strong> 30/04/2026</li>
<li><strong>Description:</strong> Database migrations failed during Railway deployment and the server did not bind correctly.</li>
<li><strong>Solution:</strong> Added <code>prisma migrate deploy</code> to the release step and bound the server to <code>0.0.0.0</code>; verified environment configuration.</li>
<li><strong>Time to Solve:</strong> 5 hours</li>
</ul>
<h3>Problem #8 — Cloudflare SSL Handshake on Custom Domain</h3>
<ul>
<li><strong>Date:</strong> 08/05/2026</li>
<li><strong>Description:</strong> SSL errors when mapping the custom domain tarasa-history.com through Cloudflare.</li>
<li><strong>Solution:</strong> Configured the correct Cloudflare SSL mode and DNS records to establish a valid end-to-end HTTPS connection.</li>
<li><strong>Time to Solve:</strong> 4 hours</li>
</ul>
<h3>Problem #9 — Embedding the Next.js Dashboard inside Express</h3>
<ul>
<li><strong>Date:</strong> 13/05/2026</li>
<li><strong>Description:</strong> Routing conflicts when serving the Next.js 14 dashboard from the Express backend.</li>
<li><strong>Solution:</strong> Configured a custom server / proper request handling so the API and dashboard routes coexist without conflicts.</li>
<li><strong>Time to Solve:</strong> 4 hours</li>
</ul>
<hr>
<h2>Completed Work — Alpha Phase</h2>
<p><strong>Scraping Module</strong></p>
<ul>
<li>Multi-Scraper architecture with 3 methods (Playwright, MBasic, Apify)</li>
<li>Automatic group type detection (public/private)</li>
<li>Author details extraction (name, profile link, profile picture)</li>
<li>Rate-limiting handling with exponential backoff</li>
<li>Error recovery and retry mechanisms</li>
</ul>
<p><strong>AI Classification Module</strong></p>
<ul>
<li>Full integration with GPT-4o-mini</li>
<li>Confidence score (0–100) for each post</li>
<li>Circuit Breaker for failure prevention</li>
<li>Batch processing for efficiency</li>
<li>Classification caching to reduce API calls</li>
</ul>
<p><strong>Message Generation Module</strong></p>
<ul>
<li>Automatic language detection (Hebrew/Arabic/English)</li>
<li>Personalized messages in the author's native language</li>
<li>Dynamic link generation with post reference</li>
<li>Template system for different message types</li>
</ul>
<p><strong>Message Sending Module</strong></p>
<ul>
<li>Facebook Messenger automation</li>
<li>Daily quotas (20 messages maximum)</li>
<li>Human-like delays (2–6 seconds, randomized)</li>
<li>Session management and cookie handling</li>
<li>Delivery-status tracking</li>
</ul>
<p><strong>Dashboard</strong></p>
<ul>
<li>Full admin interface in Next.js 14</li>
<li>Interactive charts (activity, classification distribution)</li>
<li>Real-time debug console for monitoring</li>
<li>Post management with filters and search</li>
<li>Responsive design for all devices</li>
</ul>
<p><strong>Infrastructure</strong></p>
<ul>
<li>PostgreSQL database with Prisma ORM</li>
<li>Automated Cron Jobs for scheduling</li>
<li>Self-Healing system for error detection and recovery</li>
<li>Comprehensive logging with Winston</li>
<li>Environment-based configuration</li>
</ul>
<hr>
<h2>Completed Work — Post-Alpha Phase (February–June 2026)</h2>
<p><strong>Landing Page</strong></p>
<ul>
<li>Standalone story-submission landing page</li>
<li>Full RTL support (Hebrew/Arabic)</li>
<li>Copy-text button (Clipboard API + fallback)</li>
<li>Mobile-responsive design</li>
</ul>
<p><strong>Admin Tools</strong></p>
<ul>
<li>No-code Prompt Editor (adjust AI prompts without changing code)</li>
<li>Multi-language Dashboard (Hebrew / Arabic / English)</li>
<li>Advanced search (author, text, date, group) + CSV/Excel export</li>
</ul>
<p><strong>Telegram Control Bot</strong></p>
<ul>
<li>Full remote control via <code>/menu</code> (Status &amp; Health, Run Now, Posts, Messages, Groups, Session, Settings, Prompts, Search, Logs, Backup)</li>
<li>Free-chat mode — ask the bot any question about the system</li>
<li>Real-time alerts on important events</li>
</ul>
<p><strong>Reporting &amp; Automation</strong></p>
<ul>
<li>Automated email reports to the admin via Resend (full post details: author, group, confidence, date, text, links)</li>
<li>Self-Healing improvements for error detection and recovery</li>
</ul>
<p><strong>Deployment (Production)</strong></p>
<ul>
<li>Deployed to Railway with the custom domain tarasa-history.com + SSL</li>
<li>Database migrations, environment configuration, continuous uptime</li>
<li>Acceptance testing with the client (Tarasa)</li>
</ul>
<p><strong>Deliverables</strong></p>
<ul>
<li>Final report, presentation, and demo video</li>
</ul>
<hr>
<h2>Project Status</h2>
<p><strong>Completed.</strong> All planned milestones were delivered. The system runs live in production at https://tarasa-history.com and has been validated by the client over an extended period of active use.</p>
<hr>
<h2>Learning Resources</h2>
<p><strong>Official Documentation Studied:</strong> Playwright, OpenAI API, Prisma ORM, Next.js 14, Express.js, Tailwind CSS, Winston Logger, PostgreSQL, Telegram Bot API, Resend, Railway.</p>
<p><strong>New Tools Learned:</strong></p>
<ul>
<li><strong>Playwright</strong> — browser automation, more stable than Puppeteer</li>
<li><strong>Prisma</strong> — modern ORM with excellent TypeScript support</li>
<li><strong>Recharts</strong> — React charting library</li>
<li><strong>Winston</strong> — professional logging system</li>
<li><strong>Apify</strong> — web scraping platform</li>
<li><strong>Telegram Bot API</strong> — remote control and notifications</li>
<li><strong>Railway</strong> — production deployment platform</li>
</ul>
<hr>
<h2>Insights and Lessons Learned</h2>
<p><strong>What I Learned:</strong></p>
<ul>
<li><strong>Architecture Planning</strong> — invest time in planning before coding</li>
<li><strong>Circuit Breaker Pattern</strong> — critical when working with external APIs</li>
<li><strong>Multi-Strategy Pattern</strong> — enables fallback when one strategy fails</li>
<li><strong>TypeScript Strict Mode</strong> — prevents many bugs during development</li>
<li><strong>Documentation</strong> — writing docs during development saves time later</li>
<li><strong>Production ≠ Local</strong> — deployment surfaced new issues (sessions, SSL, migrations) that required dedicated debugging</li>
</ul>
<p><strong>What I Would Do Differently:</strong></p>
<ul>
<li>Start the proposal report earlier (it was submitted late)</li>
<li>Write unit tests from the beginning</li>
<li>Document code while developing, not at the end</li>
<li>Set up a CI/CD pipeline earlier in the project</li>
</ul>
<p><strong>Advisor Quote:</strong> "The project demonstrates impressive architecture and proper use of modern technologies. Continue at this pace."</p>
<hr>
<h2>Contact Information</h2>
<ul>
<li><strong>GitHub Repository:</strong> https://github.com/yousef-hamda/tarasa-historic-extractor</li>
<li><strong>Student Email:</strong> yousef.hamda@student.jce.ac.il</li>
<li><strong>Advisor Email:</strong> boris.gorlik@jce.ac.il</li>
</ul></body></html>