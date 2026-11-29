# VENUS Digital Solutions — Public Website

This repository contains the existing public company website, previously branded TERAVEX, and is being aligned with the VENUS Digital Solutions platform direction. This README records the agreed product direction; it does not imply that the planned portals or backend have already been implemented.

## Platform direction

VENUS Digital Solutions is evolving from a public company website into a managed digital-services platform. Clients request work from the company; the founder reviews each request, quotes and approves it, creates a project, assigns verified team members, supervises delivery and manages client payments. Freelancers work as an internal, approved delivery team rather than as independent sellers competing on an open marketplace.

The intended initial team capacity is approximately 15–20 approved freelancers. Recruitment and onboarding may be paused when capacity is reached.

## Website areas and access

The planned primary domain is `venusdigitalsolutions.co.ke` (exact domain spelling, DNS and hosting attachment must be verified before launch).

The platform will have three distinct experiences:

1. **Public client website** — company information, services, packages, project enquiries and, in a later phase, client accounts, cart, checkout and payments.
2. **Freelancer workspace** — private, individual accounts for approved team members. Planned route: `/Pruden/{username}`.
3. **Founder and co-founder workspace** — private management entry point at `/Founder-Pruden`, with individual accounts and role-based access for the founder, co-founders and delegated managers.

The route is an entry point, not an authentication mechanism. Passwords must never appear in URLs, source code, README files or shared records. Each person must authenticate with their own account. Supabase Auth is the planned identity layer, with server-side authorization and row-level security enforcing access to each user's own records.

### Access model

- The founder retains ultimate ownership and full platform control.
- Co-founders and selected managers may receive delegated, role-scoped permissions.
- Financial approvals, account approval, security settings and other sensitive actions remain founder-restricted unless the founder explicitly delegates them.
- Freelancers see only their own profile, assignments, task progress, project files/messages they are authorized to access, earnings and withdrawal history.
- Freelancers do not receive founder analytics, all-client records, all orders, company-wide financial data or user-management controls.
- Staff onboarding is invitation/approval-based. Public self-registration for freelancer or founder roles is not permitted.
- Client authentication and self-service checkout are deferred until the internal workspaces are stable.

## Core operating workflow

1. A client submits a project request or service enquiry through the public website.
2. The request enters the private founder/admin inbox.
3. The founder reviews scope, budget, deadlines, feasibility and required skills.
4. The founder prepares a quote and obtains client approval.
5. A project is created with deliverables, milestones, due dates and acceptance criteria.
6. The founder assigns one or more approved freelancers and records each person's agreed compensation before work starts.
7. Freelancers collaborate through assigned tasks, project messages and controlled file access.
8. The founder supervises progress and performs quality assurance.
9. The company delivers the approved work to the client and records payment status.
10. Contributor earnings are reconciled, approved and made available for payout under the agreed clearance policy.

## Planned workspaces and modules

### Founder administration

- Overview and operational metrics
- Client enquiry inbox and communication history
- Clients, quotes and orders
- Projects, milestones, tasks, deadlines and quality assurance
- Freelancer applications, verification, skills, availability and capacity
- Co-founder and delegated-manager role/permission management
- Client payments, project allocations, company infrastructure share and contributor ledger
- Withdrawal approvals and payout history
- Services, packages and pricing
- Reports, audit trail and platform settings

### Freelancer workspace

- Individual profile and approved skill set
- Assigned projects, tasks, milestones and deadlines
- Task acceptance, progress updates and submission of deliverables
- Authorized team communication and project files
- Project-specific agreed compensation and earnings ledger
- Withdrawal requests and payout status
- Account security and profile settings

### Client experience

- Public company and service information
- Project/service request submission
- Quote review and approval through the company
- Later-phase client account, order history, cart, checkout and payment experience

## Commercial and team compensation model

The planned team model is **project-based and performance/deliverable-based**, not a fixed monthly-salary model. There is no promise of a monthly salary, guaranteed monthly income or guaranteed volume of work. A freelancer is compensated for work that the company assigns and that is completed and accepted under the written project terms.

The current proposed allocation is:

- **7% company infrastructure share** from cleared project receipts, intended to support hosting, tools, operations, maintenance, development and improvement of the company platform.
- **93% contributor pool** for the people assigned to deliver that project. The pool is divided according to each person's agreed contribution and written project allocation; it is not automatically an equal split.

