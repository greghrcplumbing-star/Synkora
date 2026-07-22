# SYNKORA AI BUILD NOW PACKAGE — COMBINED


---

# FILE: 00_START_HERE/README_BUILD_NOW.md

# SYNKORA AI — BUILD NOW PACKAGE
Date: 2026-07-22

This package is the working build package for Synkora AI.

Public brand: Synkora AI  
Public product: Synkora AI Control System / Innovation Control Module  
Private operator core: Lunis/Nexus  
Rule: Lunis/Nexus stays private. Synkora AI is public.

## Build order
1. Deploy the Cloudflare static site in `01_DEPLOY_THIS_FIRST_CLOUDFLARE/site`.
2. Create payment links using `04_OFFERS_PAYMENTS/STRIPE_PRODUCT_COPY.md`.
3. Create RSVP/intake form using `05_RSVP_INTAKE_FORMS/RSVP_AND_INTAKE_FORM.md`.
4. Replace placeholders in the site.
5. Publish.
6. Send sponsor/attendee/venue outreach.
7. Start YouTube/Shorts posting.
8. Track leads, sponsors, revenue, content, and events.

## What is already built here
- Public website
- Public brand canon
- Private operator rules
- Payment product copy
- RSVP/intake form
- Chicago launch page copy
- Block-party + conference model
- Sponsor packet/messages
- YouTube content engine
- Security/smart-home public-safe lane
- Project Saving Lives policy
- Client delivery system
- Automation specs
- CSV trackers
- User-only action queue

## What is not done by this package
This package does not log into Stripe, Cloudflare, YouTube, Tally, Google, Eventbrite, Canva, or any other outside account. Those actions require the user.


---

# FILE: 01_DEPLOY_THIS_FIRST_CLOUDFLARE/admin/CLOUDFLARE_DIRECT_UPLOAD_STEPS.md

# Cloudflare Direct Upload Steps

1. Open Cloudflare.
2. Go to Workers & Pages.
3. Create application.
4. Select Pages.
5. Select Direct Upload.
6. Project name: synkora-ai.
7. Upload `SYNKORA_AI_SITE_DIRECT_UPLOAD.zip`.
8. Deploy.
9. Copy the Cloudflare URL.
10. Replace placeholder links when payment/form links are ready.

## Placeholder links inside the site
- REPLACE_WITH_RSVP_FORM_LINK
- REPLACE_WITH_PAYMENT_LINK
- REPLACE_WITH_SPONSOR_FORM_LINK
- REPLACE_WITH_EMAIL
- REPLACE_WITH_DOMAIN


---

# FILE: 01_DEPLOY_THIS_FIRST_CLOUDFLARE/site/index.html

