# Resume

Work history and skills of [ericknyoto](https://github.com/ericknyoto).

## Basic information

| key | value |
|:---|:---|
| Name | Erick Nyotowijoyo |
| Location | Bali, Indonesia |
| Role | IT Development Manager at PT Bonofactum |
| GitHub | [ericknyoto](https://github.com/ericknyoto) |
| LinkedIn | [ericknyoto](https://www.linkedin.com/in/ericknyoto/) |
| Email | ericknyoto@gmail.com |

## Summary

I'm an IT Development Manager who still works in the code. I have spent my whole career at one company, PT Bonofactum, and moved from Software Developer to Senior Developer, Lead Developer and then manager of a team of six developers.

My base is Laravel and PHP, with nearly 12 years of Laravel: REST APIs, system integrations, automated testing, CI/CD and infrastructure. Along the way I have integrated with DHL, Metapack, Zalora, Lazada, Shopee, THE ICONIC, Tradebyte and ChannelAdvisor.

## What I work on now

I make a codebase and a team's workflow reliable for AI coding agents. Rules are checked by machines, not remembered from prose. Agents work inside feedback loops the team can trust. People keep the decisions.

- **Rules become checks.** When an agent, or a person, gets something wrong, the fix goes as far up this ladder as it can: a better design, a static rule, a test or runtime guard, a verification model, and only then a sentence of prose. New code passes Larastan level 6, and 10 custom static analysis rules enforce conventions that used to live in documents.
- **A ratchet for suppressions.** The number of static analysis suppressions may only go down. A pull request that raises it fails CI unless a code owner approves the exception.
- **Context an agent can read.** Decisions are written as architecture decision records, 122 so far, next to a glossary of the domain language. Each repository keeps a short instruction file of its own. CI fails a pull request when those documents stop matching the code. I trim these files and test whether the text helps an agent before keeping it.
- **Formal model checking for the flows that cost money.** Order, refund, stock and price flows are modelled in TLA+ and checked against crashes, retries and overlapping runs, before and after a change. There are 11 such models today.
- **Safe access to real environments.** Agents reach staging and production through MCP servers. Production is read-only. Staging writes are audited. The guards sit on the server, so they hold whichever agent client a developer uses.
- **CI the team can believe.** A failed test is rerun once, a flaky test gets an issue and can be quarantined, and a nightly run covers the full suite on MySQL. An agent, like a developer, needs a red build to mean something.
- **From requirement to pull request.** A requirement goes through a clarifying interview, a written spec and tickets before any code. When a ticket is ready for review, an agent does a first-pass review automatically.

What I have not measured yet is the effect on delivery speed and on the number of bugs. I will say so until I have data I trust.

## What I'm good at

- Leading a small team through a change in how software is built, without lowering the bar for quality
- Backend and integration work in Laravel and PHP: REST APIs, third-party platforms, queues and data that must stay consistent
- Shortening feedback loops. I cut our CI/CD pipeline from around 30 minutes to 3
- Turning a repeated review comment into an automated check
- Code review and mentoring

## What I'm less good at

- I haven't built my own framework
- When I switch between programming languages, I reach for the cheat sheet if I need it

## Skills

### Used every day

| Area | Skills |
|:---|:---|
| Languages and frameworks | PHP, Laravel |
| Data | MySQL |
| Testing and analysis | PHPUnit, PHPStan / Larastan |
| Delivery | GitHub Actions, Docker, Git |
| AI coding agents | Claude Code, agent skills, MCP servers |
| Practice | Code review, architecture decision records, Scrum |

### Used regularly

| Area | Skills |
|:---|:---|
| Infrastructure | Linux |
| Verification | TLA+ |
| Languages | Shell, TypeScript |
| Automation | n8n |

### Used before

| Area | Skills |
|:---|:---|
| Infrastructure | Terraform, Ansible |
| Frontend | Vue, Tailwind CSS |
| Languages | Python, JavaScript |
| CMS | WordPress |

## Work history

# PT Bonofactum (August 2013 – present)

## IT Development Manager (January 2026 – present)

### Overview

I lead the development team across backend engineering, integrations, DevOps, automated testing and agile delivery. My main work is described under [What I work on now](#what-i-work-on-now).

### Technologies

- Laravel, PHP, MySQL
- PHPStan / Larastan, PHPUnit, TLA+
- GitHub Actions, Docker
- Claude Code, MCP

### Team size

- 6 developers

### My role

- Set the engineering standards and move them from documents into automated checks
- Decide architecture together with the team and record each decision
- Design the workflow from requirement to pull request for a team that works with coding agents
- Mentor developers and review code

## Lead Developer (January 2023 – January 2026)

### Overview

I led the delivery of Laravel systems through code review, mentoring, DevOps and Scrum.

### Technologies

- Laravel, PHP, MySQL
- PHPUnit
- Docker, Terraform, Ansible, GitHub Actions

### My role

- Kept implementation quality up through automated testing and code review
- Directed REST API integrations with DHL, Metapack, Zalora, Lazada, Shopee, THE ICONIC, Tradebyte and ChannelAdvisor
- Cut the CI/CD pipeline from around 30 minutes to 3
- Built and maintained the platform and its infrastructure

## Senior Developer (January 2018 – December 2022)

### Overview

I built and maintained Laravel applications, REST APIs and system integrations.

### Technologies

- Laravel, PHP, MySQL
- PHPUnit
- Docker, Ansible, Terraform, GitHub Actions

### My role

- Designed backend features and integrations
- Wrote automated tests and reviewed code
- Supported delivery and infrastructure
- Was the person other developers came to with technical problems

## Software Developer (August 2013 – December 2017)

### Overview

I built and maintained web applications with Laravel, PHP and MySQL.

### Technologies

- Laravel, PHP, MySQL

### My role

- Built backend features, REST APIs and third-party integrations
- Debugged and maintained production applications
