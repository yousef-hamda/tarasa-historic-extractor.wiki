<h1 class="text-text-100 mt-3 -mb-1 text-[1.375rem] font-bold" data-sourcepos="1:1-1:52;0-51">Project Journal — Tarasa Historic Story Extractor</h1>

<p class="font-claude-response-body break-words whitespace-normal" data-sourcepos="3:1-3:132;53-184"><strong>Project Status: Completed ✅ — all planned milestones delivered. The system is live in production at <a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="https://tarasa-history.com">https://tarasa-history.com</a>.</strong></p>

<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold" data-sourcepos="7:1-7:19;191-209">Project Details</h2>

<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" data-sourcepos="9:1-14:33;211-422">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="9:1-9:39;211-249"><strong>Student Name:</strong> Yousef Hasan Hamda</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="10:1-10:28;250-277"><strong>Student ID:</strong> 324986116</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="11:1-11:41;278-318"><strong>Academic Advisor:</strong> Mr. Boris Gorlik</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="12:1-12:39;319-357"><strong>Client:</strong> Tarasa (Hi-Tech Company)</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="13:1-13:32;358-389"><strong>Start Date:</strong> November 2025</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="14:1-14:33;390-422"><strong>Completion Date:</strong> June 2026</li>
</ul>

<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold" data-sourcepos="18:1-18:25;429-453">Timeline — Milestones</h2>

<div class="overflow-x-auto w-full px-2 mb-6" data-sourcepos="20:1-27:44;455-804">
Milestone | Due | Status
-- | -- | --
Proposal Report | 10.12.2025 | ✅ Completed 07.01.2026 (Late)
Alpha Report | 26.01.2026 | ✅ Completed
Landing Page | 28.02.2026 | ✅ Completed
Multi-language Support | 31.03.2026 | ✅ Completed
Final Report | 02.07.2026 | ✅ Completed (June 2026)
Final Exam | 12.07.2026 | 🗓️ Scheduled

</div>

<p class="font-claude-response-body break-words whitespace-normal" data-sourcepos="237:1-237:66;7965-8030"><strong>TOTAL: 629 hours</strong> (Alpha phase: 287h · Post-alpha phase: 342h)</p>

<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold" data-sourcepos="241:1-241:26;8037-8062">Problems and Solutions</h2>

<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold" data-sourcepos="243:1-243:40;8064-8103">Problem #1 — Facebook Rate Limiting</h3>

<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" data-sourcepos="244:1-247:29;8104-8348">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="244:1-244:23;8104-8126"><strong>Date:</strong> 28/11/2025</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="245:1-245:74;8127-8200"><strong>Description:</strong> Facebook blocks rapid requests — receiving 429 errors.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="246:1-246:119;8201-8319"><strong>Solution:</strong> Added random delays (1–3s), implemented 3 fallback scraping methods, limited to 100 posts per session.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="247:1-247:29;8320-8348"><strong>Time to Solve:</strong> 8 hours</li>
</ul>

<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold" data-sourcepos="249:1-249:37;8350-8386">Problem #2 — OpenAI API Timeouts</h3>

<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" data-sourcepos="250:1-253:29;8387-8601">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="250:1-250:23;8387-8409"><strong>Date:</strong> 20/12/2025</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="251:1-251:72;8410-8481"><strong>Description:</strong> OpenAI API requests occasionally fail with timeouts.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="252:1-252:91;8482-8572"><strong>Solution:</strong> Implemented Circuit Breaker pattern with retry logic and cooldown periods.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="253:1-253:29;8573-8601"><strong>Time to Solve:</strong> 6 hours</li>
</ul>

<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold" data-sourcepos="255:1-255:47;8603-8649">Problem #3 — Inaccurate Language Detection</h3>

<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" data-sourcepos="256:1-259:29;8650-8866">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="256:1-256:23;8650-8672"><strong>Date:</strong> 02/01/2026</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="257:1-257:81;8673-8753"><strong>Description:</strong> Difficulty detecting mixed-language texts (Hebrew + English).</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="258:1-258:84;8754-8837"><strong>Solution:</strong> Created regex-based RTL detection for Hebrew and Arabic characters.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="259:1-259:29;8838-8866"><strong>Time to Solve:</strong> 4 hours</li>
</ul>