<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Synkora AI — Control the Machine</title>
  <meta name="description" content="Synkora AI helps people turn scattered tools, tasks, smart-home systems, security workflows, and AI apps into practical human-controlled control systems." />
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <header class="nav">
    <div class="brand">SYNKORA AI</div>
    <nav>
      <a href="#mission">Mission</a>
      <a href="#offers">Offers</a>
      <a href="#security">Security</a>
      <a href="#sponsor">Sponsor</a>
    </nav>
  </header>

  <main>
    <section class="hero">
      <div class="badge">The Innovation Control Module</div>
      <h1>Control the machine.</h1>
      <p class="lead">Synkora AI helps creators, small businesses, households, operators, and communities turn scattered tools, tasks, content, smart-home systems, security workflows, and AI apps into one practical human-controlled system.</p>
      <div class="cta-row">
        <a class="button primary" href="REPLACE_WITH_RSVP_FORM_LINK">RSVP / Start Intake</a>
        <a class="button" href="REPLACE_WITH_PAYMENT_LINK">Book a Synkora Setup</a>
      </div>
    </section>

    <section id="mission" class="grid two">
      <div>
        <h2>Most AI gives people another tool. Synkora AI gives people a control system.</h2>
        <p>We teach and install practical AI workflows for daily execution, content, business operations, household technology, security awareness, and community readiness.</p>
      </div>
      <div class="card">
        <h3>Built for real-world operators</h3>
        <ul>
          <li>Creators and solo operators</li>
          <li>Small businesses and service providers</li>
          <li>Households using smart-home technology</li>
          <li>Community leaders and local partners</li>
        </ul>
      </div>
    </section>

    <section class="card highlight">
      <h2>Chicago launch</h2>
      <p>Chicago is the first Synkora AI activation: block-party-style outreach, live workshop, sponsor conversations, and paid workflow setup opportunities.</p>
      <div class="cta-row">
        <a class="button primary" href="REPLACE_WITH_RSVP_FORM_LINK">Join the Chicago list</a>
        <a class="button" href="REPLACE_WITH_SPONSOR_FORM_LINK">Sponsor the launch</a>
      </div>
    </section>

    <section id="offers">
      <h2>Synkora offers</h2>
      <div class="grid three">
        <article class="card">
          <h3>Workshop Seat</h3>
          <p class="price">$99</p>
          <p>Live training on AI workflows, human-controlled technology, smart-home awareness, and practical control systems.</p>
        </article>
        <article class="card">
          <h3>Starter Setup</h3>
          <p class="price">$149</p>
          <p>A simple command dashboard, prompt starter pack, three workflows, and setup guide.</p>
        </article>
        <article class="card">
          <h3>Pro System</h3>
          <p class="price">$499</p>
          <p>A stronger done-for-you workflow map, dashboard, prompt library, automation map, and support.</p>
        </article>
        <article class="card">
          <h3>Custom Build Deposit</h3>
          <p class="price">$500</p>
          <p>Deposit for custom AI workflow, smart-home/security organization, event, or automation planning.</p>
        </article>
        <article class="card">
          <h3>Business Support</h3>
          <p class="price">$399/mo</p>
          <p>Monthly workflow review, security/privacy hygiene, automation planning, and support.</p>
        </article>
        <article class="card">
          <h3>City Sponsor</h3>
          <p class="price">$500+</p>
          <p>Support local AI literacy, technology safety awareness, and practical community education.</p>
        </article>
      </div>
    </section>

    <section id="security" class="grid two">
      <div>
        <h2>Security + smart-home awareness</h2>
        <p>Synkora AI helps organize consent-based household and small-business technology: device inventories, privacy checklists, AI account settings, Wi-Fi hygiene, automation maps, and human-control rules.</p>
      </div>
      <div class="card caution">
        <h3>Inside the lines</h3>
        <p>Synkora AI does not provide medical diagnosis, emergency response, hidden-device detection, hacking, surveillance services, or guaranteed threat detection.</p>
      </div>
    </section>

    <section class="card impact">
      <h2>Project Saving Lives</h2>
      <p>A portion of Synkora AI net proceeds supports Project Saving Lives, a public-impact initiative for safety education, AI literacy, responsible technology use, and future lifesaving community projects.</p>
    </section>

    <section id="sponsor" class="final-cta">
      <h2>Bring Synkora AI to your city.</h2>
      <p>Attend, sponsor, request a setup, or help build the next activation.</p>
      <div class="cta-row">
        <a class="button primary" href="REPLACE_WITH_RSVP_FORM_LINK">Start here</a>
        <a class="button" href="mailto:REPLACE_WITH_EMAIL">Contact</a>
      </div>
    </section>
  </main>

  <footer>
    <p>© 2026 Synkora AI. Education, workflow setup, and consent-based technology organization. Not medical, legal, emergency, surveillance, or campaign advice.</p>
  </footer>
</body>
</html>


---

# FILE: 01_DEPLOY_THIS_FIRST_CLOUDFLARE/site/robots.txt

User-agent: *
Allow: /
Sitemap: https://REPLACE_WITH_DOMAIN/sitemap.xml


---

# FILE: 01_DEPLOY_THIS_FIRST_CLOUDFLARE/site/styles.css