Before recruitment or signing agreements, the company must define in writing whether the 7% is calculated on gross client receipts or after payment-provider fees, taxes, refunds and chargebacks; how multi-person work is allocated; when earnings become payable; how incomplete, rejected or disputed work is handled; and the withdrawal clearance period and fees. No freelancer should begin a paid assignment without an agreed scope, deliverables, acceptance criteria, compensation and payment conditions recorded in writing.

This is a proposed commercial model, not a signed employment or contractor agreement. The actual legal relationship depends on the working arrangement and applicable Kenyan law, not simply on the label used. A Kenyan employment/labour professional should review the recruitment wording, contractor or employment classification, tax treatment, intellectual-property terms, confidentiality, dispute process and final agreements before public hiring begins.

## Financial controls and payment principles

- Clients pay VENUS Digital Solutions, not individual freelancers.
- All quotes, invoices, receipts, allocations, adjustments and payouts are recorded in a server-side ledger.
- Client-side calculations are never trusted for financial decisions.
- Deposits and milestone payments may be introduced after the payment workflow is finalized. A 50% deposit / 50% completion balance is still a proposal, not a confirmed policy.
- M-Pesa and bank payouts are planned options, subject to provider availability, compliance and verification.
- Payouts occur only after the relevant client funds clear, work is accepted, earnings are reconciled and the agreed hold/clearance period expires.
- The platform must never request or store a user's M-Pesa PIN, bank password or one-time password.
- Refunds, reversals, chargebacks, cancellations and disputes require explicit ledger entries and an auditable approval process.

## Planned technical architecture

- **Frontend:** existing Vite, React and TypeScript static website.
- **Hosting:** existing Render deployment; production domain and DNS mapping must be verified before a domain cutover.
- **Backend target:** the newly provisioned VENUS Digital Solutions Supabase project in the connected Pruden Technologies workspace.
- **Identity:** Supabase Auth with role-aware authorization.
- **Data:** PostgreSQL with row-level security, auditable project/finance records and server-side business rules.
- **Files:** private Supabase Storage buckets with authorization-aware access.
- **Server-side operations:** Supabase Edge Functions or other trusted server-side services for privileged actions, financial calculations, notifications and payment-provider callbacks.

The existing `teravex-website` repository is currently a static frontend. The repository audit did not find an application backend, Supabase migrations, Edge Functions or a backend schema to transfer. The new VENUS Supabase project is active, but currently has no application tables, migration history, Edge Functions or Storage buckets. Therefore, no backend migration has been performed. The target project is reserved for the future VENUS backend; unrelated Pruden Technologies databases must not be copied into it.

## Delivery sequence

1. Finalize and approve the platform specification, access model, compensation rules and legal review requirements.
2. Design and review the Supabase schema, authorization model, row-level security policies, audit trail and storage policy.
3. Build the founder administration workspace first.
4. Build the freelancer workspace with individual account isolation and project-scoped collaboration.
5. Integrate the two workspaces and test role boundaries, financial calculations, audit logging, security and recovery.
6. Only after internal workflows are stable, add client accounts, order history, cart, checkout and payment integrations.
7. Verify domain/DNS, production configuration, backups, monitoring and release checks before changing the live website.

## Current implementation status

- Existing public website source remains unchanged by this planning update.
- This update changes documentation only.
- The new VENUS Supabase project has been identified; no application schema or backend has been migrated or created.
- The public domain's exact spelling and Render/DNS attachment remain to be verified.
- The internal founder and freelancer accounts are not yet created.
- No payment provider, payout automation or client checkout has been activated.

## Existing frontend stack

- React + TypeScript
- Vite
- Tailwind CSS v4 utilities
- shadcn-compatible component structure in `src/components/ui`
- Framer Motion for the animated hero

### Local development

```bash
npm install
npm run dev
```

### Production build

```bash
npm run build
npm run preview
```

Build output: `dist/`. The current Render static-site configuration runs `npm install && npm run build` and publishes `dist`.

### Component conventions

- UI components: `src/components/ui`
- Shared utilities: `src/lib`
- Global styles: `src/index.css`
- `@/` alias resolves to `src/`
- `components.json` defines shadcn CLI aliases and stylesheet location.

Hero images are sourced from the TERAVEX Drive folder and optimized as WebP in `public/assets`.