<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold" data-sourcepos="261:1-261:44;8868-8911">Problem #4 — Prisma Migration Conflicts</h3>

<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" data-sourcepos="262:1-265:29;8912-9141">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="262:1-262:23;8912-8934"><strong>Date:</strong> 06/01/2026</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="263:1-263:77;8935-9011"><strong>Description:</strong> Migration conflicts when adding new fields to the schema.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="264:1-264:101;9012-9112"><strong>Solution:</strong> Reset migrations in development, created a unified migration, documented the schema.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="265:1-265:29;9113-9141"><strong>Time to Solve:</strong> 3 hours</li>
</ul>

<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold" data-sourcepos="267:1-267:46;9143-9188">Problem #5 — Dashboard Performance Issues</h3>

<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" data-sourcepos="268:1-271:29;9189-9393">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="268:1-268:23;9189-9211"><strong>Date:</strong> 10/01/2026</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="269:1-269:67;9212-9278"><strong>Description:</strong> Slow loading with large datasets (1000+ posts).</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="270:1-270:86;9279-9364"><strong>Solution:</strong> Implemented pagination, lazy loading, and optimized database queries.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="271:1-271:29;9365-9393"><strong>Time to Solve:</strong> 5 hours</li>
</ul>

<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold" data-sourcepos="273:1-273:59;9395-9453">Problem #6 — Facebook Session Expiration in Production</h3>

<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" data-sourcepos="274:1-277:29;9454-9850">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="274:1-274:23;9454-9476"><strong>Date:</strong> 18/02/2026</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="275:1-275:166;9477-9642"><strong>Description:</strong> Authenticated Facebook sessions expire periodically and break scraping/sending; a non-technical admin needs to renew access without touching code.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="276:1-276:179;9643-9821"><strong>Solution:</strong> Added session-validity checks surfaced in the dashboard and Telegram bot, plus a guided renewal flow so the admin can refresh the session without technical setup.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="277:1-277:29;9822-9850"><strong>Time to Solve:</strong> 7 hours</li>
</ul>

<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold" data-sourcepos="279:1-279:57;9852-9908">Problem #7 — Prisma Migrations on Railway Deployment</h3>

<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" data-sourcepos="280:1-283:29;9909-10208">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="280:1-280:23;9909-9931"><strong>Date:</strong> 30/04/2026</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="281:1-281:111;9932-10042"><strong>Description:</strong> Database migrations failed during Railway deployment and the server did not bind correctly.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="282:1-282:137;10043-10179"><strong>Solution:</strong> Added <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">prisma migrate deploy</code> to the release step and bound the server to <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">0.0.0.0</code>; verified environment configuration.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="283:1-283:29;10180-10208"><strong>Time to Solve:</strong> 5 hours</li>
</ul>

<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold" data-sourcepos="285:1-285:59;10210-10268">Problem #8 — Cloudflare SSL Handshake on Custom Domain</h3>

<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" data-sourcepos="286:1-289:29;10269-10545">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="286:1-286:23;10269-10291"><strong>Date:</strong> 08/05/2026</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="287:1-287:100;10292-10391"><strong>Description:</strong> SSL errors when mapping the custom domain tarasa-history.com through Cloudflare.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="288:1-288:125;10392-10516"><strong>Solution:</strong> Configured the correct Cloudflare SSL mode and DNS records to establish a valid end-to-end HTTPS connection.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="289:1-289:29;10517-10545"><strong>Time to Solve:</strong> 4 hours</li>
</ul>

<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold" data-sourcepos="291:1-291:64;10547-10610">Problem #9 — Embedding the Next.js Dashboard inside Express</h3>

<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" data-sourcepos="292:1-295:29;10611-10891">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="292:1-292:23;10611-10633"><strong>Date:</strong> 13/05/2026</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="293:1-293:101;10634-10734"><strong>Description:</strong> Routing conflicts when serving the Next.js 14 dashboard from the Express backend.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="294:1-294:128;10735-10862"><strong>Solution:</strong> Configured a custom server / proper request handling so the API and dashboard routes coexist without conflicts.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="295:1-295:29;10863-10891"><strong>Time to Solve:</strong> 4 hours</li>
</ul>

