# Fahim Shahriyear Hossain

**Senior Backend Engineer · Payments & Fintech · PCI DSS · AI-Native Development**

[![Portfolio](https://img.shields.io/badge/Portfolio-shahriyear.github.io-6366f1?style=flat-square)](https://shahriyear.github.io/portfolio/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-shahriyear-0a66c2?style=flat-square)](https://linkedin.com/in/shahriyear)
[![Email](https://img.shields.io/badge/Email-shahriyear%40gmail.com-ea4335?style=flat-square)](mailto:shahriyear@gmail.com)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-%2B880%201749--798295-25d366?style=flat-square)](https://wa.me/8801749798295)

AI-native backend engineer with 8+ years of experience, most of it in payments. I lead the backend for **PortPos**, Portonics' payment gateway: around **300M BDT a month**, **500+ merchants** and **10M+ users**. I design the systems, AI agents write most of the code, and I review every change before it goes to production. I also own the PCI DSS and Bangladesh Bank audits.

📍 Dhaka, Bangladesh (GMT+6) · Open to full-time remote roles with EU or US overlap

---

## How I work

- **Agents write, I design and review.** Claude Code and Codex write most of my code. I decide the design and give the agent the context it needs to get it right.
- **Spec-driven development.** I write the spec first, with requirements, edge cases and acceptance criteria. The agent builds against it and the tests check the result.
- **Context for agents.** I planned our PHP 8.5 / Symfony 8.1 migration with Claude Code: CLAUDE.md, migration plan, ADRs, testing strategy and working rules for the agents.
- **AI across the workflow.** PR reviews, incident debugging, log analysis, and arguing through designs before I pick one.
- **Team enablement.** I introduced AI coding to my team and trained them on what to hand to an agent, what to keep for themselves, and how to get good output quickly.

## Impact at PortPos

| Result | How |
| --- | --- |
| Transaction mismatches **10% → 0.5%** | Redesigned verification, reconciliation, retries and revalidation |
| **No duplicate payments** from retries or race conditions | Transaction state machine and idempotency layer |
| Platform latency **down 60%** | Missing indexes, rewritten slow queries, fewer expensive joins |
| **99.99%** uptime | Centralized logging, monitoring and alerting on ELK and Kibana |
| Monolith split into **separately deployed apps** | Payment page, merchant panel, admin panel and a unified invoice API, on Clean and Hexagonal Architecture |
| **PCI DSS** and **Bangladesh Bank** audits | Led with international QSAs: documentation, evidence, vulnerability assessments, pen test fixes |

## Tech stack

| Area | Tools |
| --- | --- |
| Backend | PHP 8.5, Symfony 8.1, Laravel, Node.js, Express.js, Go, REST APIs |
| Architecture | Clean Architecture, Hexagonal Architecture |
| Payments | CyberSource, Mastercard MPGS, 3DS, card-on-file (CIT/MIT), bKash, Nagad, Rocket, Upay |
| Data & messaging | MySQL, Redis, Elasticsearch, RabbitMQ |
| Cloud & DevOps | AWS (EC2, Route 53, S3, CodeDeploy), Docker, Jenkins, Linux, Bash |
| Monitoring | ELK Stack, Kibana, alerting |
| Security | PCI DSS, tokenization, encryption, access control, audit logging |
| AI tools | Claude Code, Codex, ChatGPT, GitHub Copilot, N8N, LangChain |
| Frontend | React.js, Next.js, Redux |
| Also used | Python, MongoDB |

## Experience

### Portonics Limited · Senior Software Engineer & Team Lead
*March 2020 – Present · Dhaka*

- Led the split of the legacy monolith into separately deployed apps. Business logic no longer depends on the framework.
- Integrated card payments (Visa, Mastercard, Amex, Diners Club) through CyberSource and Mastercard MPGS, with 3DS and stored-card flows, plus local wallets bKash, Nagad, Rocket and Upay.
- Wrote the transaction state machine and idempotency layer, and rebuilt gateway callback and IPN verification.
- Built CI/CD with Jenkins, AWS CodeDeploy and Docker. Worked with DevOps on infrastructure across several cloud providers and a colocation site.
- Lead a team of 7: code review, releases, architecture calls and sprint planning.
- Also built recurring subscriptions, a central notification service, SendBill, and a backward-compatible invoice API migration.

### Venus IT Limited · Software Engineer
*April 2019 – February 2020 · Dhaka*

Built parts of an ERP and finance system for NGOs: KYC, EMI tracking, payment reminders and reports. Also automated some of their manual workflows.

### Link-Up Technology Limited · Software Engineer
*September 2018 – April 2019 · Dhaka*

Worked on POS and accounting software for retail shops, mostly on reporting and billing.

## Education

- **B.Sc. in Computer Science and Engineering**, Daffodil International University, Dhaka · 2019
- **Diploma in Computer Technology**, Naogaon Polytechnic Institute, Naogaon · 2015

---

**Looking for:** senior backend or tech lead roles in payments and fintech, full-time remote with EU or US overlap. The fastest way to reach me is [email](mailto:shahriyear@gmail.com). More on my [portfolio](https://shahriyear.github.io/portfolio/).
