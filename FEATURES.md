# Art CRM — Product Documentation

> **Version:** 1.2.4 · **License:** MIT · **Website:** artcrmcrm.com · **Live Demo:** demo.artcrmcrm.com

This document covers every feature of Art CRM and is intended to serve as the content reference for building the public-facing marketing website — including the Homepage, Sign Up, Features, and Contact Us pages.

---

## Table of Contents

1. [Product Overview](#1-product-overview)
2. [Key Differentiators / Value Propositions](#2-key-differentiators--value-propositions)
3. [Feature Modules](#3-feature-modules)
   - 3.1 [Dashboard](#31-dashboard)
   - 3.2 [Lead Management](#32-lead-management)
   - 3.3 [Contact Management](#33-contact-management)
   - 3.4 [Activity Tracking](#34-activity-tracking)
   - 3.5 [Quote Management](#35-quote-management)
   - 3.6 [Email Management](#36-email-management)
   - 3.7 [Product Catalog](#37-product-catalog)
   - 3.8 [Workflow Automation](#38-workflow-automation)
   - 3.9 [Web Forms](#39-web-forms)
   - 3.10 [Custom Attributes](#310-custom-attributes)
   - 3.11 [Email Templates](#311-email-templates)
   - 3.12 [Tag Management](#312-tag-management)
   - 3.13 [User & Role Management](#313-user--role-management)
   - 3.14 [Reporting & Export](#314-reporting--export)
4. [Platform Capabilities](#4-platform-capabilities)
5. [System Requirements & Tech Stack](#5-system-requirements--tech-stack)
6. [Security & Access Control](#6-security--access-control)
7. [Integrations](#7-integrations)
8. [Pricing / Open Source](#8-pricing--open-source)
9. [Website Page Content Guide](#9-website-page-content-guide)
   - 9.1 [Homepage](#91-homepage)
   - 9.2 [Sign Up / Get Started](#92-sign-up--get-started)
   - 9.3 [Features Page](#93-features-page)
   - 9.4 [Contact Us Page](#94-contact-us-page)

---

## 1. Product Overview

**Art CRM** is a free, open-source Customer Relationship Management (CRM) platform designed for small and medium businesses (SMEs) as well as growing enterprises. It provides a complete toolkit for managing the entire customer lifecycle — from initial lead capture through quotes and closed deals — all within a single, unified interface.

Built on **Laravel 9** and **Vue.js**, Art CRM is fast, modular, and fully self-hostable. Teams can be up and running within minutes and can extend the platform with custom attributes, automation workflows, and embeddable web forms — without writing a single line of code.

---

## 2. Key Differentiators / Value Propositions

| Benefit | Description |
|---|---|
| **100% Free & Open Source** | No subscriptions, no per-seat fees. MIT-licensed and self-hosted. |
| **All-in-One CRM** | Leads, contacts, activities, quotes, and email in one place. |
| **No-Code Automation** | Build powerful workflows without developer involvement. |
| **Embeddable Web Forms** | Capture leads from any website with a one-line JavaScript embed. |
| **Fully Customizable** | Add custom fields to any entity with no code changes. |
| **Enterprise-Grade Security** | Role-based access control, API tokens, and user group management. |
| **Modular Architecture** | Enable only the modules your team needs; extend with new ones. |
| **Self-Hosted & Private** | Your data stays on your own servers — no vendor lock-in. |
| **PDF Quote Generation** | Generate professional quotes and send them directly from the CRM. |
| **Multi-Language Ready** | Built-in i18n framework supports localization for global teams. |

---

## 3. Feature Modules

### 3.1 Dashboard

The Art CRM dashboard gives every user a real-time, at-a-glance view of business performance.

- **Customizable Dashboard Cards** — Show or hide widgets to match each user's workflow.
- **Key Metrics at a Glance** — Track open leads, activities due today, recent emails, and pipeline value.
- **Pipeline Overview** — Visual summary of deals across all stages.
- **Recent Activity Feed** — Stay updated on the latest team actions without leaving the dashboard.

---

### 3.2 Lead Management

The core of Art CRM. Manage every opportunity from first contact to closed deal.

- **Lead Pipeline View** — Kanban-style drag-and-drop board to move leads across stages.
- **Multiple Pipelines** — Create separate pipelines for different teams, products, or geographies.
- **Pipeline Stages** — Fully configurable stages with probability percentages.
- **Rotten Lead Tracking** — Automatically flag leads that have not been updated within a defined number of days.
- **Lead Sources & Types** — Categorize leads by source (website, referral, cold call, etc.) and type.
- **Lead Lost Reasons** — Record why a deal was lost to improve future processes.
- **Lead Tagging** — Apply multiple tags for fast filtering and organization.
- **Custom Attributes** — Add any additional fields (text, number, date, select, checkbox, etc.) to leads.
- **Lead Search** — Instant search across all lead records.
- **Bulk Operations** — Mass-update status or mass-delete multiple leads at once.
- **Data Export** — Export leads to Excel/CSV for external reporting.
- **Lead Detail View** — Full timeline of all activities, emails, quotes, and notes linked to a lead.

---

### 3.3 Contact Management

Keep every person and organization neatly organized and linked to relevant deals and activities.

**Persons**
- Store contact name, email addresses (multiple), and phone numbers (multiple).
- Link persons to one or more organizations.
- View all leads and activities associated with a person.
- Custom attributes for additional person-level data.
- Bulk delete and search.

**Organizations**
- Store company name, address, and contact details.
- Link multiple persons to a single organization.
- View all leads associated with an organization.
- Custom attributes for additional company-level data.
- Bulk delete and search.

---

### 3.4 Activity Tracking

Never miss a follow-up. Schedule and track every customer interaction.

- **Activity Types** — Log calls, meetings, and tasks.
- **Activity Scheduling** — Set due dates and times for every activity.
- **Participants** — Assign one or more team members to an activity.
- **File Attachments** — Attach relevant documents directly to an activity.
- **File Downloads** — Download previously uploaded files from the activity view.
- **Activity Calendar** — View upcoming activities in a calendar format.
- **Link to Leads** — Associate activities with specific leads for a complete interaction history.
- **Completion Status** — Mark activities as done to keep the pipeline clean.

---

### 3.5 Quote Management

Create, manage, and send professional sales quotes directly from the CRM.

- **Quote Builder** — Add line items with product name, quantity, price, tax, and discount.
- **Pricing Controls** — Apply per-item discounts and taxes, plus global adjustment amounts.
- **PDF Export & Print** — Generate print-ready PDF quotes using the built-in PDF engine.
- **Quote Linking** — Attach quotes directly to leads and contacts.
- **Custom Attributes** — Extend quotes with additional custom fields.
- **Quote Listing** — Search, filter, and manage all quotes from a central list view.
- **Bulk Delete** — Remove multiple quotes in a single action.

---

### 3.6 Email Management

A full-featured email client embedded inside the CRM — no switching tabs.

- **Compose & Send** — Write and send emails to contacts and leads without leaving the platform.
- **Inbound Email Parsing** — Receive replies directly into the CRM via Sendgrid inbound parse webhook.
- **Email Threading** — Nested conversation view keeps email chains organized.
- **Folder Organization** — Inbox, Sent, Drafts, Trash, and custom folders.
- **Attachments** — Send and receive file attachments within CRM emails.
- **Link to Leads/Contacts** — Automatically associate emails with the relevant CRM record.
- **Bulk Delete** — Manage email clutter with mass deletion.

---

### 3.7 Product Catalog

Maintain a centralized catalog of products and services to streamline quote creation.

- **Product Listing** — Browse and manage all products in a searchable list.
- **Product Details** — Name, description, SKU, price, and additional attributes.
- **Quote Integration** — Select products directly when building quotes.
- **Bulk Operations** — Mass-delete products from the catalog.

---

### 3.8 Workflow Automation

Eliminate repetitive tasks with a powerful, no-code automation engine.

- **Trigger Events** — Trigger workflows on lead creation, lead update, and other entity events.
- **Condition Builder** — Define rules using AND/OR logic across any standard or custom field.
- **Automated Actions** — Execute actions automatically when conditions are met:
  - Send an email (using a template)
  - Create a follow-up activity
  - Assign lead to a user or group
  - Update a lead field
- **Multiple Workflows** — Create as many workflows as needed for different scenarios.
- **Enable/Disable** — Toggle any workflow on or off without deleting it.

---

### 3.9 Web Forms

Capture leads from any external website without any backend development.

- **Form Builder** — Choose which CRM fields to expose on the form (standard and custom).
- **Custom Styling** — Set form colors, button text, and labels to match your brand.
- **JavaScript Embed** — One-line `<script>` tag embeds the form on any webpage.
- **Auto Lead Creation** — Submissions automatically create new lead records in the CRM.
- **Multiple Forms** — Create separate forms for different campaigns or landing pages.
- **Form Listing** — Manage all forms from a central panel.

---

### 3.10 Custom Attributes

Extend any CRM entity with additional fields — without touching the codebase.

- **Supported Entities** — Leads, Contacts (Persons & Organizations), and Quotes.
- **Field Types** — Text, Textarea, Number, Date, Datetime, Boolean (Yes/No), Select (dropdown), Multi-Select, Email, Phone.
- **Required Fields** — Mark any attribute as required to enforce data quality.
- **Sort Order** — Control the display order of attributes in forms and detail views.
- **Select Options** — Define custom options for dropdown and multi-select fields.
- **No-Code** — Add, edit, and remove attributes entirely from the settings panel.

---

### 3.11 Email Templates

Create reusable email templates for consistent, on-brand communication.

- **Template Editor** — Write and format email templates with a rich editor.
- **Workflow Integration** — Use templates as the content for automated workflow emails.
- **Template Listing** — Search and manage all templates from a central list.
- **Bulk Delete** — Remove multiple templates at once.

---

### 3.12 Tag Management

Organize CRM records with a flexible tagging system.

- **Create & Manage Tags** — Define tags from the settings panel.
- **Tag Leads** — Apply multiple tags to any lead for fast segmentation.
- **Tag Filtering** — Filter lead lists by one or more tags.
- **Bulk Tag Operations** — Add or remove tags from multiple records simultaneously.
- **Color-Coded Tags** — Visual differentiation for quick scanning.

---

### 3.13 User & Role Management

Control who can see and do what inside the CRM.

**Users**
- Create and manage user accounts.
- Enable or disable user access without deleting accounts.
- Assign users to roles and groups.
- API token generation per user for programmatic access.
- Bulk user operations.

**Roles**
- Create custom roles with granular permission sets.
- **Permission Types:** Full access (`all`), Custom permissions (`custom`), or No access (`none`).
- Assign any combination of permissions to a custom role.
- Apply roles to users to instantly enforce access rules.

**Groups**
- Organize users into groups (e.g., Sales Team East, Support Team).
- Use groups as assignment targets in workflow automation.

---

### 3.14 Reporting & Export

Make data-driven decisions with built-in reporting and export capabilities.

- **Dashboard Analytics** — Key KPIs visible at a glance on the customizable dashboard.
- **Lead Export** — Export any filtered lead list to Excel (`.xlsx`) or CSV.
- **Attribute Export** — Export custom attribute definitions.
- **Pipeline Reporting** — Stage-by-stage breakdown of lead values and probabilities.
- **Quote Reports** — Track quote totals, discount amounts, and tax across deals.

---

## 4. Platform Capabilities

| Capability | Details |
|---|---|
| **Multi-User** | Unlimited users with individual accounts |
| **Multi-Pipeline** | Multiple sales pipelines for different teams or products |
| **Multi-Language** | Built-in i18n framework, easily localizable |
| **REST API** | Full REST API for integrations and custom applications |
| **Modular Design** | 16 independent modules — enable only what you need |
| **Drag & Drop** | Kanban board for lead pipeline management |
| **PDF Generation** | Quote PDF creation powered by DomPDF |
| **Excel/CSV Export** | Export data via Maatwebsite Excel |
| **Email Integration** | Send via SMTP; receive via Sendgrid inbound parse |
| **File Storage** | Local disk or AWS S3 for uploaded files and attachments |
| **Docker Support** | Ready-to-use Docker Compose configuration |
| **Self-Hosted** | Deploy on any Linux server (Apache / NGINX) |

---

## 5. System Requirements & Tech Stack

### Minimum Server Requirements

| Component | Requirement |
|---|---|
| **PHP** | 8.1 or higher |
| **Database** | MySQL 5.7.23+ or MariaDB 10.2.7+ |
| **Web Server** | Apache 2 or NGINX |
| **RAM** | 3 GB minimum |
| **Composer** | 1.6.5+ |
| **Node.js & npm** | 8.11.3 LTS+ |

### Tech Stack

**Backend**
- PHP 8.1 · Laravel 9 · Laravel Sanctum · Laravel Sail (Docker)
- Composer · PHPUnit / Pest · DomPDF · Maatwebsite Excel

**Frontend**
- Vue.js · Laravel Mix · PostCSS · Blade Templating

**Data & Caching**
- MySQL / MariaDB · Redis (optional) · Memcached (optional)

**Infrastructure**
- Docker (PHP 7.4 / 8.0 / 8.1 / 8.2 images available)
- AWS S3 compatible object storage (optional)
- Sendgrid (optional, for inbound email parsing)

---

## 6. Security & Access Control

- **Session-Based Authentication** — Secure login with CSRF protection and encrypted cookies.
- **API Token Authentication** — Laravel Sanctum tokens with configurable expiration.
- **Role-Based Access Control (RBAC)** — Granular permissions enforced at middleware level.
- **User Status Enforcement** — Disabled users are automatically logged out on next request.
- **Password Reset Flow** — Secure token-based password reset via email.
- **CORS Configuration** — Configurable cross-origin resource sharing for API access.
- **Proxy Trust** — Configurable trusted proxy headers for load balancer deployments.

---

## 7. Integrations

| Integration | Purpose |
|---|---|
| **Sendgrid** | Inbound email parsing — receive customer replies directly into the CRM |
| **SMTP** | Outbound email delivery via any standard SMTP provider |
| **AWS S3** | Cloud file storage for attachments and uploads |
| **REST API** | Integrate Art CRM with any third-party tool or custom application |
| **Web Forms (JS Embed)** | Embed lead capture forms on any external website or landing page |

---

## 8. Pricing / Open Source

Art CRM is **completely free** and **open source** under the **MIT License**.

- ✅ No monthly subscription
- ✅ No per-seat or per-user fees
- ✅ No feature gating
- ✅ Full source code access
- ✅ Self-hosted on your own infrastructure
- ✅ Community support via GitHub Issues

> Hosted/managed plans and enterprise support packages may be offered separately. Contact the team for details.

---

## 9. Website Page Content Guide

This section maps product features to the specific sections of each public-facing website page.

---

### 9.1 Homepage

**Hero Section**
- **Headline:** "The Free, Open-Source CRM for Growing Teams"
- **Sub-headline:** "Manage leads, contacts, activities, quotes, and emails — all in one place. Self-hosted, fully customizable, and 100% free."
- **Primary CTA:** "Get Started Free" → links to Sign Up page
- **Secondary CTA:** "Live Demo" → links to demo.artcrmcrm.com
- **Hero Visual:** Screenshot or animated GIF of the lead pipeline Kanban board.

**Social Proof / Trust Bar**
- "MIT Licensed" · "Open Source" · "Self-Hosted" · "No Credit Card Required"

**Feature Highlights (3–4 cards)**
1. **Pipeline Management** — Drag-and-drop Kanban board with multiple pipelines and stages.
2. **Workflow Automation** — Build no-code automations to eliminate repetitive tasks.
3. **Embeddable Web Forms** — Capture leads from any website with a one-line embed.
4. **PDF Quotes** — Create and send professional quotes without leaving the CRM.

**Module Overview Section**
List all 10+ modules with a one-line description and icon (Leads, Contacts, Activities, Quotes, Email, Products, Workflows, Web Forms, Custom Attributes, Roles & Users).

**Open Source CTA Section**
- "Art CRM is 100% free and open source. Host it on your own servers, fork it, customize it — it's yours."
- CTA: "View on GitHub"

**Footer**
- Links: Features · Pricing · Documentation · GitHub · Contact

---

### 9.2 Sign Up / Get Started

**Page Goal:** Guide visitors to self-host Art CRM or access the demo.

**Sections:**

**Option A — Try the Demo**
- Button: "Launch Live Demo" → demo.artcrmcrm.com
- Note: "No sign-up required. Explore all features instantly."

**Option B — Self-Host (Free)**
- Step-by-step installation overview:
  1. Requirements: PHP 8.1+, MySQL, Composer, Node.js
  2. Clone the repository from GitHub
  3. Run `composer install` and `npm install`
  4. Configure `.env` with database and mail credentials
  5. Run `php artisan migrate` and `php artisan db:seed`
  6. Visit the app at your configured URL
- CTA: "Read the Full Installation Guide" → (link to docs/README)
- Alternative: "Deploy with Docker" → (docker-compose instructions)

**Option C — Hosted Plan (if applicable)**
- "Want us to manage the hosting? Contact us for a hosted plan."
- CTA: "Contact Us"

---

### 9.3 Features Page

Organize into thematic sections with screenshots/illustrations for each:

**Section 1 — Lead & Pipeline Management**
- Multiple configurable pipelines
- Drag-and-drop Kanban board
- Stage probabilities and rotten-lead alerts
- Lead sources, types, and lost-reason tracking
- Full lead timeline (activities, emails, quotes)
- Bulk operations and data export

**Section 2 — Contact Management**
- Persons with multiple emails and phone numbers
- Organizations with linked contacts
- Custom fields for any additional data
- Linked leads and activity history

**Section 3 — Activity & Calendar**
- Log calls, meetings, and tasks
- Schedule with due dates and multiple participants
- File attachments on activities
- Activity linked to leads and contacts

**Section 4 — Quote Management**
- Drag-and-drop line item builder
- Per-item discount, tax, and global adjustment
- PDF generation and print-ready output
- Quotes linked to leads and contacts

**Section 5 — Built-in Email Client**
- Compose and send without leaving the CRM
- Receive replies via Sendgrid inbound parse
- Threaded conversation view
- Attachments, folders, and bulk operations

**Section 6 — Workflow Automation**
- Event-based triggers (lead created, lead updated)
- AND/OR condition builder across any field
- Actions: send email, create activity, update field, assign user
- Enable/disable workflows without deleting them

**Section 7 — Embeddable Web Forms**
- No-code form builder
- Custom brand colors and button text
- One-line JavaScript embed for any website
- Auto-creates CRM leads on submission

**Section 8 — Custom Attributes**
- Text, number, date, select, multi-select, boolean, and more
- Available on leads, contacts, and quotes
- No-code configuration from the settings panel

**Section 9 — Security & User Management**
- Unlimited users with role-based access control
- Custom roles with granular permission sets
- User groups for team-based assignments
- API tokens for integrations

**Section 10 — Open & Extensible**
- MIT-licensed open-source code
- 16 modular packages — add your own
- REST API for any external integration
- Docker-ready for easy deployment

**Comparison Table (optional)**
Compare Art CRM against common CRM platforms on: price, self-hosted, open source, custom attributes, automation, web forms, PDF quotes, API access.

---

### 9.4 Contact Us Page

**Page Goal:** Let visitors ask questions, request enterprise support, or report issues.

**Contact Form Fields:**
- Name (required)
- Email Address (required)
- Company Name (optional)
- Subject — dropdown: General Inquiry / Enterprise Support / Bug Report / Feature Request / Partnership
- Message (required)
- Submit button: "Send Message"

**Additional Contact Options:**
- **GitHub Issues:** "Report a bug or request a feature on [GitHub Issues](https://github.com/artslabcreatives/art-crm/issues)"
- **Email:** hello@artcrmcrm.com *(placeholder — replace with actual)*
- **Website:** artcrmcrm.com

**FAQ Section (optional, on same page):**

| Question | Answer |
|---|---|
| Is Art CRM really free? | Yes. Art CRM is MIT-licensed open source software. There are no fees. |
| Do I need technical knowledge to install it? | Basic Linux and PHP hosting knowledge is helpful. Docker support makes setup easier. |
| Can I customize the source code? | Absolutely. The MIT license allows modification, redistribution, and commercial use. |
| Is there a hosted/cloud version? | Contact us to discuss hosted or managed plans. |
| How do I get support? | Community support is available via GitHub Issues. Enterprise support packages may be available — contact us. |
| What databases are supported? | MySQL 5.7.23+ and MariaDB 10.2.7+. |
| Can I import existing CRM data? | Data can be imported via the REST API or directly via database migration. |

---

*Last updated: April 2026 · Art CRM v1.2.4*
