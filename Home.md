Project Journal - Tarasa Historic Story Extractor

Project Details

- Student Name: Yousef Hasan Hamda
- Student ID: 324986116
- Academic Advisor: Mr. Boris Gorlik
- Client: Tarasa (Hi-Tech Company)
- Start Date: November 2025
- Expected Completion: June 2026

---

Timeline - Milestones

1. Proposal Report - Due: 10.12.2025 - Completed: 07.01.2026 (Late)
2. alpha Report - Due: 26.01.2026 - Status: In Progress
3. Landing Page - Due: 28.02.2026 - Status: Planned
4. Multi-language Support - Due: 31.03.2026 - Status: Planned
5. Final Report - Due: 02.07.2026 - Status: Planned
6. Final Exam - Due: 12.07.2026 - Status: Planned

---

Meeting Summary with Advisor

 Meeting #1 - 12/11/2025 (Kickoff Meeting)

Location: Advisor's Office, Azrieli College

Topics Discussed:
- Project idea presentation: System for finding historic stories on social media
- Introduction to client (Tarasa) and their requirements
- Initial discussion about possible technologies

Decisions Made:
- Use Node.js + TypeScript for backend
- Use Next.js 14 for Dashboard
- Choose PostgreSQL as database

Tasks Completed:
- Research Facebook scraping options
- Explore OpenAI API for text classification
- Prepare initial proposal report

---

 Meeting #2 - 03/12/2025

Location: Zoom

Topics Discussed:
- Technology research review
- System architecture discussion
- Scraping module planning

Decisions Made:
- Use Playwright instead of Puppeteer (more stable)
- Use Apify for Facebook group scraping
- Implement 3 scraping methods: Playwright, MBasic, Apify

Tasks Completed:
- Complete proposal report
- Build scraping POC
- Start working on database schema

Notes: Proposal report was submitted 28 days late due to workload. Advisor approved continuation.

---

 Meeting #3 - 24/12/2025

Location: Advisor's Office

Topics Discussed:
- Successful POC demonstration for Facebook scraping
- Database model review with Prisma
- Classification module discussion

Decisions Made:
- Use GPT-4o-mini for cost efficiency
- Add confidence score (0-100) for each classification
- Implement Circuit Breaker pattern to prevent cascading failures

Tasks Completed:
- Complete classification module
- Start message generation module
- Build basic Dashboard

---

 Meeting #4 - 09/01/2026

Location: Zoom

Topics Discussed:
- Working classification module demonstration
- Message generation module review
- Initial Dashboard walkthrough

Decisions Made:
- Add support for Hebrew, Arabic, and English messages
- Limit to 20 messages per day (Facebook restriction)
- Add human-like delays (2-6 seconds) between messages

Tasks Completed:
- Complete message sending module
- Add charts and statistics to Dashboard
- Prepare alpha report

---

### Meeting #5 - 19/01/2026

Location: Advisor's Office

Topics Discussed:
- Complete system review
- Alpha report discussion
- Future work planning

Decisions Made:
- Add Self-Healing system for automatic error detection and recovery
- Plan Landing Page for story submission (future work)
- Add multi-language support to interface (future work)

Future Work Topics Agreed:
1. Standalone Landing Page for story submission
2. Admin Prompt Editor interface
3. Multi-language Dashboard support
4. Advanced database search
5. Story quality rating system

---

 Work Hours Tracking

Week 1 (10-16/11): 15 hours - Initial research, client requirements meeting, project scope definition

Week 2 (17-23/11): 18 hours - Technology research, tool comparison, architecture planning

Week 3 (24-30/11): 22 hours - Development environment setup, POC initiation, Node.js/TypeScript setup

Week 4 (01-07/12): 28 hours - Scraping module development, Playwright integration, Facebook automation

Week 5 (08-14/12): 24 hours - Database schema design with Prisma, migrations, data modeling

Week 6 (15-21/12): 26 hours - AI Classification module with OpenAI, prompt engineering, testing

Week 7 (22-28/12): 28 hours - Classification completion, Circuit Breaker implementation, Dashboard start

Week 8 (29/12-04/01): 30 hours - Message generation module, multi-language support, template system

Week 9 (05-11/01): 32 hours - Message sending module, Facebook Messenger integration, rate limiting

Week 10 (12-18/01): 26 hours - Charts implementation, Self-Healing system, Cron Jobs setup

Week 11 (19-21/01): 18 hours - Testing, bug fixes, code refactoring, performance optimization

Week 12 (22-26/01): 20 hours - Alpha report writing, diagrams creation, documentation

TOTAL: 287 hours

---

 Problems and Solutions

 Problem #1: Facebook Rate Limiting