<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold" data-sourcepos="299:1-299:32;10898-10929">Completed Work — Alpha Phase</h2>

<p class="font-claude-response-body break-words whitespace-normal" data-sourcepos="301:1-301:20;10931-10950"><strong>Scraping Module</strong></p>

<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" data-sourcepos="302:1-306:38;10951-11226">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="302:1-302:72;10951-11022">Multi-Scraper architecture with 3 methods (Playwright, MBasic, Apify)</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="303:1-303:50;11023-11072">Automatic group type detection (public/private)</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="304:1-304:66;11073-11138">Author details extraction (name, profile link, profile picture)</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="305:1-305:50;11139-11188">Rate-limiting handling with exponential backoff</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="306:1-306:38;11189-11226">Error recovery and retry mechanisms</li>
</ul>

<p class="font-claude-response-body break-words whitespace-normal" data-sourcepos="308:1-308:29;11228-11256"><strong>AI Classification Module</strong></p>

<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" data-sourcepos="309:1-313:45;11257-11453">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="309:1-309:36;11257-11292">Full integration with GPT-4o-mini</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="310:1-310:41;11293-11333">Confidence score (0–100) for each post</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="311:1-311:41;11334-11374">Circuit Breaker for failure prevention</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="312:1-312:34;11375-11408">Batch processing for efficiency</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="313:1-313:45;11409-11453">Classification caching to reduce API calls</li>
</ul>

<p class="font-claude-response-body break-words whitespace-normal" data-sourcepos="315:1-315:30;11455-11484"><strong>Message Generation Module</strong></p>

<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" data-sourcepos="316:1-319:46;11485-11687">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="316:1-316:55;11485-11539">Automatic language detection (Hebrew/Arabic/English)</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="317:1-317:56;11540-11595">Personalized messages in the author's native language</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="318:1-318:46;11596-11641">Dynamic link generation with post reference</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="319:1-319:46;11642-11687">Template system for different message types</li>
</ul>

<p class="font-claude-response-body break-words whitespace-normal" data-sourcepos="321:1-321:27;11689-11715"><strong>Message Sending Module</strong></p>

<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" data-sourcepos="322:1-326:27;11716-11898">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="322:1-322:32;11716-11747">Facebook Messenger automation</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="323:1-323:37;11748-11784">Daily quotas (20 messages maximum)</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="324:1-324:46;11785-11830">Human-like delays (2–6 seconds, randomized)</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="325:1-325:41;11831-11871">Session management and cookie handling</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="326:1-326:27;11872-11898">Delivery-status tracking</li>
</ul>

<p class="font-claude-response-body break-words whitespace-normal" data-sourcepos="328:1-328:14;11900-11913"><strong>Dashboard</strong></p>

<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" data-sourcepos="329:1-333:36;11914-12130">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="329:1-329:37;11914-11950">Full admin interface in Next.js 14</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="330:1-330:61;11951-12011">Interactive charts (activity, classification distribution)</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="331:1-331:41;12012-12052">Real-time debug console for monitoring</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="332:1-332:42;12053-12094">Post management with filters and search</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="333:1-333:36;12095-12130">Responsive design for all devices</li>
</ul>

<p class="font-claude-response-body break-words whitespace-normal" data-sourcepos="335:1-335:19;12132-12150"><strong>Infrastructure</strong></p>

<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" data-sourcepos="336:1-340:34;12151-12351">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="336:1-336:38;12151-12188">PostgreSQL database with Prisma ORM</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="337:1-337:37;12189-12225">Automated Cron Jobs for scheduling</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="338:1-338:55;12226-12280">Self-Healing system for error detection and recovery</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="339:1-339:37;12281-12317">Comprehensive logging with Winston</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="340:1-340:34;12318-12351">Environment-based configuration</li>
</ul>

<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold" data-sourcepos="344:1-344:58;12358-12415">Completed Work — Post-Alpha Phase (February–June 2026)</h2>

<p class="font-claude-response-body break-words whitespace-normal" data-sourcepos="346:1-346:17;12417-12433"><strong>Landing Page</strong></p>

