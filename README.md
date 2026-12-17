<!-- ============================================ -->
<!-- 1. HERO HEADER -->
<!-- ============================================ -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:B8860B,100:1C1712&height=120&section=header&text=&fontSize=0" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&pause=1200&color=B8860B&center=true&vCenter=true&width=750&lines=Hi+%F0%9F%91%8B%2C+I'm+Nanda+Kumar+Reddy;Full+Stack+Developer+%7C+React.js+%2F+Next.js;Building+GK+CRM+%E2%80%94+Multi-Tenant+SaaS" alt="Typing SVG" />

### Full Stack Developer · Founder @ GKA1 Enterprises Pvt Ltd
**Building production SaaS software for real businesses — not tutorials.**

<p>
  <img src="https://img.shields.io/badge/Frontend-React.js-61DAFB?style=flat-square&logo=react&logoColor=white" />
  <img src="https://img.shields.io/badge/Framework-Next.js-000000?style=flat-square&logo=next.js&logoColor=white" />
  <img src="https://img.shields.io/badge/Backend-Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white" />
  <img src="https://img.shields.io/badge/Database-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Payments-Razorpay-0C2451?style=flat-square&logo=razorpay&logoColor=white" />
</p>

<img src="https://komarev.com/ghpvc/?username=nandareddy-dev&style=flat-square&color=B8860B&label=Profile+Views" alt="Profile views" />

</div>

<br/>

<!-- ============================================ -->
<!-- 2. ABOUT ME -->
<!-- ============================================ -->

## 👨‍💻 About Me

I'm a Full Stack Developer based in Hyderabad, India, building **GK CRM** — a multi-tenant Business Management SaaS platform — from the ground up as the founder of **GKA1 Enterprises Pvt Ltd**.

- 🏗️ Architecting and shipping a production multi-tenant SaaS product end to end — schema design, RLS security policies, billing, and UI
- 🔐 Focused on getting the unglamorous parts right: tenant data isolation, role-based access control, and database-level security
- 💼 Run two business verticals (interior design services + digital marketing agency) that generate the real-world requirements driving the product roadmap
- 🌱 Every feature in GK CRM exists because an actual client or team member needed it
- 📍 Hyderabad, Telangana, India

---

<!-- ============================================ -->
<!-- 3. ARCHITECTURE HIGHLIGHTS (moved up) -->
<!-- ============================================ -->

## 🏛️ Architecture Highlights

Notes on decisions made while building GK CRM — the parts that don't show up in a screenshot but matter for a real multi-tenant product.

```mermaid
flowchart LR
    A[Next.js Client] -->|JWT| B[Supabase Auth]
    B --> C{Row Level Security}
    C -->|tenant_id + role check| D[(PostgreSQL Tables)]
    E[Razorpay Webhooks] -->|signed events| F[Server Route]
    F -->|updates plan state| D
    D -. triggers .-> G[Lead ownership sync]
```

- **Row Level Security (RLS) as the source of truth** — tenant isolation and role-based visibility are enforced at the database layer, not just in application code, so a bug in the frontend can't leak another tenant's data
- **Claim-based lead ownership** — a Postgres trigger assigns lead ownership on first action, keeping `owner_id` (used by RLS) and `assigned_to` (used by the UI) in sync
- **Paginated data fetching** — custom fetch utilities bypass Supabase's default row caps for tenants with large datasets
- **Webhook-driven subscription state** — Razorpay webhooks are the single source of truth for plan/subscription activation, not client-side confirmation
- **Separation of concerns** — clear boundary between tenant-facing modules (CRM, HRMS, Billing) and the super-admin layer (tenant management, revenue dashboard, support tickets)

---

<!-- ============================================ -->
<!-- 4. FEATURED PROJECTS -->
<!-- ============================================ -->

## 🚀 Featured Projects

<table>
<tr>
<td width="100%">

### 🏢 GK CRM — Multi-Tenant Business Management SaaS
**Flagship Project**

A production multi-tenant CRM built for service businesses, live and in use by real businesses. Handles lead management, HR/attendance, billing, and role-based reporting for multiple tenant companies on shared infrastructure with strict data isolation.

<!--
  TODO: replace the sentence above with real numbers once you have them, e.g.
  "Live with X tenant companies and Y active users."
  Don't add numbers you can't back up.
-->

**Core Modules**

| Module | What it does |
|---|---|
| 🎯 Lead Management | Multi-stage pipeline, ownership & claim-based visibility, real-time updates |
| 👥 HRMS | Attendance tracking, leave accrual, payslip generation |
| 💰 Billing & Finance | Invoices, quotations, Razorpay subscriptions, payment tracking |
| 🔐 Access Control | Tenant admin / staff role separation enforced via PostgreSQL RLS |
| 📊 Analytics | Live pipeline, revenue, and team-performance dashboards |
| 🏗️ Projects | Milestone-based payment and delivery tracking |
| 🛒 Lead Marketplace | Cross-tenant lead distribution module |