- Date: 28/11/2025
- Description: Facebook blocks rapid requests - receiving 429 error
- Solution: Added random delays between requests (1-3 seconds), implemented 3 different scraping methods as fallback, limited rate to 100 posts per scraping session
- Time to Solve: 8 hours

 Problem #2: OpenAI API Timeouts
- Date: 20/12/2025
- Description: OpenAI API requests occasionally fail with timeout
- Solution: Implemented Circuit Breaker pattern with retry logic and cooldown periods
- Time to Solve: 6 hours

 Problem #3: Inaccurate Language Detection
- Date: 02/01/2026
- Description: Difficulty detecting mixed-language texts (Hebrew + English)
- Solution: Created regex-based RTL detection for Hebrew and Arabic characters
- Time to Solve: 4 hours

 Problem #4: Prisma Migration Conflicts
- Date: 06/01/2026
- Description: Migration conflicts when adding new fields to schema
- Solution: Reset migrations in development, created unified migration, documented schema
- Time to Solve: 3 hours

 Problem #5: Dashboard Performance Issues
- Date: 10/01/2026
- Description: Slow loading with large datasets (1000+ posts)
- Solution: Implemented pagination, lazy loading, and optimized database queries
- Time to Solve: 5 hours

---

 Completed Work (Alpha Report)

 Scraping Module
- Multi-Scraper architecture with 3 methods (Playwright, MBasic, Apify)
- Automatic group type detection (public/private)
- Author details extraction (name, profile link, profile picture)
- Rate limiting handling with exponential backoff
- Error recovery and retry mechanisms

 AI Classification Module
- Full integration with GPT-4o-mini
- Confidence score (0-100) for each post
- Circuit Breaker for failure prevention
- Batch processing for efficiency
- Classification caching to reduce API calls

 Message Generation Module
- Automatic language detection (Hebrew/Arabic/English)
- Personalized messages in author's native language
- Dynamic link generation with post reference
- Template system for different message types

 Message Sending Module
- Facebook Messenger automation
- Daily quotas (20 messages maximum)
- Human-like delays (2-6 seconds random)
- Session management and cookie handling
- Delivery status tracking

 Dashboard
- Full admin interface in Next.js 14
- Interactive charts (Activity Charts, Classification Distribution)
- Real-time Debug Console for monitoring
- Post management with filters and search
- Responsive design for all devices

 Infrastructure
- PostgreSQL database with Prisma ORM
- Automated Cron Jobs for scheduling
- Self-Healing system for error detection and recovery
- Comprehensive logging with Winston
- Environment-based configuration

---

 Future Work (After Alpha Report)

 February 2026 - Landing Page
- Create standalone landing page for story submission
- RTL support for Hebrew and Arabic
- Copy Text button with Clipboard API and fallback
- Automatic redirect to tarasa.me after copying
- Mobile-responsive design

### March 2026 - Interface Improvements
- Admin Prompt Editor interface
- Multi-language Dashboard support (Hebrew, Arabic, English)
- Advanced search (by author, text, date, group)
- Export search results to CSV/Excel

 April-May 2026 - Advanced Features
- Story quality rating system (1-5 stars)
- Push notifications for high-quality stories
- Telegram Bot integration for remote monitoring
- A/B Testing system for different message templates
- Automated weekly email reports
- AI-powered duplicate story detection

 June 2026 - Completion
- Comprehensive acceptance testing
- Final report writing
- Final exam preparation
- System deployment and handover to client

---

 Learning Resources

 Official Documentation Studied:
- Playwright: [text](url)
- OpenAI API: [text](url)
- Prisma ORM: [text](url)
- Next.js 14: [text](url)
- Express.js: [text](url)
- Tailwind CSS: [text](url)
- Winston Logger: [text](url)
- PostgreSQL: [text](url)

 New Tools Learned:
- Playwright - Browser automation, more stable than Puppeteer
- Prisma - Modern ORM with excellent TypeScript support
- Recharts - React charting library
- Winston - Professional logging system
- Apify - Web scraping platform

---

 Insights and Lessons Learned

 What I Learned:
1. Architecture Planning - Important to invest time in planning before coding
2. Circuit Breaker Pattern - Critical when working with external APIs
3. Multi-Strategy Pattern - Enables fallback when one strategy fails
4. TypeScript Strict Mode - Prevents many bugs during development
5. Documentation - Writing docs during development saves time later

 What I Would Do Differently:
1. Start the proposal report earlier (was submitted late)
2. Write unit tests from the beginning
3. Document code while developing, not at the end
4. Set up CI/CD pipeline earlier in the project

 Advisor Quote:
"The project demonstrates impressive architecture and proper use of modern technologies. Continue at this pace."

---

 Contact Information

- GitHub Repository: https://github.com/yousef-hamda/tarasa-historic-extractor
- Student Email: yousef.hamda@student.jce.ac.il
- Advisor Email: boris.gorlik@jce.ac.il

---

Last Updated: 21/01/2026