<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" data-sourcepos="347:1-350:27;12434-12584">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="347:1-347:43;12434-12476">Standalone story-submission landing page</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="348:1-348:35;12477-12511">Full RTL support (Hebrew/Arabic)</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="349:1-349:46;12512-12557">Copy-text button (Clipboard API + fallback)</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="350:1-350:27;12558-12584">Mobile-responsive design</li>
</ul>

<p class="font-claude-response-body break-words whitespace-normal" data-sourcepos="352:1-352:16;12586-12601"><strong>Admin Tools</strong></p>

<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" data-sourcepos="353:1-355:65;12602-12787">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="353:1-353:66;12602-12667">No-code Prompt Editor (adjust AI prompts without changing code)</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="354:1-354:55;12668-12722">Multi-language Dashboard (Hebrew / Arabic / English)</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="355:1-355:65;12723-12787">Advanced search (author, text, date, group) + CSV/Excel export</li>
</ul>

<p class="font-claude-response-body break-words whitespace-normal" data-sourcepos="357:1-357:25;12789-12813"><strong>Telegram Control Bot</strong></p>

<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" data-sourcepos="358:1-360:39;12814-13049">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="358:1-358:136;12814-12949">Full remote control via <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">/menu</code> (Status &amp; Health, Run Now, Posts, Messages, Groups, Session, Settings, Prompts, Search, Logs, Backup)</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="359:1-359:61;12950-13010">Free-chat mode — ask the bot any question about the system</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="360:1-360:39;13011-13049">Real-time alerts on important events</li>
</ul>

<p class="font-claude-response-body break-words whitespace-normal" data-sourcepos="362:1-362:27;13051-13077"><strong>Reporting &amp; Automation</strong></p>

<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" data-sourcepos="363:1-364:61;13078-13254">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="363:1-363:116;13078-13193">Automated email reports to the admin via Resend (full post details: author, group, confidence, date, text, links)</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="364:1-364:61;13194-13254">Self-Healing improvements for error detection and recovery</li>
</ul>

<p class="font-claude-response-body break-words whitespace-normal" data-sourcepos="366:1-366:28;13256-13283"><strong>Deployment (Production)</strong></p>

<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" data-sourcepos="367:1-369:46;13284-13467">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="367:1-367:70;13284-13353">Deployed to Railway with the custom domain tarasa-history.com + SSL</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="368:1-368:68;13354-13421">Database migrations, environment configuration, continuous uptime</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="369:1-369:46;13422-13467">Acceptance testing with the client (Tarasa)</li>
</ul>

<p class="font-claude-response-body break-words whitespace-normal" data-sourcepos="371:1-371:17;13469-13485"><strong>Deliverables</strong></p>

<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" data-sourcepos="372:1-372:45;13486-13530">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="372:1-372:45;13486-13530">Final report, presentation, and demo video</li>
</ul>

<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold" data-sourcepos="376:1-376:18;13537-13554">Project Status</h2>

<p class="font-claude-response-body break-words whitespace-normal" data-sourcepos="378:1-378:195;13556-13750"><strong>Completed.</strong> All planned milestones were delivered. The system runs live in production at <a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="https://tarasa-history.com">https://tarasa-history.com</a> and has been validated by the client over an extended period of active use.</p>

<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold" data-sourcepos="382:1-382:22;13757-13778">Learning Resources</h2>

<p class="font-claude-response-body break-words whitespace-normal" data-sourcepos="384:1-384:173;13780-13952"><strong>Official Documentation Studied:</strong> Playwright, OpenAI API, Prisma ORM, Next.js 14, Express.js, Tailwind CSS, Winston Logger, PostgreSQL, Telegram Bot API, Resend, Railway.</p>

<p class="font-claude-response-body break-words whitespace-normal" data-sourcepos="386:1-386:23;13954-13976"><strong>New Tools Learned:</strong></p>