<!--
  SCREENSHOTS: add images to an `assets/` folder in this repo, then uncomment.

  **Preview**

  <p align="center">
    <img src="assets/dashboard.png" alt="GK CRM Dashboard" width="48%" />
    <img src="assets/lead-pipeline.png" alt="GK CRM Lead Pipeline" width="48%" />
  </p>
-->

**Built With**

<p>
  <img src="https://img.shields.io/badge/-Next.js-000000?style=flat-square&logo=next.js&logoColor=white" />
  <img src="https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/-Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" />
  <img src="https://img.shields.io/badge/-Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white" />
  <img src="https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/-Node.js-339933?style=flat-square&logo=node.js&logoColor=white" />
  <img src="https://img.shields.io/badge/-Razorpay-0C2451?style=flat-square&logo=razorpay&logoColor=white" />
</p>

🔗 **Live:** [gkdigitalsolutions.in](https://gkdigitalsolutions.in) &nbsp;·&nbsp; **App:** [crm.gkdigitalsolutions.in](https://crm.gkdigitalsolutions.in)

</td>
</tr>
</table>

---

<!-- ============================================ -->
<!-- 5. TECH STACK -->
<!-- ============================================ -->

## 🛠️ Tech Stack

**Frontend**

<p>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" />
</p>

**Backend & Database**

<p>
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white" />
  <img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white" />
  <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
</p>

**Payments & Infrastructure**

<p>
  <img src="https://img.shields.io/badge/Razorpay-0C2451?style=for-the-badge&logo=razorpay&logoColor=white" />
  <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
</p>

---

<!-- ============================================ -->
<!-- 6. CURRENT FOCUS -->
<!-- ============================================ -->

## 🎯 Current Focus

- 🔧 Hardening GK CRM's RLS policies and plan-based feature gating ahead of wider commercial rollout
- 📈 Building out the Lead Marketplace module for cross-business lead distribution
- 🧩 Refining the super-admin panel for multi-tenant subscription and revenue management
- 📚 Deepening backend fundamentals — database security, triggers, and query performance at scale

---

<!-- ============================================ -->
<!-- 7. GITHUB ANALYTICS -->
<!-- ============================================ -->

## 📊 GitHub Analytics

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=nandareddy-dev&show_icons=true&theme=default&hide_title=false&count_private=true" alt="GitHub Stats" height="165" />
  <img src="https://streak-stats.demolab.com/?user=nandareddy-dev&theme=default" alt="GitHub Streak" height="165" />
</p>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=nandareddy-dev&layout=compact&theme=default" alt="Top Languages" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=nandareddy-dev&theme=minimal&hide_border=true" alt="Activity Graph" width="100%" />
</p>

---

<!-- ============================================ -->
<!-- 8. CONTRIBUTION SNAKE -->
<!-- Needs .github/workflows/snake.yml to run once (see snake.yml file). -->
<!-- Until the workflow has run, this image will look broken. -->
<!-- ============================================ -->

## 🐍 Contribution Snake

<p align="center">
  <img src="https://raw.githubusercontent.com/nandareddy-dev/nandareddy-dev/output/github-contribution-grid-snake.svg" alt="Contribution Snake" width="100%" />
</p>

---

<!-- ============================================ -->
<!-- 9. CONTACT -->
<!-- ============================================ -->

## 📫 Let's Connect

<p align="center">
  <a href="https://gkdigitalsolutions.in"><img src="https://img.shields.io/badge/Website-gkdigitalsolutions.in-B8860B?style=for-the-badge&logo=googlechrome&logoColor=white" /></a>
  <a href="mailto:nandareddy709@gmail.com"><img src="https://img.shields.io/badge/Email-Contact_Me-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://github.com/nandareddy-dev"><img src="https://img.shields.io/badge/GitHub-nandareddy--dev-181717?style=for-the-badge&logo=github&logoColor=white" /></a>
</p>

<p align="center">
  🏢 GKA1 Enterprises Pvt Ltd &nbsp;·&nbsp; 📍 Hyderabad, Telangana, India
</p>

---

<!-- ============================================ -->
<!-- 10. FOOTER -->
<!-- ============================================ -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1C1712,100:B8860B&height=100&section=footer" width="100%"/>

**Thanks for stopping by.** If you're building something in the SaaS / CRM / business-tooling space, I'd enjoy comparing notes.

👉 *Check out [GK CRM](https://crm.gkdigitalsolutions.in) if this kind of work interests you.*

</div>
