# Helpdesk & Status Center - Product Requirements Document

**Project Name:** HelpFlow (working title)  
**Version:** 1.0  
**Date:** February 27, 2026  
**Author:** Oday Bakkour  
**Stack:** Next.js 15 + Supabase + Cloudflare Pages + shadcn/ui  

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Market Research & Problem Space](#market-research--problem-space)
3. [Solution Overview](#solution-overview)
4. [Target Users & Personas](#target-users--personas)
5. [Core Features & Requirements](#core-features--requirements)
6. [User Flow Diagrams](#user-flow-diagrams)
7. [Technical Architecture](#technical-architecture)
8. [Database Schema](#database-schema)
9. [MVP Scope & Roadmap](#mvp-scope--roadmap)
10. [Success Metrics](#success-metrics)
11. [Competitive Differentiation](#competitive-differentiation)
12. [Go-to-Market Strategy](#go-to-market-strategy)

---

## Executive Summary

### The Problem

Small teams, indie developers, and micro-SaaS founders face a critical support infrastructure gap:

- **Enterprise tools are too expensive**: Zendesk, Intercom, and similar platforms cost $50-200/agent/month, making them prohibitively expensive for teams under 10 people
- **Legacy open-source tools are outdated**: PHP-based solutions (osTicket, FreeScout) lack modern UX, require complex setup, and don't integrate well with modern stacks
- **Fragmented workflow**: Teams use Gmail for support + separate status page (Cachet) + Notion for docs, leading to context switching and missed tickets
- **No unified solution**: No modern, Next.js-based open-source platform combines helpdesk ticketing + public status page + knowledge base in one cohesive experience

### Market Opportunity

According to recent market research:

- **Helpdesk software market**: Growing at 10.2-14% CAGR, projected to reach $4.17-23.58 billion by 2035[web:44][web:47][web:50]
- **Key drivers**: 
  - 55% of organizations shifting to automated helpdesk tools[web:47]
  - 67% of enterprises prioritizing employee/customer experience[web:72]
  - Rising demand for self-service and multi-channel support[web:44]
  - Cloud-based solutions dominating (62% market share)[web:47]

**Critical gap**: Small teams (2-20 people) are underserved by both enterprise SaaS (too expensive) and legacy open-source (outdated UX)[web:57][web:58][web:66]

### The Solution

**HelpFlow** - An open-source, self-hostable helpdesk and status center built for modern teams, combining:

1. **Shared inbox & ticketing system** - Email integration, multi-channel support, ticket assignment, tagging, SLA tracking
2. **Public status page** - Incident management, uptime display, maintenance scheduling, subscriber notifications
3. **Knowledge base** - Self-service documentation, search, categories, public/private articles
4. **Unified workspace** - Single dashboard for team collaboration, real-time updates, activity logs

**Key differentiators:**
- Modern stack (Next.js + Supabase + Cloudflare) with clean shadcn/ui interface
- Self-host friendly with one-click Railway/Render/Cloudflare deployment
- Multi-tenant by design (agencies can manage multiple clients)
- Privacy-first, GDPR-compliant, no vendor lock-in
- MIT licensed, fully open-source

---

## Market Research & Problem Space

### Current Landscape Analysis

#### Enterprise Helpdesk (SaaS)

**Examples**: Zendesk, Freshdesk, Intercom, Help Scout

**Strengths:**
- Fast setup, minimal configuration[web:59]
- Automatic updates and maintenance[web:59]
- Professional support and onboarding[web:57]
- Advanced features (AI, automation, analytics)[web:50][web:70]

**Weaknesses for small teams:**
- Cost: $50-200+ per agent per month[web:38][web:57]
- Overkill features: Most small teams use <20% of capabilities[web:57][web:66]
- Vendor lock-in: Data export difficult, pricing increases over time
- Privacy concerns: Customer data stored on third-party servers[web:65]

#### Legacy Open-Source Helpdesk

**Examples**: osTicket, FreeScout, UVdesk, Zammad

**Strengths:**
- No licensing fees[web:59]
- Full data control and customization[web:59][web:65]
- Self-hosted option[web:62]

**Weaknesses:**
- PHP/LAMP stack - outdated for modern developers[web:23][web:33]
- Complex setup and maintenance[web:57][web:59]
- Poor mobile experience and outdated UI[web:23]
- Limited integrations with modern tools
- Requires technical expertise to customize[web:59]

#### Status Page Tools

**Examples**: Cachet, Upptime, Statping-NG, OpenStatus

**Strengths:**
- Simple incident communication[web:28][web:31]
- Uptime monitoring[web:28][web:37]
- Open-source options available[web:28][web:31]

**Weaknesses:**
- **No ticketing/helpdesk features** - separate tool required[web:28][web:31]
- Limited team collaboration features
- Often require separate monitoring setup

#### Key Finding

**No modern open-source solution combines helpdesk + status page + docs in a unified Next.js platform**[web:23][web:28][web:31][web:37]

### User Pain Points (Validated Research)

#### 1. Cost Sensitivity for Small Teams

- Small businesses have high budget sensitivity[web:57]
- Helpdesk costs can exceed $1,200-2,400/year for 2-3 agents
- Solo founders and indie devs need free/low-cost options[web:58][web:61]

**Quote from research:**
> "Small and mid-sized businesses typically seek helpdesk platforms that are easy to use, fast to deploy, and cost-effective. Most work with limited IT resources and need tools that deliver value immediately."[web:57]

#### 2. Tool Fragmentation & Context Switching

- Teams juggle Gmail + status page + Notion + Slack[web:42]
- Agents waste time toggling between systems[web:42]
- Critical information gets lost or duplicated[web:42]
- No single source of truth for support operations

**Quote from research:**
> "Disjointed tools and manual workflows drag support teams down. When platforms don't talk to each other, agents waste time toggling between systems, repeating tasks, or hunting for context."[web:42]

#### 3. Slow Response Times Hurt Trust

- 82% of consumers expect instant replies[web:45]
- Delayed incident updates erode customer trust[web:42][web:43]
- Manual status updates during outages increase workload[web:43]

**Quote from research:**
> "Clients expect transparency, especially during outages or delays. Without structured communication protocols, MSPs may miss status updates, delay incident alerts, or leave customers guessing."[web:42]

#### 4. Lack of Self-Service Deflection

- Common questions flood support inbox[web:38][web:39]
- No knowledge base means repeated answers[web:38][web:48]
- Self-service can reduce ticket volume by 30-50%[web:38][web:70]

**Quote from research:**
> "A self-service knowledge base isn't just a time-saver—it's a force multiplier. Small support teams can save hours each week by deflecting common queries."[web:38]

#### 5. Poor Incident Communication

- Status pages often separate from support workflow[web:73][web:76]
- Teams manually update multiple channels during incidents[web:43][web:49]
- Customers submit duplicate tickets during outages[web:73][web:79]
- No automated subscriber notifications[web:43]

**Quote from research:**
> "Best Practice: Combine Status Pages with Email, Social Media, and Chat Tools for Comprehensive Coverage. Provide real-time updates on the status page to keep users informed throughout the incident lifecycle."[web:43]

#### 6. Scaling Without Structure

- Growth in clients/users outpaces process improvements[web:42]
- Chaotic ticket queues, inconsistent quality[web:42]
- No clear ownership or SLA tracking[web:42]
- Reactive support instead of proactive[web:72]

### Key Trends Shaping 2025-2026

1. **AI-powered automation** - 36% of providers use AI for triage and response generation[web:47][web:70][web:75]
2. **Self-service prioritization** - Customers prefer solving issues themselves[web:44][web:70][web:77]
3. **Omnichannel expectations** - Support via email, chat, social media in one queue[web:68][web:75][web:80]
4. **Proactive support** - Predictive insights to prevent issues before they're reported[web:72]
5. **Employee experience focus** - 67% of enterprises prioritize support team UX[web:72]
6. **Cloud-first deployment** - 62% market share for cloud-based solutions[web:47]

---

## Solution Overview

### Product Vision

**HelpFlow is the modern, open-source alternative to Zendesk + Statuspage, designed for developers who want:**

- Full control over their support infrastructure
- Modern UX comparable to commercial tools (Linear, Cal.com, Vercel)
- Self-hostable on their own infrastructure or edge network
- Extensible codebase they can customize and contribute to

### Core Value Propositions

| For Indie Developers | For Small Teams | For Agencies |
|---------------------|-----------------|--------------|
| ✅ Free, self-hosted | ✅ Unified workflow | ✅ Multi-tenant |
| ✅ Simple setup | ✅ Affordable scaling | ✅ White-label |
| ✅ Full data control | ✅ Collaborative inbox | ✅ Client management |
| ✅ Modern stack | ✅ Knowledge base | ✅ Dedicated status pages |

### Key Principles

1. **Developer-first** - Built with modern tools developers love (Next.js, TypeScript, Tailwind)
2. **Privacy by default** - Self-hosted, GDPR-compliant, no tracking
3. **Simple by default, powerful when needed** - Core features work out-of-box, advanced features optional
4. **Edge-optimized** - Fast globally via Cloudflare Pages, cheap to run
5. **Open & extensible** - MIT license, clear contribution guidelines, plugin system

---

## Target Users & Personas

### Primary Persona 1: Solo SaaS Founder

**Name:** Alex (Composite)

**Background:**
- Building a micro-SaaS product with 100-500 users
- Solo founder or small team (1-3 people)
- Technical background (full-stack developer)
- Revenue: $2K-10K MRR

**Current workflow:**
- Gmail for support emails
- Manual status page updates during incidents
- Notion for internal docs
- GitHub Discussions for feature requests

**Pain points:**
- Can't afford Zendesk ($69-99/month minimum)
- Email inbox chaotic, tickets lost in threads
- Customers ask same questions repeatedly (no KB)
- Manual incident communication during outages
- No central view of support health

**Goals:**
- Professionalize support without high costs
- Reduce time spent on repetitive questions
- Better incident communication
- Track response times and customer satisfaction

**Why HelpFlow:**
- Free to self-host on Railway ($5-15/month total)
- Modern UI reflects well on brand
- One dashboard for tickets, status, docs
- Easy to customize (Next.js codebase)

---

### Primary Persona 2: Small Product Team

**Name:** Sarah (Support Lead at 8-person startup)

**Background:**
- Startup with 1K-5K customers
- 2-3 person support team
- Product in high-growth phase
- Revenue: $50K-200K MRR

**Current workflow:**
- Freshdesk (costing $1,200/year)
- Separate status page (Cachet, self-hosted)
- Help Scout for knowledge base
- Slack for team communication

**Pain points:**
- Multiple tools = context switching & duplicate work
- Freshdesk UI outdated, frustrating
- Status page requires manual updates
- Can't afford to add more agent seats ($49/each)
- Knowledge base disconnected from support

**Goals:**
- Unified platform for all support functions
- Better collaboration between team members
- Automated status updates linked to incidents
- Scale support without linear cost increase

**Why HelpFlow:**
- All features in one platform
- Unlimited agents (self-hosted)
- Modern UI improves team productivity
- Real-time collaboration (Supabase realtime)
- Public status embedded in support workflow

---

### Secondary Persona 3: Freelance Developer / Agency

**Name:** Marcus (Agency owner)

**Background:**
- Runs small development agency (5-10 clients)
- Provides ongoing support and maintenance
- Needs client-branded status pages
- Technical infrastructure management

**Current workflow:**
- Separate email accounts per client
- Manual incident updates
- No centralized support tracking
- Limited visibility into support metrics

**Pain points:**
- Can't justify Zendesk cost per client ($69/client/month)
- No multi-tenant solution available
- Manual work creating status pages per client
- Difficult to track support across clients

**Goals:**
- One platform to manage all client support
- Individual branded status pages per client
- Centralized reporting across clients
- White-label option for professional appearance

**Why HelpFlow:**
- Multi-tenant architecture built-in
- Subdomain per workspace (status.client1.com)
- One deployment, many clients
- Open-source = can customize per client
- Agency plan or self-host (full control)

---

## Core Features & Requirements

### MVP Feature Set (Phase 1 - Months 1-3)

#### Module 1: Shared Inbox & Ticketing

**User Stories:**

1. **As a support agent**, I want to see all incoming support requests in one unified inbox, so I don't miss any tickets
2. **As a team lead**, I want to assign tickets to specific team members, so work is distributed fairly
3. **As an agent**, I want to add internal notes to tickets, so I can collaborate with teammates
4. **As a customer**, I want to receive email updates when my ticket status changes, so I know progress is being made

**Requirements:**

**R1.1 - Email Integration**
- Connect custom email address (support@domain.com) via SMTP/IMAP
- Auto-create tickets from incoming emails
- Send replies as emails from configured address
- Support CC/BCC for transparency
- Parse email threads and maintain conversation history
- Handle attachments (store in Supabase Storage)

**R1.2 - Ticket Management**
- Create ticket manually via web UI
- Edit ticket details (subject, priority, tags, assignee)
- Ticket states: Open, In Progress, Waiting, Resolved, Closed
- Priority levels: Critical, High, Medium, Low
- Custom tags for categorization
- Ticket number auto-generation (#T-1001)
- Full-text search across tickets

**R1.3 - Assignment & Collaboration**
- Assign ticket to team member
- Reassign to different team member
- Bulk actions (assign multiple, bulk tag)
- @mention teammates in internal notes
- Collision detection (show when another agent viewing ticket)
- Activity log (who viewed, edited, replied)

**R1.4 - SLA Tracking**
- Define SLA policies per priority level
  - Example: Critical = 1 hour first response, High = 4 hours
- Visual indicators for SLA status (on track, at risk, breached)
- Email alerts when SLA approaching breach
- SLA performance metrics in dashboard

**R1.5 - Responses & Templates**
- Rich text editor for replies (Tiptap or similar)
- Saved response templates ("canned responses")
- Insert variables: {{customer_name}}, {{ticket_number}}
- Support formatting: bold, lists, code blocks, links
- Attach files to responses

**Technical Requirements:**
- Supabase database tables: `tickets`, `ticket_messages`, `ticket_assignments`, `ticket_tags`
- Supabase Storage: attachments bucket
- Row-level security: users only see tickets in their workspace
- Realtime subscriptions: live updates when ticket changes
- Background job: email polling (check IMAP every 1-5 minutes)

---

#### Module 2: Public Status Page

**User Stories:**

1. **As a product owner**, I want to publish service status, so customers know about incidents before contacting support
2. **As a customer**, I want to subscribe to status updates, so I'm notified during outages
3. **As an operations lead**, I want to schedule maintenance windows, so customers know about planned downtime
4. **As a support agent**, I want incident updates to show in helpdesk, so I can reference them in ticket replies

**Requirements:**

**R2.1 - Status Page Structure**
- Public page accessible at: status.domain.com or domain.com/status
- Display current overall status: All Systems Operational, Partial Outage, Major Outage
- List of services/components with individual status indicators
  - Example: API, Dashboard, Billing, Mobile App
- Status colors: Green (operational), Yellow (degraded), Red (down), Blue (maintenance)
- Incident history timeline (past 90 days)
- Uptime percentage per component (90-day)

**R2.2 - Incident Management**
- Create incident from dashboard
- Incident details: title, affected services, severity, description
- Incident updates: multiple updates over time with timestamps
- Severity levels: Minor, Major, Critical
- Incident lifecycle: Investigating → Identified → Monitoring → Resolved
- Attach post-mortem report after resolution
- Automated timestamps and duration calculation

**R2.3 - Scheduled Maintenance**
- Create maintenance window with date/time range
- Specify affected services
- Maintenance status: Scheduled, In Progress, Completed
- Auto-publish maintenance 24-48 hours in advance
- Email notifications to subscribers

**R2.4 - Subscriber Notifications**
- Email subscription widget on status page
- Double opt-in confirmation
- Notification triggers:
  - New incident created
  - Incident status update posted
  - Incident resolved
  - Scheduled maintenance reminder (24h before)
- Unsubscribe link in all emails

**R2.5 - Status Page Customization**
- Custom domain support (CNAME configuration)
- Logo upload and brand colors
- Custom header/footer text
- Timezone selection for display
- Optional: embed widget for main website (iframe)

**Technical Requirements:**
- Supabase tables: `status_components`, `incidents`, `incident_updates`, `maintenance_windows`, `status_subscribers`
- Cloudflare Pages: edge-deployed public status pages (fast globally)
- Background job: send email notifications on incident updates
- Rate limiting: prevent email spam to subscribers

---

#### Module 3: Knowledge Base

**User Stories:**

1. **As a support agent**, I want to create help articles, so customers can self-serve common questions
2. **As a customer**, I want to search documentation, so I can find answers without opening a ticket
3. **As a team lead**, I want to organize articles into categories, so content is easy to navigate
4. **As a product owner**, I want to make some articles internal-only, so we can maintain team documentation

**Requirements:**

**R3.1 - Article Management**
- Create/edit articles via rich text editor (Markdown or WYSIWYG)
- Article metadata: title, slug, category, tags, author
- Visibility: Public (anyone), Internal (team only)
- Publish status: Draft, Published, Archived
- Version history (track changes over time)
- SEO fields: meta description, custom URL slug

**R3.2 - Categories & Organization**
- Multi-level category structure (parent → child categories)
- Drag-and-drop category ordering
- Category icons and colors
- Assign articles to categories
- Display article count per category

**R3.3 - Search Functionality**
- Full-text search across articles
- Search suggestions as user types
- Highlight search terms in results
- Filter results by category
- Sort by relevance or date

**R3.4 - Public Documentation Site**
- Clean, responsive docs layout
- Breadcrumb navigation
- Related articles section
- Table of contents for long articles
- Print-friendly view
- Hosted at: docs.domain.com or domain.com/docs

**R3.5 - Usage Analytics**
- Track article views
- Measure search queries (what customers looking for)
- "Was this helpful?" feedback widget
- Popular articles report

**Technical Requirements:**
- Supabase tables: `kb_articles`, `kb_categories`, `kb_article_views`, `kb_search_logs`
- Full-text search: Supabase built-in or Algolia integration
- Edge caching: Cloudflare caches public articles for speed
- RLS: public articles visible to all, internal restricted to workspace members

---

#### Module 4: Team Dashboard & Workspace

**User Stories:**

1. **As a team lead**, I want to see support metrics at a glance, so I can understand team performance
2. **As an agent**, I want to see my assigned tickets, so I know what to work on next
3. **As a workspace admin**, I want to invite team members, so we can collaborate
4. **As an operations lead**, I want multi-workspace support, so our agency can manage multiple clients

**Requirements:**

**R4.1 - Dashboard Overview**
- Key metrics cards:
  - Open tickets count
  - Unassigned tickets count
  - Avg. first response time (last 7/30 days)
  - Avg. resolution time
  - Customer satisfaction score (if implemented)
- Recent activity feed (last 50 events)
- Upcoming scheduled maintenance
- Active incidents banner (if any)

**R4.2 - Workspace Management**
- Create workspace (organization/project/client)
- Workspace settings:
  - Name, logo, website URL
  - Default timezone
  - Business hours (for SLA calculations)
  - Email integration settings
  - Status page domain
- Delete workspace (with confirmation)

**R4.3 - Team & Roles**
- Invite team members via email
- Role-based access control:
  - **Admin**: Full access, manage workspace, billing
  - **Agent**: View/reply tickets, create articles, manage incidents
  - **Viewer**: Read-only access to tickets and reports
- View team member list
- Remove or change roles
- Pending invitations management

**R4.4 - Multi-Tenant Architecture**
- User can belong to multiple workspaces
- Workspace switcher in UI (top-left dropdown)
- Data isolation: strict RLS policies per workspace
- Subdomain per workspace: {workspace-slug}.helpflow.app
- Custom domain support: status.client.com → workspace

**R4.5 - User Profile**
- Profile settings: name, email, avatar, password
- Notification preferences:
  - Email on new ticket assigned
  - Email on @mention
  - Browser push notifications (optional for v2)
- Two-factor authentication (optional for v2)

**Technical Requirements:**
- Supabase tables: `workspaces`, `workspace_members`, `workspace_invitations`, `user_profiles`
- RLS policies: all queries scoped by workspace_id
- Better Auth: email + password, magic link , google login , passkey
- Middleware: workspace slug resolution, access control checks

---

### MVP Out of Scope (Phase 2+)

**Phase 2 features (Months 4-6):**
- Live chat widget
- API for programmatic ticket creation
- Webhooks (send ticket events to external systems)
- Advanced reporting & analytics dashboard
- AI-powered response suggestions
- Mobile app (React Native or PWA)
- SMS notifications
- Multi-language support (i18n)

**Phase 3 features (Months 7-9):**
- Custom fields and forms
- Automation rules (if X then Y)
- Time tracking per ticket
- Customer portal (view own tickets)
- Integrations: Slack, Discord, GitHub, Jira
- CSAT surveys (post-resolution feedback)
- Performance SLO monitoring

---

## User Flow Diagrams

### Flow 1: Customer Reports Issue → Ticket Resolution

```
┌─────────────┐
│  Customer   │
│ sends email │
│ to support@ │
└──────┬──────┘
       │
       ▼
┌──────────────────────┐
│ Email Integration    │
│ (IMAP polling)       │
│ Creates new ticket   │
│ #T-1042              │
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│ Ticket appears in    │
│ Unassigned queue     │
│ Dashboard shows +1   │
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│ Agent Sarah          │
│ assigns to herself   │
│ Changes: Open → In Progress
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│ Sarah reviews issue  │
│ Checks KB for answer │
│ Adds internal note   │
│ @mentions teammate   │
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│ Sarah replies        │
│ Email sent to        │
│ customer             │
│ SLA timer: 2h 15m    │
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│ Customer replies     │
│ New message added    │
│ to ticket thread     │
│ Status: Waiting      │
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│ Sarah confirms       │
│ issue resolved       │
│ Status: Resolved     │
│ Auto-close in 48h    │
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│ Ticket closed        │
│ Metrics updated:     │
│ Resolution time: 4h  │
└──────────────────────┘
```

---

### Flow 2: Incident Communication via Status Page

```
┌─────────────┐
│ Ops team    │
│ detects API │
│ outage      │
└──────┬──────┘
       │
       ▼
┌──────────────────────┐
│ Create incident:     │
│ "API Gateway Down"   │
│ Severity: Major      │
│ Affected: API        │
│ Status: Investigating│
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│ Auto-published to    │
│ status.company.com   │
│ Email sent to 1,234  │
│ subscribers          │
└──────┬───────────────┘
       │
       ├──────────────────┐
       │                  │
       ▼                  ▼
┌──────────────┐   ┌──────────────┐
│ Support      │   │ Customers    │
│ dashboard    │   │ visit status │
│ shows banner │   │ page, see    │
│ "API Outage" │   │ incident     │
└──────┬───────┘   └──────┬───────┘
       │                  │
       ▼                  │
┌──────────────────────┐  │
│ Agent replies to     │  │
│ incoming ticket:     │  │
│ "We're aware, see    │  │
│ status page #INC-42" │  │
└──────┬───────────────┘  │
       │                  │
       ▼                  │
┌──────────────────────┐  │
│ Team posts update:   │  │
│ "Root cause          │  │
│  identified, fixing" │  │
│ Status: Identified   │  │
└──────┬───────────────┘  │
       │                  │
       ▼                  ▼
┌──────────────────────────┐
│ Email notification       │
│ to subscribers           │
│ "Update: Root cause..."  │
└──────┬───────────────────┘
       │
       ▼
┌──────────────────────┐
│ Issue resolved       │
│ Status: Resolved     │
│ Duration: 1h 23m     │
│ Post-mortem added    │
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│ Final notification   │
│ "Incident resolved"  │
│ Status page updated  │
│ API status: Green    │
└──────────────────────┘
```

---

### Flow 3: Self-Service Knowledge Base

```
┌─────────────┐
│  Customer   │
│ has question│
│ "How to     │
│  reset pwd?"│
└──────┬──────┘
       │
       ▼
┌──────────────────────┐
│ Visit company.com    │
│ Click "Help"         │
│ → Redirects to       │
│   docs.company.com   │
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│ Search bar:          │
│ "reset password"     │
│ Full-text search     │
│ across articles      │
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│ Results shown:       │
│ 1. How to Reset Pwd  │
│ 2. Account Security  │
│ 3. Forgot Password   │
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│ Click Article #1     │
│ View step-by-step    │
│ instructions with    │
│ screenshots          │
└──────┬───────────────┘
       │
       ├──────────────────┐
       │                  │
       ▼                  ▼
┌──────────────┐   ┌──────────────┐
│ ✅ Helpful   │   │ ❌ Not       │
│ (click)      │   │   Helpful    │
└──────┬───────┘   └──────┬───────┘
       │                  │
       ▼                  ▼
┌──────────────┐   ┌──────────────┐
│ Analytics:   │   │ "Contact     │
│ +1 helpful   │   │  Support"    │
│ vote         │   │ button shown │
│              │   │ → Opens      │
│              │   │   ticket form│
└──────────────┘   └──────────────┘
       │
       ▼
┌──────────────────────┐
│ Team reviews         │
│ analytics:           │
│ - Most viewed        │
│ - Low helpful rate   │
│ - Common searches    │
│ → Improve articles   │
└──────────────────────┘
```

---

### Flow 4: Team Onboarding & Workspace Setup

```
┌─────────────┐
│ New user    │
│ signs up    │
│ (Supabase   │
│  Auth)      │
└──────┬──────┘
       │
       ▼
┌──────────────────────┐
│ Create workspace:    │
│ - Name: "Acme Inc"   │
│ - Slug: acme         │
│ - Timezone: PST      │
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│ Setup wizard:        │
│ Step 1/4: Email      │
│ - Connect support@   │
│ - Enter SMTP/IMAP    │
│ - Test connection    │
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│ Step 2/4: Status     │
│ - Add components     │
│   (API, Dashboard)   │
│ - Custom domain      │
│ - Brand colors       │
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│ Step 3/4: Docs       │
│ - Create category    │
│ - Import MD files    │
│   (optional)         │
│ - Set public URL     │
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│ Step 4/4: Team       │
│ - Invite members:    │
│   sarah@acme.com     │
│   alex@acme.com      │
│ - Set roles          │
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│ Dashboard ready      │
│ "Start receiving     │
│  tickets!"           │
│ - Tour overlay       │
│ - Sample ticket      │
└──────────────────────┘
```

---

## Technical Architecture

### Stack Overview

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | Next.js 15 (App Router) | Server + client components, file-based routing |
| **UI Components** | shadcn/ui + Tailwind CSS | Pre-built accessible components, custom styling |
| **Backend** | Supabase (PostgreSQL) | Database, authentication, realtime, storage |
| **Deployment** | Cloudflare Pages | Edge hosting, global CDN, fast static/SSR |
| **Email** | Nodemailer or Resend API | Send/receive emails (SMTP/IMAP) |
| **Background Jobs** | Supabase Edge Functions or Inngest | Email polling, SLA checks, notifications |
| **Search** | Supabase full-text or Algolia | Article and ticket search |
| **File Storage** | Supabase Storage | Attachments, logos, avatars |

### High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────┐
│                    User's Browser                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │ Team Dash    │  │ Status Page  │  │  Docs Site   │  │
│  │ (Private)    │  │ (Public)     │  │  (Public)    │  │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  │
└─────────┼──────────────────┼──────────────────┼─────────┘
          │                  │                  │
          ▼                  ▼                  ▼
┌─────────────────────────────────────────────────────────┐
│              Cloudflare Pages (Edge Network)             │
│  ┌───────────────────────────────────────────────────┐  │
│  │            Next.js 15 App (SSR + Static)          │  │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐  │  │
│  │  │ /dashboard │  │  /status   │  │   /docs    │  │  │
│  │  │ /tickets   │  │ /incidents │  │ /articles  │  │  │
│  │  └────────────┘  └────────────┘  └────────────┘  │  │
│  └───────────────────────┬───────────────────────────┘  │
└──────────────────────────┼──────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────┐
│                    Supabase Backend                      │
│  ┌────────────────────────────────────────────────────┐ │
│  │              PostgreSQL Database                   │ │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐          │ │
│  │  │ tickets  │ │incidents │ │ articles │          │ │
│  │  │ messages │ │ updates  │ │categories│          │ │
│  │  │ workspcs │ │ compnts  │ │ users    │  + 15 more│ │
│  │  └──────────┘ └──────────┘ └──────────┘          │ │
│  └────────────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────────────┐ │
│  │               Supabase Services                    │ │
│  │  • Auth (email, magic link, OAuth)                 │ │
│  │  • Storage (attachments, avatars)                  │ │
│  │  • Realtime (live ticket updates)                  │ │
│  │  • Row Level Security (workspace isolation)        │ │
│  │  • Edge Functions (background jobs)                │ │
│  └────────────────────────────────────────────────────┘ │
└──────────────────────────┬──────────────────────────────┘
                           │
          ┌────────────────┼────────────────┐
          ▼                ▼                ▼
   ┌────────────┐  ┌────────────┐  ┌────────────┐
   │   SMTP     │  │   IMAP     │  │  Webhooks  │
   │  (Send)    │  │  (Receive) │  │ (Future)   │
   │  Resend    │  │  Polling   │  │            │
   └────────────┘  └────────────┘  └────────────┘
```

### Data Flow Examples

**1. New Ticket from Email:**

```
Email arrives at support@acme.com
    ↓
IMAP polling job (runs every 2 min)
    ↓
Parse email (from, subject, body, attachments)
    ↓
Supabase INSERT into tickets table
    ↓
Supabase INSERT into ticket_messages table
    ↓
Realtime broadcast to connected clients
    ↓
Dashboard updates: +1 unassigned ticket
```

**2. Agent Replies to Ticket:**

```
Agent types reply in UI
    ↓
Next.js API route: POST /api/tickets/[id]/reply
    ↓
Supabase INSERT into ticket_messages (is_internal=false)
    ↓
Trigger: send email via SMTP
    ↓
Email sent to customer
    ↓
Update ticket.last_response_at, status
    ↓
Realtime broadcast update
    ↓
Customer receives email reply
```

**3. Incident Published to Status Page:**

```
Ops team creates incident in dashboard
    ↓
Next.js API route: POST /api/incidents
    ↓
Supabase INSERT into incidents table
    ↓
Update status_components.status = 'major_outage'
    ↓
Trigger: Edge Function to send emails
    ↓
Query status_subscribers table
    ↓
Send email to each subscriber (rate limited)
    ↓
Public status page (Cloudflare cached) updated
    ↓
Customers see incident on status.acme.com
```

---

## Database Schema

### Schema Design Principles

- **Multi-tenant by design**: Every table includes `workspace_id` for data isolation
- **Row-Level Security (RLS)**: Enforce workspace access at database level
- **Audit trails**: Track `created_at`, `updated_at`, `created_by` for important tables
- **Soft deletes**: Use `deleted_at` instead of hard deletes for recoverability
- **Indexes**: Add on foreign keys and frequently queried columns (workspace_id, status, created_at)

### Core Tables

#### Workspaces & Team

```sql
-- Workspaces (organizations/clients/projects)
CREATE TABLE workspaces (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  slug VARCHAR(50) UNIQUE NOT NULL, -- for subdomain: {slug}.helpflow.app
  name VARCHAR(255) NOT NULL,
  logo_url TEXT,
  website_url TEXT,
  timezone VARCHAR(50) DEFAULT 'UTC',
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Workspace Members (team roles)
CREATE TABLE workspace_members (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  role VARCHAR(20) NOT NULL, -- 'admin', 'agent', 'viewer'
  created_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(workspace_id, user_id)
);

```

#### Tickets & Messages

```sql
-- Tickets
CREATE TABLE tickets (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
  ticket_number VARCHAR(20) UNIQUE NOT NULL, -- T-1001, T-1002
  subject VARCHAR(500) NOT NULL,
  status VARCHAR(20) NOT NULL DEFAULT 'open', -- open, in_progress, waiting, resolved, closed
  priority VARCHAR(20) DEFAULT 'medium', -- critical, high, medium, low
  customer_email VARCHAR(255) NOT NULL,
  customer_name VARCHAR(255),
  assigned_to UUID REFERENCES auth.users(id) ON DELETE SET NULL,
  tags TEXT[], -- array of tag strings
  first_response_at TIMESTAMPTZ,
  resolved_at TIMESTAMPTZ,
  closed_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  deleted_at TIMESTAMPTZ -- soft delete
);

-- Ticket Messages (conversation thread)
CREATE TABLE ticket_messages (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  ticket_id UUID REFERENCES tickets(id) ON DELETE CASCADE,
  workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
  author_id UUID REFERENCES auth.users(id) ON DELETE SET NULL, -- null if from customer
  author_email VARCHAR(255), -- if customer, store email
  author_name VARCHAR(255),
  body TEXT NOT NULL,
  is_internal BOOLEAN DEFAULT FALSE, -- internal note vs customer-visible reply
  attachments JSONB DEFAULT '[]', -- array of {name, url, size, type}
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Ticket Activity Log
CREATE TABLE ticket_activities (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  ticket_id UUID REFERENCES tickets(id) ON DELETE CASCADE,
  workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
  user_id UUID REFERENCES auth.users(id) ON DELETE SET NULL,
  action VARCHAR(50) NOT NULL, -- created, assigned, status_changed, priority_changed, tagged
  changes JSONB, -- {field: {old: X, new: Y}}
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

#### Status Page & Incidents

```sql
-- Status Components (services being monitored)
CREATE TABLE status_components (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
  name VARCHAR(255) NOT NULL,
  description TEXT,
  status VARCHAR(20) NOT NULL DEFAULT 'operational', -- operational, degraded, major_outage, maintenance
  display_order INT DEFAULT 0,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Incidents
CREATE TABLE incidents (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
  incident_number VARCHAR(20) UNIQUE NOT NULL, -- INC-001
  title VARCHAR(500) NOT NULL,
  severity VARCHAR(20) NOT NULL, -- minor, major, critical
  status VARCHAR(20) NOT NULL DEFAULT 'investigating', -- investigating, identified, monitoring, resolved
  affected_components UUID[], -- array of component IDs
  started_at TIMESTAMPTZ DEFAULT NOW(),
  resolved_at TIMESTAMPTZ,
  created_by UUID REFERENCES auth.users(id) ON DELETE SET NULL,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Incident Updates (timeline of updates)
CREATE TABLE incident_updates (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  incident_id UUID REFERENCES incidents(id) ON DELETE CASCADE,
  workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
  status VARCHAR(20) NOT NULL, -- same as incident status
  body TEXT NOT NULL,
  created_by UUID REFERENCES auth.users(id) ON DELETE SET NULL,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Maintenance Windows
CREATE TABLE maintenance_windows (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
  title VARCHAR(500) NOT NULL,
  description TEXT,
  affected_components UUID[],
  scheduled_start TIMESTAMPTZ NOT NULL,
  scheduled_end TIMESTAMPTZ NOT NULL,
  status VARCHAR(20) DEFAULT 'scheduled', -- scheduled, in_progress, completed
  created_by UUID REFERENCES auth.users(id) ON DELETE SET NULL,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Status Page Subscribers
CREATE TABLE status_subscribers (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
  email VARCHAR(255) NOT NULL,
  confirmed BOOLEAN DEFAULT FALSE,
  confirmation_token VARCHAR(100),
  unsubscribe_token VARCHAR(100) UNIQUE,
  subscribed_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(workspace_id, email)
);
```

#### Knowledge Base

```sql
-- KB Categories
CREATE TABLE kb_categories (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
  parent_id UUID REFERENCES kb_categories(id) ON DELETE CASCADE, -- null for top-level
  name VARCHAR(255) NOT NULL,
  slug VARCHAR(255) NOT NULL,
  description TEXT,
  icon VARCHAR(50), -- emoji or icon name
  display_order INT DEFAULT 0,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(workspace_id, slug)
);

-- KB Articles
CREATE TABLE kb_articles (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
  category_id UUID REFERENCES kb_categories(id) ON DELETE SET NULL,
  title VARCHAR(500) NOT NULL,
  slug VARCHAR(500) NOT NULL,
  body TEXT NOT NULL, -- Markdown or HTML
  visibility VARCHAR(20) DEFAULT 'public', -- public, internal
  status VARCHAR(20) DEFAULT 'draft', -- draft, published, archived
  author_id UUID REFERENCES auth.users(id) ON DELETE SET NULL,
  view_count INT DEFAULT 0,
  helpful_count INT DEFAULT 0,
  not_helpful_count INT DEFAULT 0,
  published_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(workspace_id, slug)
);

-- Article Feedback
CREATE TABLE kb_article_feedback (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  article_id UUID REFERENCES kb_articles(id) ON DELETE CASCADE,
  workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
  is_helpful BOOLEAN NOT NULL,
  comment TEXT,
  ip_address INET,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Search Logs (track what users search for)
CREATE TABLE kb_search_logs (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
  query VARCHAR(500) NOT NULL,
  results_count INT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

#### Settings & Configuration

```sql
-- Email Settings
CREATE TABLE email_settings (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE UNIQUE,
  smtp_host VARCHAR(255),
  smtp_port INT,
  smtp_username VARCHAR(255),
  smtp_password TEXT, -- encrypted
  smtp_from_email VARCHAR(255),
  smtp_from_name VARCHAR(255),
  imap_host VARCHAR(255),
  imap_port INT,
  imap_username VARCHAR(255),
  imap_password TEXT, -- encrypted
  polling_interval INT DEFAULT 120, -- seconds
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- SLA Policies
CREATE TABLE sla_policies (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
  priority VARCHAR(20) NOT NULL, -- critical, high, medium, low
  first_response_minutes INT NOT NULL, -- minutes until first response required
  resolution_minutes INT, -- minutes until resolution required (optional)
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### Indexes for Performance

```sql
-- Workspaces
CREATE INDEX idx_workspaces_slug ON workspaces(slug);

-- Tickets
CREATE INDEX idx_tickets_workspace_id ON tickets(workspace_id);
CREATE INDEX idx_tickets_status ON tickets(status);
CREATE INDEX idx_tickets_assigned_to ON tickets(assigned_to);
CREATE INDEX idx_tickets_created_at ON tickets(created_at DESC);
CREATE INDEX idx_tickets_customer_email ON tickets(customer_email);

-- Messages
CREATE INDEX idx_ticket_messages_ticket_id ON ticket_messages(ticket_id);
CREATE INDEX idx_ticket_messages_created_at ON ticket_messages(created_at);

-- Incidents
CREATE INDEX idx_incidents_workspace_id ON incidents(workspace_id);
CREATE INDEX idx_incidents_status ON incidents(status);
CREATE INDEX idx_incidents_created_at ON incidents(created_at DESC);

-- KB Articles
CREATE INDEX idx_kb_articles_workspace_id ON kb_articles(workspace_id);
CREATE INDEX idx_kb_articles_category_id ON kb_articles(category_id);
CREATE INDEX idx_kb_articles_status ON kb_articles(status);
CREATE INDEX idx_kb_articles_slug ON kb_articles(workspace_id, slug);

-- Full-text search
CREATE INDEX idx_tickets_subject_fts ON tickets USING GIN(to_tsvector('english', subject));
CREATE INDEX idx_kb_articles_body_fts ON kb_articles USING GIN(to_tsvector('english', title || ' ' || body));
```

### Row-Level Security (RLS) Examples

```sql
-- Enable RLS on all tables
ALTER TABLE tickets ENABLE ROW LEVEL SECURITY;
ALTER TABLE ticket_messages ENABLE ROW LEVEL SECURITY;
-- ... (enable for all tables)

-- Example policy: Users can only see tickets in their workspaces
CREATE POLICY workspace_isolation_policy ON tickets
  FOR ALL
  USING (
    workspace_id IN (
      SELECT workspace_id FROM workspace_members
      WHERE user_id = auth.uid()
    )
  );

-- Example policy: Public status pages are visible to everyone
CREATE POLICY public_status_page ON incidents
  FOR SELECT
  USING (TRUE); -- No restriction for reading

-- Example policy: Only workspace admins can delete tickets
CREATE POLICY admin_delete_tickets ON tickets
  FOR DELETE
  USING (
    workspace_id IN (
      SELECT workspace_id FROM workspace_members
      WHERE user_id = auth.uid() AND role = 'admin'
    )
  );
```

---

## MVP Scope & Roadmap

### MVP Definition

**Goal**: Launch a functional, self-hostable helpdesk + status page in 3 months that solo founders and small teams can actually use in production.

**Success criteria:**
- ✅ User can deploy to Railway/Render in <10 minutes
- ✅ User can connect email and receive/reply to tickets
- ✅ User can create incidents and publish to status page
- ✅ User can write and publish help articles
- ✅ User can invite team members and collaborate
- ✅ Basic analytics dashboard (ticket volume, response times)
- ✅ Mobile-responsive UI
- ✅ Documentation: setup guide, API reference, contribution guide

### Phase 1: Foundation (Weeks 1-4)

**Week 1-2: Project Setup & Core Infrastructure**
- [ ] Initialize Next.js 15 project with TypeScript
- [ ] Setup Supabase project (database, auth, storage)
- [ ] Configure Tailwind CSS + shadcn/ui components
- [ ] Implement authentication (email/password, magic link)
- [ ] Create workspace creation flow
- [ ] Setup multi-tenant architecture (workspace context, RLS policies)
- [ ] Configure Cloudflare Pages deployment
- [ ] Environment variable management (.env.example, docs)

**Week 3-4: Ticketing Foundation**
- [ ] Database schema: tickets, messages, activities tables
- [ ] Ticket list view (inbox) with filters (status, assigned, priority)
- [ ] Ticket detail view with conversation thread
- [ ] Create ticket manually (form validation)
- [ ] Assign ticket to team member (dropdown select)
- [ ] Add reply to ticket (rich text editor)
- [ ] Add internal note (visible only to team)
- [ ] Ticket status transitions (open → in progress → resolved → closed)
- [ ] Basic search (filter by subject, customer email)

### Phase 2: Email & Collaboration (Weeks 5-8)

**Week 5-6: Email Integration**
- [ ] Email settings page (SMTP/IMAP configuration)
- [ ] Connection testing (verify SMTP/IMAP credentials)
- [ ] Outbound emails: send replies via SMTP
- [ ] Email templates (response formatting, signature)
- [ ] Inbound emails: IMAP polling job (Supabase Edge Function)
- [ ] Parse emails: extract sender, subject, body, attachments
- [ ] Auto-create tickets from incoming emails
- [ ] Thread management: match replies to existing tickets
- [ ] Attachment storage (Supabase Storage integration)

**Week 7-8: Team Collaboration**
- [ ] Team member invitation (send email invites)
- [ ] Role-based access control (admin, agent, viewer permissions)
- [ ] @mention teammates in internal notes
- [ ] Collision detection (show who's viewing ticket)
- [ ] Activity log (audit trail of all ticket changes)
- [ ] Realtime updates (Supabase realtime subscriptions)
- [ ] Notification system (email on assignment, @mention)
- [ ] SLA policy configuration and tracking
- [ ] Dashboard metrics: open tickets, response time, resolution time

### Phase 3: Status Page & Knowledge Base (Weeks 9-12)

**Week 9-10: Status Page**
- [ ] Database schema: components, incidents, maintenance tables
- [ ] Component management (add/edit/delete services)
- [ ] Create incident (form with severity, affected components)
- [ ] Post incident updates (timeline of updates)
- [ ] Public status page (Next.js page, Cloudflare cached)
- [ ] Status page customization (logo, colors, domain)
- [ ] Email subscriber management (subscribe, confirm, unsubscribe)
- [ ] Incident notification emails (new, update, resolved)
- [ ] Scheduled maintenance windows
- [ ] Uptime percentage calculation (per component)

**Week 11-12: Knowledge Base**
- [ ] Database schema: categories, articles, feedback tables
- [ ] Category management (create hierarchy, reorder)
- [ ] Article editor (rich text or Markdown support)
- [ ] Article visibility (public vs internal)
- [ ] Public docs site (docs.domain.com or /docs route)
- [ ] Article search (full-text search, filters)
- [ ] Article feedback ("Was this helpful?" widget)
- [ ] Usage analytics (view count, popular articles)
- [ ] Related articles suggestion
- [ ] SEO optimization (meta tags, Open Graph)

### Phase 4: Polish & Launch (Week 13)

**Week 13: Final Polish**
- [ ] Comprehensive testing (end-to-end tests for critical flows)
- [ ] Performance optimization (query optimization, caching)
- [ ] Mobile responsive audit (test on iPhone, Android)
- [ ] Accessibility audit (keyboard navigation, screen readers)
- [ ] Security audit (SQL injection, XSS, CSRF protection)
- [ ] Documentation:
  - [ ] README with quick start
  - [ ] Self-hosting guide (Railway, Render, Cloudflare)
  - [ ] Environment variables reference
  - [ ] Database migration guide
  - [ ] API documentation (if applicable)
  - [ ] Contribution guide
- [ ] Create demo deployment (demo.helpflow.app)
- [ ] Prepare launch materials:
  - [ ] Demo video (3-5 minutes)
  - [ ] Screenshot gallery
  - [ ] Feature comparison table (vs Zendesk, Freshdesk)
  - [ ] Pricing page (self-hosted free, optional hosted plan)

### Post-MVP Roadmap

**Phase 2 (Months 4-6): Advanced Features**
- Live chat widget (embeddable on website)
- API for programmatic ticket creation
- Webhooks (send events to external systems)
- Advanced analytics dashboard (trends, agent performance)
- Custom fields and forms (flexible data model)
- Time tracking per ticket
- Customer portal (customers view their tickets)

**Phase 3 (Months 7-9): Integrations & Scale**
- Slack/Discord integration (receive tickets, post updates)
- GitHub integration (link commits, PRs to tickets)
- Zapier/Make integration (connect to 1000+ apps)
- AI-powered response suggestions (OpenAI/Anthropic API)
- Multi-language support (i18n framework)
- Mobile apps (React Native or PWA)
- CSAT surveys (post-resolution feedback)

**Phase 4 (Months 10-12): Enterprise Features**
- Advanced automation rules (if-then workflows)
- Custom roles and permissions (granular control)
- Audit logs (compliance, security)
- SSO integration (SAML, OAuth)
- Data export and backup tools
- White-label option (remove HelpFlow branding)
- API rate limiting and usage tracking

---

## Success Metrics

### Product Metrics (3-month MVP)

**Adoption:**
- ⭐️ 500 GitHub stars within first month
- 🔧 50 self-hosted deployments (tracked via opt-in telemetry)
- 👥 10 teams with >3 active users
- 📈 20% month-over-month growth in new signups

**Engagement:**
- 💬 Average 50+ tickets processed per workspace per month
- 📊 70%+ weekly active users (team members logging in)
- ⏱️ Average session duration >10 minutes
- 🔁 50%+ of workspaces with >5 tickets have repeat usage next week

**Quality:**
- 🐛 <5 critical bugs reported per month
- ⚡️ 95%+ uptime for demo deployment
- 📱 100% mobile responsive (tested on 5+ devices)
- ♿️ WCAG 2.1 AA accessibility compliance

**Community:**
- 🤝 20+ contributors to GitHub repo
- 💬 Active Discord/community with 200+ members
- 📚 10+ community-contributed help articles/tutorials
- 🌟 Featured in at least one major newsletter (Indie Hackers, Product Hunt)

### User Success Metrics

**Time to Value:**
- ⏰ <10 minutes from signup to first ticket received
- 📧 <15 minutes to connect email integration
- 📝 <5 minutes to publish first help article
- 🚀 <20 minutes total onboarding (workspace → team → first reply)

**Operational Efficiency:**
- 📉 30% reduction in response time vs email-only support
- 🎯 50% ticket deflection via knowledge base (for teams that use KB)
- 👁️ 80% visibility into support queue (vs scattered emails)
- 💪 2x more tickets handled per agent (vs manual email)

**User Satisfaction:**
- ⭐️ 4.5+ rating on ProductHunt/AlternativeTo
- 💬 80%+ would recommend to a colleague
- 🔄 <10% churn rate for active workspaces (month 3)
- 🎉 5+ detailed positive testimonials/case studies

---

## Competitive Differentiation

### How HelpFlow Stands Out

| Feature | HelpFlow (MVP) | Zendesk Suite | Freshdesk | osTicket | Cachet |
|---------|----------------|---------------|-----------|----------|--------|
| **Pricing** | Free (self-host) | $55-$115/agent/mo | $15-$79/agent/mo | Free | Free |
| **Stack** | Next.js + Supabase | Proprietary | Proprietary | PHP/MySQL | Laravel/PHP |
| **Setup Time** | <10 min | 1-2 hours | 30 min | 2-4 hours | 1-2 hours |
| **Modern UI** | ✅ shadcn/ui | ✅ Modern | ⚠️ Dated | ❌ Very dated | ⚠️ Basic |
| **Helpdesk** | ✅ | ✅ | ✅ | ✅ | ❌ |
| **Status Page** | ✅ Integrated | ❌ Separate ($19+) | ❌ Separate | ❌ | ✅ |
| **Knowledge Base** | ✅ | ✅ | ✅ | ✅ | ❌ |
| **Multi-Tenant** | ✅ | ❌ (Enterprise) | ❌ (Enterprise) | ❌ | ❌ |
| **Open Source** | ✅ MIT | ❌ | ❌ | ✅ GPL | ✅ BSD |
| **Self-Host** | ✅ Easy | ❌ | ❌ Enterprise | ✅ Complex | ✅ Medium |
| **Realtime Collab** | ✅ | ✅ | ⚠️ Limited | ❌ | ❌ |
| **Mobile First** | ✅ | ✅ | ⚠️ | ❌ | ⚠️ |
| **API-First** | ✅ (Phase 2) | ✅ | ✅ | ⚠️ Limited | ⚠️ Limited |

### Unique Selling Points

1. **Only modern open-source helpdesk + status combo**
   - No other Next.js/React solution combines these
   - Legacy tools (osTicket, FreeScout) stuck in PHP era
   - Status tools (Cachet, Upptime) don't do ticketing

2. **Built for developers, by developers**
   - Familiar stack: Next.js, TypeScript, Tailwind, Supabase
   - Easy to customize: well-structured codebase, clear patterns
   - Contribution-friendly: MIT license, docs, issue templates

3. **Edge-first architecture**
   - Deployed on Cloudflare Pages: fast globally, cheap
   - Supabase realtime: live updates without polling
   - Optimized for low resource usage (<512MB RAM typical)

4. **True multi-tenancy**
   - Agencies can manage 10+ clients in one deployment
   - Workspace isolation at database level (RLS)
   - Subdomain per workspace (client1.helpflow.app)

5. **Privacy-first, no lock-in**
   - Self-hosted: your data never leaves your servers
   - GDPR compliant by design
   - Easy data export (CSV, JSON, SQL dump)

6. **Startup-friendly**
   - Free forever (self-host)
   - Deploy on Railway for $5-15/month total
   - Scales to thousands of tickets without performance issues

---

## Go-to-Market Strategy

### Launch Plan

#### Pre-Launch (Weeks 10-13)

**Build in Public:**
- [ ] Weekly Twitter/X threads showing progress (screenshots, demos)
- [ ] Post on r/SideProject, r/IndieDev, r/SaaS showing early builds
- [ ] Create landing page (helpflow.app) with email waitlist
- [ ] Publish 2-3 blog posts:
  - "Why we're building HelpFlow (the problem)"
  - "Technical deep-dive: Next.js + Supabase architecture"
  - "HelpFlow vs Zendesk: Cost comparison"

**Early Access:**
- [ ] Invite 10-15 beta testers from waitlist
- [ ] Collect feedback via weekly calls
- [ ] Create private Discord for beta users
- [ ] Iterate based on feedback (prioritize top 3 pain points)

#### Launch Week (Week 13)

**Day 1: Product Hunt**
- [ ] Submit to Product Hunt (Tuesday optimal)
- [ ] Maker story: why we built it, how it helps
- [ ] Demo video (embed in PH post)
- [ ] Rally community: ask beta users to upvote/comment
- [ ] Monitor comments, respond quickly

**Day 2-3: Dev Communities**
- [ ] Post on Hacker News Show HN (with demo link)
- [ ] r/selfhosted (emphasis on self-host benefits)
- [ ] r/opensource (MIT license, contribution guide)
- [ ] Dev.to article: "I built an open-source Zendesk alternative"
- [ ] Hashnode/Medium cross-post

**Day 4-5: Indie Maker Communities**
- [ ] Indie Hackers post (focus on cost savings, indie-friendly)
- [ ] Twitter/X launch thread (screenshots, features, pricing)
- [ ] ProductHunt Ship newsletter (follow-up post)
- [ ] Reach out to 5-10 micro-SaaS founders for case studies

**Day 6-7: Technical Audiences**
- [ ] Post on r/nextjs, r/supabase (tech stack angle)
- [ ] Supabase Discord showcase channel
- [ ] Cloudflare Discord/community
- [ ] shadcn/ui Discord (UI showcase)

#### Post-Launch (Weeks 14-16)

**Content Marketing:**
- [ ] Publish 1 blog post per week:
  - "How to set up HelpFlow in 10 minutes"
  - "Building a scalable helpdesk with Supabase RLS"
  - "Cost comparison: HelpFlow vs Zendesk vs Freshdesk"
  - "How HelpFlow handles 10,000 tickets/month"
- [ ] Create YouTube video: full walkthrough (15-20 min)
- [ ] Guest post on Supabase blog or similar

**Community Building:**
- [ ] Launch public Discord server
- [ ] Weekly "office hours" (live Q&A on Discord/Twitter Spaces)
- [ ] Feature community contributions (PRs, articles, use cases)
- [ ] Create "HelpFlow Champions" program (active contributors)

**Partnerships:**
- [ ] List on AlternativeTo.net, Slant, SourceForge
- [ ] Reach out to hosting providers (Railway, Render) for featured listing
- [ ] Partner with agencies (offer white-label as upsell)
- [ ] Integrate with popular tools (Slack, Discord bots)

### Target Channels

| Channel | Audience | Priority | Tactics |
|---------|----------|----------|---------|
| **Product Hunt** | Early adopters, makers | 🔥 High | Launch day, hunter outreach |
| **Hacker News** | Technical audience | 🔥 High | Show HN, technical deep-dives |
| **Reddit** | Indie devs, self-hosters | 🔥 High | r/selfhosted, r/SideProject |
| **Twitter/X** | Startup community | 🔥 High | Build in public, launch thread |
| **Indie Hackers** | Solo founders | 🔥 High | Launch post, milestone updates |
| **Dev.to** | Developers | ⚡️ Medium | Technical tutorials, case studies |
| **Discord** | Community engagement | ⚡️ Medium | Own server + partner servers |
| **YouTube** | Visual learners | ⚡️ Medium | Setup guides, feature demos |
| **LinkedIn** | B2B, agencies | 🟢 Low | Agency use cases, thought leadership |
| **Newsletters** | Niche audiences | 🟢 Low | Sponsor indie/dev newsletters |

### Pricing Strategy

**MVP Launch Pricing:**

| Plan | Price | Target User | Features |
|------|-------|-------------|----------|
| **Self-Hosted** | Free | Individuals, small teams | All features, unlimited agents, community support |
| **Hosted (Beta)** | $19/mo | Teams wanting managed hosting | Hosted on our infra, automatic updates, email support, 5 agents included |
| **Hosted Pro** | $49/mo | Growing teams | 15 agents, priority support, custom domain, 99.9% SLA |
| **White-Label** | $199/mo | Agencies | Remove branding, multi-tenant management, agency dashboard, onboarding |

**Future Monetization:**
- Hosted plans (managed service for teams who don't want to self-host)
- White-label option for agencies (remove HelpFlow branding)
- Premium integrations (Zapier premium, Salesforce)
- Priority support (SLA, dedicated Slack channel)
- Enterprise features (SSO, audit logs, advanced permissions)

**Key principle:** Self-hosted stays free forever (MIT license). Revenue from hosted plans funds development and keeps project sustainable.

---

## Appendix

### Key Assumptions

1. **User has basic technical skills** - Can deploy to Railway/Render, connect domain, configure DNS
2. **Email provider available** - User has SMTP/IMAP credentials (Google Workspace, Outlook, etc.)
3. **Supabase project created** - User can create free Supabase project and copy credentials
4. **Domain ownership** - User owns domain for status page (or uses subdomain)

### Risks & Mitigations

| Risk | Impact | Likelihood | Mitigation |
|------|--------|------------|------------|
| **Email deliverability issues** | High | Medium | Docs for SPF/DKIM setup, recommend Resend/SendGrid for SMTP |
| **Supabase RLS complexity** | Medium | High | Extensive testing, clear schema docs, helper functions |
| **Self-hosting complexity** | Medium | Medium | One-click Railway template, video tutorials |
| **Feature creep** | High | High | Strict MVP scope, "Phase 2" backlog for requests |
| **Adoption too slow** | High | Low | Multi-channel launch, build in public, community focus |
| **Competitive response** | Low | Low | Open source = can't be killed, pivot to hosted if needed |

### Technical Dependencies

- **Next.js 15**: App Router stability, React 19 compatibility
- **Supabase**: Uptime, realtime performance, RLS reliability
- **Cloudflare Pages**: Build times, SSR support, edge function limits
- **Email providers**: IMAP/SMTP reliability, rate limits
- **shadcn/ui**: Component updates, Tailwind v4 migration

### Success Stories (Hypothetical for MVP)

**Story 1: Solo SaaS Founder**
> "I was spending $89/month on Zendesk for my 200-user SaaS. HelpFlow cut that to $0. I deployed on Railway for $12/month and got all the features I needed. The modern UI is a huge upgrade from osTicket which I tried before." - Alex, founder of TinyAnalytics

**Story 2: Small Startup**
> "We needed a status page + helpdesk but couldn't justify $200+/month for both. HelpFlow gave us everything in one platform. The real-time collaboration is better than Freshdesk, and our customers love the integrated status page." - Sarah, Head of Support at DevTools Inc.

**Story 3: Agency**
> "Managing support for 8 clients was chaos. HelpFlow's multi-tenant setup lets me deploy once and manage all clients. Each gets their own branded status page. Saved us $600/month in tool costs." - Marcus, Agency Owner

---

## Next Steps

### Immediate Actions (Week 1)

1. **Setup Development Environment**
   - [ ] Initialize Next.js 15 project with TypeScript
   - [ ] Install and configure Tailwind CSS + shadcn/ui
   - [ ] Create Supabase project and note credentials
   - [ ] Setup Git repository with proper .gitignore
   - [ ] Configure ESLint, Prettier for code quality

2. **Technical Foundation**
   - [ ] Implement authentication flow (Better Auth)
   - [ ] Create workspace creation/selection UI
   - [ ] Setup database schema (run migration scripts)
   - [ ] Configure Row Level Security (RLS) policies
   - [ ] Setup Cloudflare Pages deployment pipeline

3. **First Feature: Basic Ticketing**
   - [ ] Create ticket list view (inbox)
   - [ ] Build ticket detail page with conversation
   - [ ] Implement "create ticket" form
   - [ ] Add basic ticket status management
   - [ ] Test end-to-end: create → assign → reply → close

4. **Documentation**
   - [ ] Write README with project overview
   - [ ] Document environment variables (.env.example)
   - [ ] Create CONTRIBUTING.md with setup instructions
   - [ ] Start technical decision log (ADR format)

### Weekly Milestones

**Week 1**: Project setup, auth, workspace management  
**Week 2**: Ticket list, detail view, basic CRUD  
**Week 3**: Email integration (SMTP send)  
**Week 4**: Email integration (IMAP receive), attachments  
**Week 5**: Team invitations, roles, collaboration  
**Week 6**: Real-time updates, activity log  
**Week 7**: SLA policies, dashboard metrics  
**Week 8**: Status components, incident creation  
**Week 9**: Public status page, subscriber emails  
**Week 10**: Maintenance windows, status page customization  
**Week 11**: KB categories, article editor  
**Week 12**: KB search, public docs site  
**Week 13**: Testing, polish, documentation, launch prep  

---

## Conclusion

HelpFlow addresses a clear market gap: modern, open-source support infrastructure for small teams. By combining helpdesk, status page, and knowledge base in a single Next.js application, we provide:

✅ **Cost savings**: $0-15/month vs $200+/month for commercial tools  
✅ **Modern UX**: Comparable to Linear, Cal.com, Vercel dashboard  
✅ **Developer-friendly**: Easy to customize, contribute, extend  
✅ **Privacy-first**: Self-hosted, GDPR compliant, no vendor lock-in  
✅ **Production-ready**: Scales to thousands of tickets, proven stack  

**This 3-month MVP roadmap** provides a clear path from concept to launch. With disciplined execution, focus on core features, and strong community engagement, HelpFlow can become the go-to open-source alternative for support infrastructure.

**Let's build this.** 🚀

---

**Questions? Feedback?**

Reach out:
- GitHub: [github.com/yourusername/helpflow](https://github.com/yourusername/helpflow)
- Email: oday@yourdomain.com
- Twitter/X: @yourusername