<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" data-sourcepos="387:1-393:47;13977-14327">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="387:1-387:66;13977-14042"><strong>Playwright</strong> — browser automation, more stable than Puppeteer</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="388:1-388:60;14043-14102"><strong>Prisma</strong> — modern ORM with excellent TypeScript support</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="389:1-389:40;14103-14142"><strong>Recharts</strong> — React charting library</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="390:1-390:44;14143-14186"><strong>Winston</strong> — professional logging system</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="391:1-391:36;14187-14222"><strong>Apify</strong> — web scraping platform</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="392:1-392:58;14223-14280"><strong>Telegram Bot API</strong> — remote control and notifications</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="393:1-393:47;14281-14327"><strong>Railway</strong> — production deployment platform</li>
</ul>

<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold" data-sourcepos="397:1-397:32;14334-14365">Insights and Lessons Learned</h2>

<p class="font-claude-response-body break-words whitespace-normal" data-sourcepos="399:1-399:20;14367-14386"><strong>What I Learned:</strong></p>

<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" data-sourcepos="400:1-405:120;14387-14859">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="400:1-400:68;14387-14454"><strong>Architecture Planning</strong> — invest time in planning before coding</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="401:1-401:73;14455-14527"><strong>Circuit Breaker Pattern</strong> — critical when working with external APIs</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="402:1-402:72;14528-14599"><strong>Multi-Strategy Pattern</strong> — enables fallback when one strategy fails</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="403:1-403:69;14600-14668"><strong>TypeScript Strict Mode</strong> — prevents many bugs during development</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="404:1-404:71;14669-14739"><strong>Documentation</strong> — writing docs during development saves time later</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="405:1-405:120;14740-14859"><strong>Production ≠ Local</strong> — deployment surfaced new issues (sessions, SSL, migrations) that required dedicated debugging</li>
</ul>

<p class="font-claude-response-body break-words whitespace-normal" data-sourcepos="407:1-407:33;14861-14893"><strong>What I Would Do Differently:</strong></p>

<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" data-sourcepos="408:1-411:49;14894-15089">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="408:1-408:60;14894-14953">Start the proposal report earlier (it was submitted late)</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="409:1-409:38;14954-14991">Write unit tests from the beginning</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="410:1-410:49;14992-15040">Document code while developing, not at the end</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="411:1-411:49;15041-15089">Set up a CI/CD pipeline earlier in the project</li>
</ul>

<p class="font-claude-response-body break-words whitespace-normal" data-sourcepos="413:1-413:132;15091-15222"><strong>Advisor Quote:</strong> "The project demonstrates impressive architecture and proper use of modern technologies. Continue at this pace."</p>

<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold" data-sourcepos="417:1-417:23;15229-15251">Contact Information</h2>

<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3" data-sourcepos="419:1-421:44;15253-15431">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="419:1-419:83;15253-15335"><strong>GitHub Repository:</strong> <a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="https://github.com/yousef-hamda/tarasa-historic-extractor">https://github.com/yousef-hamda/tarasa-historic-extractor</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="420:1-420:52;15336-15387"><strong>Student Email:</strong> <a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="mailto:yousef.hamda@student.jce.ac.il">yousef.hamda@student.jce.ac.il</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="421:1-421:44;15388-15431"><strong>Advisor Email:</strong> <a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="mailto:boris.gorlik@jce.ac.il">boris.gorlik@jce.ac.il</a></li></ul>Project Journal — Tarasa Historic Story Extractor

Project Status: Completed ✅ — all planned milestones delivered. The system is live in production at https://tarasa-history.com/.


Project Details


Student Name: Yousef Hasan Hamda
Student ID: 324986116
Academic Advisor: Mr. Boris Gorlik
Client: Tarasa (Hi-Tech Company)
Start Date: November 2025
Completion Date: June 2026



Timeline — Milestones

MilestoneDueStatusProposal Report10.12.2025✅ Completed 07.01.2026 (Late)Alpha Report26.01.2026✅ CompletedLanding Page28.02.2026✅ CompletedMulti-language Support31.03.2026✅ CompletedFinal Report02.07.2026✅ Completed (June 2026)Final Exam12.07.2026🗓️ Scheduled


Meeting Summaries with Advisor

Meeting #1 — 12/11/2025 (Kickoff Meeting)

Location: Advisor's Office, Azrieli College
Topics Discussed:


Project idea presentation: System for finding historic stories on social media
Introduction to client (Tarasa) and their requirements
Initial discussion about possible technologies