*{box-sizing:border-box}body{margin:0;font-family:Inter,system-ui,-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;background:#080b12;color:#eef3ff;line-height:1.6}a{color:inherit}.nav{display:flex;justify-content:space-between;gap:20px;align-items:center;padding:18px 6vw;border-bottom:1px solid rgba(255,255,255,.12);position:sticky;top:0;background:rgba(8,11,18,.92);backdrop-filter:blur(12px)}.brand{font-weight:800;letter-spacing:.14em}.nav nav{display:flex;gap:16px;flex-wrap:wrap}.nav a{text-decoration:none;color:#b9c3d9;font-size:14px}main{padding:0 6vw}.hero{padding:84px 0 64px;max-width:1000px}.badge{display:inline-block;border:1px solid rgba(95,190,255,.45);color:#aee2ff;border-radius:999px;padding:6px 12px;margin-bottom:18px;background:rgba(95,190,255,.08)}h1{font-size:clamp(48px,9vw,110px);line-height:.92;margin:0 0 22px;letter-spacing:-.06em}h2{font-size:clamp(28px,4vw,52px);line-height:1.05;margin:0 0 18px;letter-spacing:-.04em}h3{margin:0 0 10px}.lead{font-size:clamp(18px,2.4vw,25px);max-width:850px;color:#c9d3e6}.cta-row{display:flex;gap:14px;flex-wrap:wrap;margin-top:24px}.button{display:inline-flex;align-items:center;justify-content:center;padding:13px 18px;border:1px solid rgba(255,255,255,.18);border-radius:14px;text-decoration:none;background:rgba(255,255,255,.06);font-weight:700}.button.primary{background:#e8f7ff;color:#071019;border-color:#e8f7ff}.grid{display:grid;gap:18px;margin:48px 0}.grid.two{grid-template-columns:repeat(2,minmax(0,1fr))}.grid.three{grid-template-columns:repeat(3,minmax(0,1fr))}.card{border:1px solid rgba(255,255,255,.14);border-radius:24px;padding:24px;background:linear-gradient(180deg,rgba(255,255,255,.07),rgba(255,255,255,.035))}.highlight{margin:48px 0;background:linear-gradient(135deg,rgba(95,190,255,.16),rgba(255,255,255,.05))}.caution{border-color:rgba(255,230,170,.25)}.impact{margin:48px 0;border-color:rgba(111,255,177,.24)}.price{font-size:34px;line-height:1;margin:8px 0 12px;font-weight:800;color:#aee2ff}.final-cta{padding:58px 0 72px}footer{padding:28px 6vw;border-top:1px solid rgba(255,255,255,.12);color:#9aa6bd;font-size:14px}@media(max-width:820px){.grid.two,.grid.three{grid-template-columns:1fr}.nav{align-items:flex-start;flex-direction:column}.hero{padding-top:54px}}

---

# FILE: 02_PUBLIC_SYNKORA_AI/PUBLIC_BRAND_CANON.md

# Synkora AI Public Brand Canon

## Public identity
Synkora AI is a human-controlled AI innovation system that helps creators, small businesses, operators, households, and communities turn scattered tools, tasks, content, security workflows, and automation into one practical control system.

## Core positioning
Most AI gives people another tool. Synkora AI gives people a control system.

## Taglines
- Control the machine.
- Turn AI chaos into execution.
- Human-controlled AI for work, safety, and daily operations.
- The AI control system for real-world operators.
- AI workflows, security awareness, smart-home operations, and community technology education.

## Public product lanes
1. AI workflow setup
2. Creator and business command systems
3. Household/smart-home organization
4. Security and privacy awareness
5. Emerging-technology safety education
6. Community workshops and roadshow events
7. Project Saving Lives impact lane

## Public language rules
Use: Synkora AI, control system, innovation control module, workflow setup, AI education, smart-home awareness, security hygiene, privacy literacy, human-controlled technology.

Avoid: classified, secret architecture, hidden monitoring, guaranteed detection, medical diagnosis, surveillance claims, mind-reading claims, guaranteed revenue, political campaign claims.


---

# FILE: 03_PRIVATE_LUNIS_NEXUS_OPERATOR/PRIVATE_OPERATOR_CORE.md

# Private Lunis/Nexus Operator Core

This file is private. Do not publish it.

## Private role
Lunis/Nexus is the private operator architecture behind Synkora AI. It is not the public brand.

## Operator objective
Generate executable assets that move Synkora AI forward across demo, lead, payment, proof, privacy, protection, delivery, security, education, and revenue.

## Operating rules
- Public-facing assets must say Synkora AI only.
- Do not expose private origin names, private strategy, or private simulation logic in public pages.
- Separate public work, private strategy, and any campaign-adjacent idea.
- Avoid unsupported claims about hidden technology, medical detection, surveillance, or guaranteed outcomes.
- Keep all monitoring consent-based, device/account-based, and public-information-based.
- No fake testimonials.
- No fake revenue.
- No auto-sending without approval.
- No account publishing without approval.

## Simulation world lane
Lunis/Nexus may model 30-year outcomes, city roadshow scenarios, revenue paths, safety risks, technology trends, and operational timelines. Simulations are private planning tools, not public claims.

## Public sanitization
Private simulation output can become public only when rewritten as: scenario planning, future-of-work education, emerging-technology literacy, safety awareness, or community technology preparedness.


---

# FILE: 03_PRIVATE_LUNIS_NEXUS_OPERATOR/PUBLIC_PRIVATE_FILTER.md

# Public / Private Filter

## Public Synkora AI can say
- AI workflow setup
- smart-home organization
- security and privacy awareness
- emerging technology safety education
- responsible AI adoption
- community workshops
- human-controlled technology
- public-information monitoring
- device/account monitoring only with owner consent

## Private Lunis/Nexus can include
- strategic simulation
- 30-year outcome modeling
- internal roadshow control logic
- private naming origin
- operator prompts
- sensitive financial context
- personal risks and constraints
- private task inventory

## Never publish
- private origin architecture
- private financial audit details
- sensitive personal fears or accusations
- claims of detecting hidden devices or neural systems
- medical diagnosis or treatment language
- campaign fundraising language unless legally reviewed


---

# FILE: 04_OFFERS_PAYMENTS/OFFER_STACK.md

# Offer Stack

## Fast cash offers
1. Workshop Seat — $99
2. Starter Setup — $149
3. Pro System — $499
4. Custom Build Deposit — $500
5. Custom Build — $1,500+
6. Business Support — $399/month

## Sponsor offers
- Community Supporter — $500
- Local Partner — $1,500
- City Sponsor — $2,500
- Featured Innovation Sponsor — $5,000+
- National Roadshow Sponsor — custom

## Project Saving Lives allocation
Allocate 2% of net proceeds to Project Saving Lives until the entity structure is clarified. Do not call this tax-deductible unless a qualified nonprofit or fiscal sponsor exists.


---

# FILE: 04_OFFERS_PAYMENTS/STRIPE_PRODUCT_COPY.md

# Stripe Product Copy

Use separate payment links. Do not create one confusing mega-link.

## Product 1: Synkora Starter Setup — $149 one-time
Description:
A practical AI workflow setup for people who need their tasks, content, tools, and daily execution organized fast.

Includes:
- workflow intake review
- simple command dashboard/template
- custom prompt starter pack
- 3 core workflows
- setup guide

Terms:
This is a structured setup service. Custom automation, live support, and extra revisions are quoted separately.

## Product 2: Synkora Pro System — $499 one-time
Description:
A stronger done-for-you Synkora AI command system for creators, small businesses, solo operators, and service providers.

Includes:
- full workflow map
- dashboard/template setup
- content/client/task workflow
- prompt library
- automation map
- 2 revision passes
- 7-day message-based support

## Product 3: Synkora Business Support — $399/month
Description:
Monthly AI workflow and automation support for businesses that want ongoing improvement, safer systems, and organized execution.

Includes:
- monthly workflow review
- two workflow improvements per month
- smart-home/business technology organization support
- security/privacy hygiene review
- automation planning
- priority message support

## Product 4: Synkora Custom Build Deposit — $500 one-time
Description:
Deposit for a custom AI workflow, security-awareness, smart-home organization, event, or automation planning build. Final scope and price are confirmed after intake.

## Product 5: Synkora Workshop Seat — $99
Description:
Admission to a live Synkora AI workshop on human-controlled AI, workflow organization, smart automation, security awareness, and practical technology control.

## Product 6: Sponsor Package — $500 / $1,500 / $2,500 / $5,000+
Create these as invoices or custom links, not standard public checkout, unless the sponsor asks for a public link.


---

# FILE: 05_RSVP_INTAKE_FORMS/RSVP_AND_INTAKE_FORM.md

# Synkora AI RSVP + Intake Form

Form title:
Synkora AI — RSVP / Workflow Intake

Form description:
Use this form to RSVP for a Synkora AI workshop, request a workflow setup, ask about sponsorship, or bring Synkora AI to your city.

## Fields
1. Name — required
2. Email — required
3. Phone — optional
4. City — required
5. Are you interested in attending, sponsoring, booking, or getting a setup? — required
   - Attend event
   - Sponsor event
   - Book a workflow setup
   - Bring Synkora AI to my city
   - Media/interview
   - Other
6. What best describes you? — required
   - Creator
   - Small business
   - Service provider
   - Household/smart-home user
   - Security/privacy interested
   - Community leader
   - Student
   - Other
7. Biggest problem you want AI or technology to help organize — required
8. Tools you already use — optional
9. Interest level — required
   - Curious
   - Ready to attend
   - Ready to buy setup
   - Ready to sponsor
   - Need details
10. Budget range — optional
   - $99 workshop
   - $149 starter setup
   - $499 pro setup
   - $500+ deposit
   - $1,500+ custom build
   - Sponsor $500+
   - Not sure yet
11. For smart-home/security support: what devices or systems do you want organized? — optional
12. Notes / links — optional
13. Consent checkbox — required
   I understand Synkora AI provides education, workflow setup, and consent-based technology organization. It does not provide medical diagnosis, emergency response, hidden-device detection, or legal advice.

## Confirmation message
Thanks. Your Synkora AI form was received. We will review your request and send the most relevant next step: event info, setup option, sponsor packet, or city activation details.


---

# FILE: 06_CHICAGO_LAUNCH/CHICAGO_RUN_OF_SHOW.md

# Chicago Run of Show

## Format
Block-party-style outreach + workshop/conference + setup offer.

## 0:00-0:15 — Arrival and check-in
QR codes, RSVP capture, workshop seat confirmation.

## 0:15-0:25 — Opening
What Synkora AI is: a human-controlled AI control system for work, safety, and operations.

## 0:25-0:45 — The problem
AI chaos, scattered tools, smart-home/security confusion, privacy risks, content overload, business disorganization.

## 0:45-1:15 — The Synkora Control System
Explain: intake, workflow map, dashboard, prompt library, automation map, safety checklist, human approval.

## 1:15-1:35 — Live workflow demo
Show how one small business/creator/household can convert chaos into a control dashboard.

## 1:35-1:50 — Project Saving Lives
Explain the 2% net proceeds impact lane for safety education and community technology literacy.

## 1:50-2:10 — Offer and sponsor call
Workshop seat, Starter Setup, Pro System, Custom Deposit, Sponsor Packages.

## 2:10-2:30 — Q&A and intake
Collect forms. Book calls. Take payments.


---

# FILE: 06_CHICAGO_LAUNCH/SYNKORA_AI_CHICAGO_PAGE_COPY.md

# Synkora AI Chicago Page Copy

## Hero
Synkora AI: The Innovation Control Module

## Subheadline
A live AI advocacy and workflow workshop helping creators, small businesses, households, operators, and community leaders turn scattered technology into one practical control system.

## Chicago callout
Chicago is the first activation. Join the launch, sponsor the movement, or request a Synkora setup.

## What Synkora AI helps with
- AI workflow organization
- content and task systems
- small-business operating systems
- smart-home and household technology organization
- security and privacy awareness
- automation planning
- community technology education
- emerging-technology safety literacy

## CTA buttons
- RSVP for Chicago
- Book a Synkora Setup
- Sponsor the Launch
- Bring Synkora to My City

## Safety language
Synkora AI provides education, workflow setup, and consent-based technology organization. It does not provide medical diagnosis, emergency services, surveillance services, or hidden-device detection.


---

# FILE: 07_BLOCK_PARTY_AND_CONFERENCE/BLOCK_PARTY_BLUEPRINT.md

# Block-Party-Style Outreach Blueprint

Purpose: public attention, trust, content, QR scans, attendee signups.

## Lightweight version
- table
- QR flyer
- 1-page handout
- short demo video loop on phone/tablet
- sign-up form
- sponsor sheet
- water/snacks if allowed
- no street closure unless permitted
- no public-way obstruction without permission

## Message
AI should be understandable, useful, safe, and controlled by people.

## On-site CTA
Scan this code to RSVP, sponsor, or get a Synkora AI setup.

## Capture checklist
- 10 short videos
- 20 photos
- 10 attendee quotes or questions
- 25 form scans
- 5 sponsor leads
- 2 setup deposits


---

# FILE: 07_BLOCK_PARTY_AND_CONFERENCE/CONFERENCE_WORKSHOP_BLUEPRINT.md

# Conference / Workshop Blueprint

Purpose: credibility, education, conversion, sponsor value.

## Audience
Creators, small businesses, households, community leaders, operators, students, service providers, security/privacy-aware residents.

## Sections
1. Why AI feels chaotic
2. What a control system is
3. How Synkora AI organizes workflows
4. Smart-home/security awareness basics
5. Human approval before automation
6. Project Saving Lives impact lane
7. Live workflow map exercise
8. Offer and sponsor close

## Conversion goal
Every attendee leaves with one of four next steps:
- free resource
- paid workshop replay/resource
- Starter Setup
- Pro System
- sponsor conversation


---

# FILE: 08_SPONSOR_SYSTEM/SPONSOR_ONE_PAGER.md

# Synkora AI Sponsor One-Pager

## Event
Synkora AI: The Innovation Control Module

## Mission
Help communities, creators, households, and small businesses understand and use AI, security awareness, smart-home organization, and workflow automation in a human-controlled way.

## Why sponsor
Sponsors support practical AI literacy, emerging-technology safety awareness, community education, and local operator training.

## Sponsor tiers
### Community Supporter — $500
- name listed on event thank-you page
- sponsor mention during event
- social thank-you post

### Local Partner — $1,500
- all Community Supporter benefits
- logo on flyer/page if provided
- table or mention option where appropriate
- 2 workshop seats

### City Sponsor — $2,500
- all Local Partner benefits
- featured mention during event
- sponsor spotlight video/post
- 4 workshop seats

### Featured Innovation Sponsor — $5,000+
- all City Sponsor benefits
- featured event placement
- short speaking/introduction opportunity if appropriate
- custom sponsor activation discussion

## Public boundary
Synkora AI is an education, workflow, and technology-safety initiative. It does not provide medical diagnosis, emergency response, surveillance services, or political campaign services.


---

# FILE: 08_SPONSOR_SYSTEM/SPONSOR_OUTREACH_MESSAGES.md

# Sponsor Outreach Messages

## Short DM
I’m launching Synkora AI, a legal-safe AI education and technology-awareness roadshow starting with Chicago. It helps small businesses, creators, households, and community leaders understand AI workflows, smart-home organization, privacy, and human-controlled technology. I’m looking for local sponsors at $500, $1,500, and $2,500 levels. Can I send you the one-page sponsor overview?

## Business email
Subject: Sponsor Synkora AI — Chicago launch

Hi [Name],

I’m organizing the Chicago launch of Synkora AI: The Innovation Control Module, a public AI education and workflow workshop focused on practical AI use, smart-home/security awareness, privacy hygiene, and human-controlled technology.

We are looking for local sponsors who want to support community-facing AI literacy and responsible technology education.

Sponsor levels start at $500 and include public thank-you mentions, event visibility, and workshop seats depending on tier.

Can I send the sponsor one-pager?

Best,
[Your Name]

## Venue request
Hi [Name],

I’m looking for a small space in Chicago for a Synkora AI workshop on August 15. The event is focused on practical AI literacy, workflow organization, smart-home/security awareness, and human-controlled technology for creators, small businesses, households, and local operators.

We need a room that can hold approximately 25-50 people, with seating and basic presentation capability if available.

Would your space be open to hosting or partnering on this?


---

# FILE: 09_YOUTUBE_CONTENT_ENGINE/10_SHORTS_SCRIPTS.md

# 10 Shorts Scripts

## Script 1
Most people do not need another AI app. They need a control system. Synkora AI helps turn scattered tasks, tools, content, and workflows into one practical operating system. Chicago is first.

## Script 2
AI is powerful, but chaos is expensive. If your tools, tasks, and automations are scattered everywhere, Synkora AI is being built to organize the machine.

## Script 3
Smart homes, security tools, AI apps, and automation systems are all growing fast. Synkora AI is about one thing: keeping humans in control.

## Script 4
We are launching Synkora AI as a public education and workflow roadshow. Block-party energy, workshop clarity, sponsor support, and real AI setup services.

## Script 5
Project Saving Lives is part of the mission. A portion of Synkora AI net proceeds will support safety education and future community technology projects.

## Script 6
Chicago, August 15. Synkora AI begins the Innovation Control Module Tour. Attend, sponsor, or bring it to your city.

## Script 7
A business does not need fifty AI tools. It needs one system that shows what to do next.

## Script 8
Households are becoming tech environments. Smart-home devices, cameras, apps, routers, assistants, and alerts need organization. Synkora AI starts with education and consent-based setup.

## Script 9
The future of AI is not just automation. It is controlled automation, human approval, security awareness, and useful workflows.

## Script 10
Synkora AI is not another app. It is the operating discipline that helps people make AI usable.


---

# FILE: 09_YOUTUBE_CONTENT_ENGINE/30_VIDEO_TITLES.md

# 30 YouTube / Shorts Titles

1. I’m Building an AI Roadshow From Scratch
2. What Is Synkora AI?
3. Most AI Tools Are Useless Without a Control System
4. Chicago Is First: The Innovation Control Module Begins
5. AI Should Work for Real People, Not Just Tech Companies
6. Turning AI Chaos Into Execution
7. The Difference Between an AI Tool and an AI Control System
8. Why Small Businesses Need AI Workflows Now
9. Smart Homes Need Better Control Systems
10. Security, Privacy, and AI: The Basics Nobody Explains
11. Building Synkora AI From a Phone
12. The Road to Chicago Starts Now
13. Why I’m Keeping the Private Core Private
14. Project Saving Lives: Why It Matters
15. What an AI Workflow Setup Actually Includes
16. The $149 Starter Setup Explained
17. The $499 Synkora Pro System Explained
18. Sponsors: Help Bring AI Literacy to Your City
19. How a Creator Can Use Synkora AI
20. How a Service Business Can Use Synkora AI
21. How a Household Can Use Synkora AI
22. The Smart-Home Safety Checklist
23. What Human-Controlled AI Means
24. The First Synkora AI Workshop Agenda
25. What We’re Building in Chicago
26. The City-by-City Roadshow Model
27. AI Automation Without Losing Control
28. Why Every Workflow Needs a Human Approval Step
29. The Control Module Mindset
30. Bring Synkora AI to Your City


---

# FILE: 09_YOUTUBE_CONTENT_ENGINE/YOUTUBE_CHANNEL_SETUP.md

# YouTube Channel Setup

## Channel name
Synkora AI

## Handle options
- @SynkoraAI
- @SynkoraControl
- @SynkoraSystems
- @SynkoraRoadshow

## Channel description
Synkora AI helps creators, small businesses, households, and community leaders turn scattered tools, tasks, content, smart-home systems, security concerns, and workflows into practical human-controlled AI systems.

Follow the Synkora AI Innovation Control Module Tour as we build public workshops, city activations, smart technology education, and real-world AI workflow systems.

## Content pillars
1. AI control systems
2. smart-home/security awareness
3. creator/business workflows
4. roadshow build log
5. Project Saving Lives
6. behind-the-scenes with the bus/dog/life on the road
7. city activation recaps
8. live workflow transformations


---

# FILE: 10_SECURITY_SMART_HOME/HOUSEHOLD_SECURITY_CHECKLIST.md

# Household / Smart-Home Security Checklist

## Inventory
- List router/modem
- List phones/tablets/computers
- List cameras
- List smart speakers
- List smart locks
- List TVs/streaming devices
- List thermostats/sensors
- List AI apps/accounts

## Basic hygiene
- Change default router password
- Enable WPA2/WPA3
- Update firmware
- Remove unknown devices
- Create guest Wi-Fi
- Use strong unique passwords
- Enable MFA where available
- Review app permissions
- Review microphones/cameras permissions
- Turn off unused cloud features

## Human-control rule
No automation should run without the user understanding what triggers it, what it can access, what it changes, and how to shut it off.


---

# FILE: 10_SECURITY_SMART_HOME/SECURITY_SMART_HOME_SCOPE.md

# Synkora AI Security + Smart-Home Scope

## Public-safe offer
Synkora AI helps households and small operators organize their smart-home devices, AI tools, privacy settings, security routines, and automation workflows into a more understandable control system.

## What Synkora can safely offer
- device inventory checklist
- router/Wi-Fi hygiene checklist
- smart-camera organization checklist
- password/account hygiene checklist
- automation map
- privacy settings review checklist
- AI account settings checklist
- consent-based monitoring plan
- public-information emerging tech watch
- monthly safety education update

## What Synkora does not claim
- no hidden device detection
- no medical diagnosis
- no emergency response
- no surveillance services
- no hacking
- no guaranteed threat detection
- no claim of detecting synthetic organic nano neural link technology
- no accessing devices without owner permission

## Public wording for emerging tech
Synkora AI tracks public information and safety discussions around AI, biosensors, connected devices, brain-computer interfaces, medical-device cybersecurity, smart homes, and human-machine technology so communities can stay informed and in control.


---

# FILE: 11_PROJECT_SAVING_LIVES/PROJECT_SAVING_LIVES_POLICY.md

# Project Saving Lives

## Public impact statement
A portion of Synkora AI net proceeds supports Project Saving Lives, a public-impact initiative focused on safety education, AI literacy, responsible technology use, and future community lifesaving projects.

## Initial allocation
2% of net proceeds.

## Boundary
Do not advertise donations as tax-deductible unless a qualified nonprofit or fiscal sponsor is legally in place.

## Early uses
- safety education material
- AI literacy guides
- privacy/security checklists
- community workshop materials
- future emergency/safety resource partnerships

## Tracking
Every allocation should be tracked with date, gross revenue source, net proceeds, 2% amount, where funds went, proof link, and public/private status.


---

# FILE: 12_CLIENT_DELIVERY/ANTI_LOOP_DELIVERY_SYSTEM.md

# Anti-Loop Delivery System

## Rules
No intake = no plan.
No payment = no build.
No scope = no custom work.
No endless revisions.
No private Lunis/Nexus exposure.
No unsupported claims.

## Starter Setup delivery
- review intake
- create workflow map
- create simple dashboard/template
- create prompt starter pack
- create 3 workflows
- send setup guide
- one revision window

## Pro System delivery
- review intake
- create detailed workflow map
- create dashboard/template
- create prompt library
- create task/content/client workflow
- create automation map
- two revision windows
- 7-day message support

## Security/smart-home setup delivery
- device/account inventory checklist
- privacy/security hygiene checklist
- automation map
- human-control rules
- priority action list
- no medical/surveillance claims


---

# FILE: 13_AUTOMATION_AND_BOTS/BUILDER_PROMPT.md

# Builder App Prompt

Build a clean, mobile-first static website for Synkora AI.

Brand: Synkora AI
Tagline: Control the machine.
Positioning: Human-controlled AI for work, safety, and daily operations.

Pages/sections:
- Hero
- What Synkora AI does
- Chicago launch / first activation
- Security and smart-home awareness
- Project Saving Lives
- Offers
- Sponsor section
- RSVP / intake CTA
- Footer with legal-safe disclaimer

Rules:
- Do not mention Lunis, Nexus, Luna, Koa Dog, or private architecture publicly.
- Do not claim hidden-device detection, medical diagnosis, emergency response, hacking, surveillance, or guaranteed revenue.
- Make it deployable to Cloudflare Pages.
- Use placeholder links for payments and forms.
- Mobile-first dark command-system feel.


---

# FILE: 13_AUTOMATION_AND_BOTS/ZAPIER_OR_N8N_SPEC.md

# Automation Spec

## Automation 1: RSVP / intake routing
Trigger: form submitted
Actions:
1. Save to tracker
2. Score lead type: attendee / setup / sponsor / city / media
3. Generate follow-up draft
4. Send internal notification
5. Do not auto-send customer email until manually approved

## Automation 2: payment follow-up
Trigger: payment confirmed
Actions:
1. Save payment record
2. Mark lead as paid
3. Generate onboarding draft
4. Create delivery checklist
5. Save proof screenshot/file link if available

## Automation 3: content pipeline
Trigger: video idea added to tracker
Actions:
1. Generate short script draft
2. Generate YouTube title and description draft
3. Add CTA
4. Mark as ready for recording

## Human approval rule
No external message, sponsor email, customer claim, political/campaign language, or public post should be sent automatically without human review.


---

# FILE: 14_TRACKERS/content_tracker.csv

content_id,date,platform,title,format,script_status,recording_status,edit_status,publish_status,cta,link,performance_notes


---

# FILE: 14_TRACKERS/event_tracker.csv

event_id,city,date,venue,format,rsvps,paid_attendees,sponsors,revenue,cost,profit_loss,status,notes,proof_folder


---

# FILE: 14_TRACKERS/lead_tracker.csv

lead_id,date_added,name,email,phone,city,lead_type,source,interest_level,offer_interest,budget_range,status,next_action,follow_up_date,notes,proof_link


---

# FILE: 14_TRACKERS/revenue_tracker.csv

revenue_id,date,payer_name,source,offer,gross_amount,fees,net_amount,payment_status,refund_status,project_saving_lives_2pct,evidence_link,notes


---

# FILE: 14_TRACKERS/sponsor_tracker.csv

sponsor_id,date_added,organization,contact_name,email,phone,city,tier,amount,status,last_contact,next_action,notes,proof_link


---

# FILE: 14_TRACKERS/user_action_queue.csv

priority,action,tool,time_estimate,blocked_until,assistant_prepared_file,notes


---

# FILE: 15_USER_FINAL_ACTIONS/PHONE_BUTTON_QUEUE.md

# User Final Action Queue

Only do these when ready. These require account access or physical action.

## First publish path
1. Upload Cloudflare site ZIP.
2. Create RSVP/intake form.
3. Create payment links.
4. Replace placeholder links in site.
5. Publish site.
6. Screenshot live page.

## First revenue path
1. Send sponsor message to 10 businesses.
2. Send attendee invite to 20 people.
3. Post first YouTube Short.
4. Post first social announcement.
5. Track responses.

## Chicago physical path
1. Identify venue or host.
2. Confirm date/time.
3. Confirm travel/dog logistics.
4. Print or save QR flyer.
5. Show up.


---

# FILE: 16_PARKED_LATER/PARKED_LATER.md

# Parked Later

Do not build these until the first page, payment links, RSVP form, and outreach are live.

- full app dashboard
- full mobile app
- voice assistant
- avatar system
- complex CRM
- full nationwide conference production
- legal entity structuring beyond checklist
- trademark filing
- trading automation
- medical-device product claims
- hidden-device detection claims
- autonomous monitoring backend
- paid membership community
- hiring contractors