Decisions Made:


Use Node.js + TypeScript for backend
Use Next.js 14 for Dashboard
Choose PostgreSQL as database


Tasks Completed:


Research Facebook scraping options
Explore OpenAI API for text classification
Prepare initial proposal report


Meeting #2 — 03/12/2025

Location: Zoom
Topics Discussed:


Technology research review
System architecture discussion
Scraping module planning


Decisions Made:


Use Playwright instead of Puppeteer (more stable)
Use Apify for Facebook group scraping
Implement 3 scraping methods: Playwright, MBasic, Apify


Tasks Completed:


Complete proposal report
Build scraping POC
Start working on database schema


Notes: Proposal report was submitted 28 days late due to workload. Advisor approved continuation.

Meeting #3 — 24/12/2025

Location: Advisor's Office
Topics Discussed:


Successful POC demonstration for Facebook scraping
Database model review with Prisma
Classification module discussion


Decisions Made:


Use GPT-4o-mini for cost efficiency
Add confidence score (0–100) for each classification
Implement Circuit Breaker pattern to prevent cascading failures


Tasks Completed:


Complete classification module
Start message generation module
Build basic Dashboard


Meeting #4 — 09/01/2026

Location: Zoom
Topics Discussed:


Working classification module demonstration
Message generation module review
Initial Dashboard walkthrough


Decisions Made:


Add support for Hebrew, Arabic, and English messages
Limit to 20 messages per day (Facebook restriction)
Add human-like delays (2–6 seconds) between messages


Tasks Completed:


Complete message sending module
Add charts and statistics to Dashboard
Prepare alpha report


Meeting #5 — 19/01/2026

Location: Advisor's Office
Topics Discussed:


Complete system review
Alpha report discussion
Future work planning


Decisions Made:


Add Self-Healing system for automatic error detection and recovery
Plan Landing Page for story submission
Add multi-language support to interface


Meeting #6 — 06/02/2026 (Post-Alpha Planning)

Location: Advisor's Office
Topics Discussed:


Alpha report feedback
Plan for the post-alpha development phase
Production deployment strategy


Decisions Made:


Build a standalone landing page for story submission (RTL + copy-to-clipboard)
Plan production deployment on Railway
Prioritize admin tooling (Prompt Editor, advanced search)


Tasks Completed:


Incorporated alpha feedback
Defined deployment plan
Started landing page development


Meeting #7 — 05/03/2026

Location: Zoom
Topics Discussed:


Landing page demonstration
Admin interface improvements
Multi-language dashboard and advanced search


Decisions Made:


Add a no-code Prompt Editor for tuning the AI
Add Hebrew / Arabic / English dashboard support
Add advanced search with CSV/Excel export


Tasks Completed:


Completed landing page
Implemented Prompt Editor
Implemented multi-language dashboard and advanced search + export


Meeting #8 — 02/04/2026

Location: Advisor's Office
Topics Discussed:


Remote monitoring needs
Telegram bot for system control
Automated reporting to the admin


Decisions Made:


Build a Telegram control bot (full control + free chat + real-time alerts)
Add automated email reports via Resend


Tasks Completed:


Implemented the Telegram bot (menu, control, free chat, alerts)
Implemented the automated email reports module


Meeting #9 — 07/05/2026

Location: Zoom
Topics Discussed:


Production deployment and system stability
Acceptance testing with the client


Decisions Made:


Deploy to Railway with the custom domain tarasa-history.com + SSL
Run acceptance testing with Tarasa
Finalize the Self-Healing mechanism


Tasks Completed:


System deployed live to production
Custom domain + SSL configured
Began client acceptance testing; fixed production issues


Meeting #10 — 11/06/2026

Location: Advisor's Office
Topics Discussed:


Final report structure
Demo video
Submission checklist


Decisions Made:


Structure the final report per the college template
Record the demo video
Update the project journal and task board, then submit


Tasks Completed:


Final report draft
Demo video recorded
Project journal and task board updated
Submission preparation



Work Hours Tracking

WeekDatesHoursFocus110–16/1115Initial research, client requirements meeting, project scope217–23/1118Technology research, tool comparison, architecture planning324–30/1122Dev environment setup, POC, Node.js/TypeScript setup401–07/1228Scraping module, Playwright integration, Facebook automation508–14/1224Database schema design (Prisma), migrations, data modeling615–21/1226AI classification (OpenAI), prompt engineering, testing722–28/1228Classification completion, Circuit Breaker, Dashboard start829/12–04/0130Message generation, multi-language support, templates905–11/0132Message sending, Messenger integration, rate limiting1012–18/0126Charts, Self-Healing system, Cron Jobs1119–21/0118Testing, bug fixes, refactoring, performance1222–26/0120Alpha report writing, diagrams, documentation1327/01–02/0216Post-alpha refactoring, deployment planning1403–09/0218Landing page development, RTL support1510–16/0216Landing page completion, Clipboard API + fallback1617–23/0214Admin Prompt Editor interface1724/02–02/0318Multi-language Dashboard (He/Ar/En)1803–09/0320Advanced search + CSV/Excel export1910–16/0316Search refinements, testing2017–23/0318Telegram Bot — commands and /menu control panel2124–30/0320Telegram Bot — free chat + real-time alerts2231/03–06/0418Automated email reports (Resend)2307–13/0416Email report formatting, Self-Healing improvements2414–20/0414Classification/quality scoring refinements2521–27/0416Duplicate-detection exploration, testing2628/04–04/0518Production deployment to Railway, environment config2705–11/0520Domain + SSL (tarasa-history.com), Cloudflare, migrations2812–18/0516Production bug fixes, monitoring, stability2919–25/0514Acceptance testing with the client3026/05–01/0616Performance tuning, documentation3102–08/0618Final report writing3209–15/0620Presentation, demo video, submission prep

TOTAL: 629 hours (Alpha phase: 287h · Post-alpha phase: 342h)


Problems and Solutions

Problem #1 — Facebook Rate Limiting


Date: 28/11/2025
Description: Facebook blocks rapid requests — receiving 429 errors.
Solution: Added random delays (1–3s), implemented 3 fallback scraping methods, limited to 100 posts per session.
Time to Solve: 8 hours


Problem #2 — OpenAI API Timeouts


Date: 20/12/2025
Description: OpenAI API requests occasionally fail with timeouts.
Solution: Implemented Circuit Breaker pattern with retry logic and cooldown periods.
Time to Solve: 6 hours


Problem #3 — Inaccurate Language Detection


Date: 02/01/2026
Description: Difficulty detecting mixed-language texts (Hebrew + English).
Solution: Created regex-based RTL detection for Hebrew and Arabic characters.
Time to Solve: 4 hours


Problem #4 — Prisma Migration Conflicts


Date: 06/01/2026
Description: Migration conflicts when adding new fields to the schema.
Solution: Reset migrations in development, created a unified migration, documented the schema.
Time to Solve: 3 hours


Problem #5 — Dashboard Performance Issues


Date: 10/01/2026
Description: Slow loading with large datasets (1000+ posts).
Solution: Implemented pagination, lazy loading, and optimized database queries.
Time to Solve: 5 hours


Problem #6 — Facebook Session Expiration in Production


Date: 18/02/2026
Description: Authenticated Facebook sessions expire periodically and break scraping/sending; a non-technical admin needs to renew access without touching code.
Solution: Added session-validity checks surfaced in the dashboard and Telegram bot, plus a guided renewal flow so the admin can refresh the session without technical setup.
Time to Solve: 7 hours


Problem #7 — Prisma Migrations on Railway Deployment


Date: 30/04/2026
Description: Database migrations failed during Railway deployment and the server did not bind correctly.
Solution: Added prisma migrate deploy to the release step and bound the server to 0.0.0.0; verified environment configuration.
Time to Solve: 5 hours


Problem #8 — Cloudflare SSL Handshake on Custom Domain


Date: 08/05/2026
Description: SSL errors when mapping the custom domain tarasa-history.com through Cloudflare.
Solution: Configured the correct Cloudflare SSL mode and DNS records to establish a valid end-to-end HTTPS connection.
Time to Solve: 4 hours


Problem #9 — Embedding the Next.js Dashboard inside Express


Date: 13/05/2026
Description: Routing conflicts when serving the Next.js 14 dashboard from the Express backend.
Solution: Configured a custom server / proper request handling so the API and dashboard routes coexist without conflicts.
Time to Solve: 4 hours



Completed Work — Alpha Phase

Scraping Module


Multi-Scraper architecture with 3 methods (Playwright, MBasic, Apify)
Automatic group type detection (public/private)
Author details extraction (name, profile link, profile picture)
Rate-limiting handling with exponential backoff
Error recovery and retry mechanisms


AI Classification Module


Full integration with GPT-4o-mini
Confidence score (0–100) for each post
Circuit Breaker for failure prevention
Batch processing for efficiency
Classification caching to reduce API calls


Message Generation Module


Automatic language detection (Hebrew/Arabic/English)
Personalized messages in the author's native language
Dynamic link generation with post reference
Template system for different message types


Message Sending Module


Facebook Messenger automation
Daily quotas (20 messages maximum)
Human-like delays (2–6 seconds, randomized)
Session management and cookie handling
Delivery-status tracking


Dashboard


Full admin interface in Next.js 14
Interactive charts (activity, classification distribution)
Real-time debug console for monitoring
Post management with filters and search
Responsive design for all devices


Infrastructure


PostgreSQL database with Prisma ORM
Automated Cron Jobs for scheduling
Self-Healing system for error detection and recovery
Comprehensive logging with Winston
Environment-based configuration



Completed Work — Post-Alpha Phase (February–June 2026)

Landing Page


Standalone story-submission landing page
Full RTL support (Hebrew/Arabic)
Copy-text button (Clipboard API + fallback)
Mobile-responsive design


Admin Tools


No-code Prompt Editor (adjust AI prompts without changing code)
Multi-language Dashboard (Hebrew / Arabic / English)
Advanced search (author, text, date, group) + CSV/Excel export


Telegram Control Bot


Full remote control via /menu (Status & Health, Run Now, Posts, Messages, Groups, Session, Settings, Prompts, Search, Logs, Backup)
Free-chat mode — ask the bot any question about the system
Real-time alerts on important events


Reporting & Automation


Automated email reports to the admin via Resend (full post details: author, group, confidence, date, text, links)
Self-Healing improvements for error detection and recovery


Deployment (Production)


Deployed to Railway with the custom domain tarasa-history.com + SSL
Database migrations, environment configuration, continuous uptime
Acceptance testing with the client (Tarasa)


Deliverables


Final report, presentation, and demo video



Project Status

Completed. All planned milestones were delivered. The system runs live in production at https://tarasa-history.com/ and has been validated by the client over an extended period of active use.


Learning Resources

Official Documentation Studied: Playwright, OpenAI API, Prisma ORM, Next.js 14, Express.js, Tailwind CSS, Winston Logger, PostgreSQL, Telegram Bot API, Resend, Railway.

New Tools Learned:


Playwright — browser automation, more stable than Puppeteer
Prisma — modern ORM with excellent TypeScript support
Recharts — React charting library
Winston — professional logging system
Apify — web scraping platform
Telegram Bot API — remote control and notifications
Railway — production deployment platform



Insights and Lessons Learned

What I Learned:


Architecture Planning — invest time in planning before coding
Circuit Breaker Pattern — critical when working with external APIs
Multi-Strategy Pattern — enables fallback when one strategy fails
TypeScript Strict Mode — prevents many bugs during development
Documentation — writing docs during development saves time later
Production ≠ Local — deployment surfaced new issues (sessions, SSL, migrations) that required dedicated debugging


What I Would Do Differently:


Start the proposal report earlier (it was submitted late)
Write unit tests from the beginning
Document code while developing, not at the end
Set up a CI/CD pipeline earlier in the project


Advisor Quote: "The project demonstrates impressive architecture and proper use of modern technologies. Continue at this pace."


Contact Information


GitHub Repository: https://github.com/yousef-hamda/tarasa-historic-extractor
Student Email: [yousef.hamda@student.jce.ac.il](mailto:yousef.hamda@student.jce.ac.il)
Advisor Email: [boris.gorlik@jce.ac.il](mailto:boris.gorlik@jce.ac.il)