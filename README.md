# Claude Code Skills Collection

400+ skills for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) covering engineering, architecture, AI/ML, marketing, product, finance, DevOps, and more. Skills auto-trigger based on your task or can be invoked manually with `/skill-name`.

## Installation

```bash
# Clone the repo
git clone https://github.com/patelpa1639/claude-skills.git

# Copy skills into your Claude Code config
cp -r claude-skills/* ~/.claude/skills/
```

That's it — skills are available immediately in your next Claude Code session.

### Optional: Auto-trigger skills

By default, skills only activate when you invoke them with `/skill-name`. To have Claude automatically use relevant skills based on your task, add this to `~/.claude/CLAUDE.md`:

```markdown
## Auto-use Skills

When working on any task, proactively check if any of your installed skills match the task at hand.
If a skill is relevant, invoke it using the Skill tool WITHOUT waiting for the user to ask.
```

## Usage

```
# Invoke a skill explicitly
/senior-backend

# Or just describe your task — if auto-trigger is enabled, the right skill fires automatically
"design a REST API for user management"  →  api-design triggers
"write tests for the auth module"        →  tdd-workflow triggers
"audit our dependencies"                 →  dependency-auditor triggers
```

---

## Skill Catalog

### Engineering

| Skill | Description |
|-------|-------------|
| `senior-backend` | Designs and implements backend systems including REST APIs, microservices, database architectures, authentication flows, and security hardening. |
| `senior-frontend` | Frontend development for React, Next.js, TypeScript, and Tailwind CSS applications. |
| `senior-fullstack` | Fullstack development toolkit with project scaffolding for Next.js, FastAPI, MERN, and Django stacks. |
| `backend-patterns` | Backend architecture patterns, API design, database optimization, and server-side best practices. |
| `frontend-patterns` | Frontend development patterns for React, Next.js, state management, and performance optimization. |
| `api-design` | REST API design patterns including resource naming, status codes, pagination, filtering, error responses, and versioning. |
| `coding-standards` | Universal coding standards, best practices, and patterns for TypeScript, JavaScript, React, and Node.js. |
| `deployment-patterns` | Deployment workflows, CI/CD pipelines, Docker containerization, health checks, and rollback strategies. |
| `docker-patterns` | Docker and Docker Compose patterns for local development, container security, networking, and multi-service orchestration. |
| `security-review` | Comprehensive security checklist for authentication, user input, secrets, API endpoints, and payment features. |
| `security-scan` | Scans Claude Code configuration for security vulnerabilities, misconfigurations, and injection risks. |
| `tdd-workflow` | Enforces test-driven development with 80%+ coverage including unit, integration, and E2E tests. |
| `tdd-guide` | TDD skill for writing unit tests, generating fixtures and mocks, and guiding red-green-refactor workflows. |
| `e2e-testing` | Playwright E2E testing patterns, Page Object Model, configuration, CI/CD integration, and flaky test strategies. |
| `verification-loop` | Comprehensive verification system covering linting, tests, and code quality checks. |
| `plankton-code-quality` | Write-time code quality enforcement — auto-formatting, linting, and Claude-powered fixes on every file edit. |
| `code-reviewer` | Code review automation for TypeScript, JavaScript, Python, Go, Swift, and Kotlin. |
| `tech-debt-tracker` | Scans codebases for technical debt, scores severity, tracks trends, and generates remediation plans. |
| `dependency-auditor` | Audits project dependencies for security vulnerabilities, outdated packages, and license compliance. |
| `stress-test` | Business assumption stress-testing framework for evaluating plan resilience under adverse conditions. |
| `ai-first-engineering` | Engineering operating model for teams where AI agents generate a large share of implementation output. |
| `saas-scaffolder` | Generates complete, production-ready SaaS project boilerplate including auth, billing, API routes, and dashboard. |
| `codebase-onboarding` | Structured onboarding for understanding and navigating unfamiliar codebases quickly. |
| `monorepo-navigator` | Navigation and management patterns for large monorepo codebases. |
| `performance-profiler` | Profiles application performance, identifies bottlenecks, and recommends optimizations. |
| `tech-stack-evaluator` | Technology stack evaluation with TCO analysis, security assessment, and ecosystem health scoring. |
| `experiment-designer` | Plans product experiments, writes testable hypotheses, estimates sample size, and interprets A/B outcomes. |
| `interview-system-designer` | Designs role-specific interview loops, competency assessments, and hiring calibration systems. |
| `git-worktree-manager` | Manages Git worktrees for parallel feature development and branch isolation. |
| `pr-review-expert` | Expert pull request reviewer providing structured, comprehensive code review feedback. |
| `strategic-compact` | Suggests manual context compaction at logical intervals for long multi-phase tasks. |
| `env-secrets-manager` | Manages environment variables and secrets across dev, staging, and production. |
| `incident-commander` | Incident command and management for structured response to production outages. |
| `runbook-generator` | Generates operational runbooks for incident response, deployments, and maintenance. |
| `release-manager` | Manages software release processes, coordinates deployments, and maintains changelogs. |
| `blueprint` | Turns a one-line objective into a step-by-step construction plan for multi-session engineering projects. |

### Architecture & DevOps

| Skill | Description |
|-------|-------------|
| `senior-devops` | Comprehensive DevOps for CI/CD, infrastructure automation, containerization, and cloud platforms (AWS, GCP, Azure). |
| `senior-secops` | SecOps for SAST/DAST scans, CVE remediation, and compliance checks against SOC2, PCI-DSS, HIPAA, and GDPR. |
| `senior-security` | Security engineering for threat modeling, vulnerability analysis, secure architecture, and penetration testing. |
| `senior-architect` | System architecture design, microservices vs monolith evaluation, architecture diagrams, and ADRs. |
| `aws-solution-architect` | AWS architectures for startups using serverless patterns — Lambda, API Gateway, DynamoDB, ECS, Aurora, and cost optimization. |
| `ci-cd-pipeline-builder` | Builds and configures CI/CD pipelines for automated testing, building, and deploying. |
| `database-designer` | Database design for schema creation, normalization, relationship modeling, and performance optimization. |
| `database-schema-designer` | Database schemas with entity relationships, indexing strategies, and data modeling best practices. |
| `database-migrations` | Database migration best practices for schema changes, rollbacks, and zero-downtime deployments. |
| `observability-designer` | Observability systems including metrics, logging, tracing, and alerting for distributed apps. |
| `migration-architect` | Migration strategies for moving legacy systems to modern infrastructure. |
| `rag-architect` | RAG system design including vector stores, chunking strategies, and retrieval pipelines. |

### AI & ML

| Skill | Description |
|-------|-------------|
| `senior-ml-engineer` | ML engineering for productionizing models, MLOps pipelines, and LLM integration with drift monitoring. |
| `senior-computer-vision` | Computer vision for object detection, image segmentation using PyTorch, YOLO, Detectron2, and ONNX/TensorRT. |
| `senior-data-scientist` | Statistical modeling, experiment design, causal inference, and predictive analytics with Python and R. |
| `senior-data-engineer` | Data engineering for scalable pipelines, ETL/ELT using Spark, Airflow, dbt, Kafka, and modern data stack. |
| `senior-prompt-engineer` | Prompt engineering patterns, LLM evaluation frameworks, agent architectures, and structured output design. |
| `cost-aware-llm-pipeline` | Cost optimization for LLM APIs — model routing by task complexity, budget tracking, and prompt caching. |
| `foundation-models-on-device` | Apple FoundationModels framework for on-device LLM in iOS 26+. |
| `prompt-optimizer` | Analyzes raw prompts, identifies gaps, and outputs optimized prompts. |
| `agent-designer` | Multi-agent system architecture design for complex AI workflows. |
| `agent-workflow-designer` | Agent workflow design, task decomposition, and multi-step AI automation pipelines. |
| `agent-harness-construction` | Designs AI agent action spaces, tool definitions, and observation formatting. |
| `agentic-engineering` | Agentic engineer using eval-first execution, decomposition, and cost-aware model routing. |
| `autonomous-loops` | Patterns for autonomous Claude Code loops — from sequential pipelines to multi-agent DAG systems. |
| `continuous-learning` | Automatically extracts reusable patterns from sessions and saves them as skills. |
| `continuous-learning-v2` | Instinct-based learning system that observes sessions via hooks and evolves instincts into skills. |
| `self-improving-agent` | Curates auto-memory into durable project knowledge and reusable skills. |
| `eval-harness` | Formal evaluation framework implementing eval-driven development (EDD). |
| `deep-research` | Multi-source deep research using web search, synthesis, and cited reports. |
| `search-first` | Research-before-coding workflow — searches for existing tools and patterns before writing custom code. |
| `iterative-retrieval` | Progressive context retrieval pattern for solving the subagent context problem. |
| `market-research` | Market research, competitive analysis, and industry intelligence with source attribution. |

### Testing & QA

| Skill | Description |
|-------|-------------|
| `playwright-pro` | Production-grade Playwright testing — generating tests, fixing flaky failures, and migrating from Cypress/Selenium. |
| `senior-qa` | Generates unit, integration, and E2E tests for React/Next.js with coverage analysis. |
| `api-test-suite-builder` | Comprehensive API test suites covering functional, integration, and contract testing. |
| `browserstack` | Cross-browser testing on BrowserStack. |
| `testrail` | Test management sync with TestRail for case tracking and results reporting. |

### Frontend

| Skill | Description |
|-------|-------------|
| `frontend-slides` | Creates animation-rich HTML presentations from scratch or by converting PowerPoint files. |
| `liquid-glass-design` | iOS 26 Liquid Glass design system with blur, reflection, and interactive morphing. |
| `ui-design-system` | Design system toolkit for tokens, component docs, responsive design, and developer handoff. |
| `ux-researcher-designer` | UX research toolkit — persona generation, journey mapping, usability testing, and research synthesis. |
| `android-clean-architecture` | Clean Architecture patterns for Android and Kotlin Multiplatform projects. |
| `swiftui-patterns` | SwiftUI architecture patterns, @Observable state management, view composition, and navigation. |
| `swift-concurrency-6-2` | Swift 6.2 Approachable Concurrency — single-threaded by default with @concurrent. |
| `swift-actor-persistence` | Thread-safe data persistence in Swift using actors with file-backed storage. |
| `swift-protocol-di-testing` | Protocol-based dependency injection for testable Swift code. |
| `compose-multiplatform-patterns` | Compose Multiplatform patterns for KMP — state management, navigation, theming, and platform-specific UI. |

### Backend Languages & Frameworks

| Skill | Description |
|-------|-------------|
| `django-patterns` | Django architecture patterns, DRF, ORM best practices, caching, signals, and middleware. |
| `django-tdd` | Django testing with pytest-django, factory_boy, mocking, and coverage. |
| `django-security` | Django security — authentication, CSRF, SQL injection prevention, and secure deployment. |
| `django-verification` | Verification loop for Django: migrations, linting, tests, security scans, and deployment readiness. |
| `springboot-patterns` | Spring Boot architecture — REST APIs, layered services, data access, caching, and async processing. |
| `springboot-tdd` | Spring Boot TDD with JUnit 5, Mockito, MockMvc, Testcontainers, and JaCoCo. |
| `springboot-security` | Spring Security best practices for authn/authz, CSRF, secrets, and rate limiting. |
| `springboot-verification` | Verification loop for Spring Boot: build, static analysis, tests, and security scans. |
| `golang-patterns` | Idiomatic Go patterns, best practices, and conventions. |
| `golang-testing` | Go testing — table-driven tests, subtests, benchmarks, fuzzing, and coverage. |
| `python-patterns` | Pythonic idioms, PEP 8, type hints, and best practices. |
| `python-testing` | Python testing with pytest, TDD, fixtures, mocking, and parametrization. |
| `postgres-patterns` | PostgreSQL query optimization, schema design, indexing, and security. |
| `jpa-patterns` | JPA/Hibernate patterns for Spring Boot — entities, relationships, queries, transactions, and pooling. |
| `java-coding-standards` | Java coding standards for Spring Boot — naming, immutability, Optional, streams, and exceptions. |
| `kotlin-patterns` | Idiomatic Kotlin with coroutines, null safety, and DSL builders. |
| `kotlin-testing` | Kotlin testing with Kotest, MockK, coroutine testing, and property-based testing. |
| `kotlin-ktor-patterns` | Ktor server — routing DSL, plugins, authentication, Koin DI, and WebSockets. |
| `kotlin-coroutines-flows` | Kotlin Coroutines and Flow — structured concurrency, Flow operators, StateFlow, and testing. |
| `kotlin-exposed-patterns` | JetBrains Exposed ORM — DSL queries, DAO pattern, HikariCP, and Flyway migrations. |
| `cpp-coding-standards` | C++ coding standards based on the C++ Core Guidelines. |
| `cpp-testing` | C++ testing with GoogleTest/CTest, coverage, and sanitizers. |
| `perl-patterns` | Modern Perl 5.36+ idioms and best practices. |
| `perl-testing` | Perl testing with Test2::V0, Test::More, prove, and Devel::Cover. |
| `perl-security` | Perl security — taint mode, input validation, parameterized queries, and web security. |
| `clickhouse-io` | ClickHouse database patterns and query optimization for analytical workloads. |

### Product Management

| Skill | Description |
|-------|-------------|
| `prd` | Product Requirements Document generator. |
| `product-manager-toolkit` | Comprehensive toolkit for product managers — frameworks, templates, and decision-making tools. |
| `product-strategist` | Product strategy for vision setting, market positioning, and product-market fit. |
| `product-analytics` | Product analytics for instrumentation, funnel analysis, and retention metrics. |
| `product-discovery` | Product discovery — user research, problem validation, and opportunity sizing. |
| `agile-product-owner` | Agile product ownership — backlog management, user stories, sprint planning, and velocity tracking. |
| `roadmap-communicator` | Roadmap narratives, release notes, and stakeholder updates. |
| `okr` | OKR planning and tracking for goal-setting and alignment. |
| `rice` | RICE prioritization framework for feature and initiative scoring. |
| `sprint-plan` | Sprint planning — backlog organization, capacity estimation, and sprint goals. |
| `sprint-health` | Sprint health assessment — velocity, blockers, and team performance. |
| `project-health` | Project health dashboard — milestones, risks, and delivery status. |
| `persona` | User persona creation from research-backed customer profiles. |
| `user-story` | User story writing with acceptance criteria. |

### Project Management

| Skill | Description |
|-------|-------------|
| `senior-pm` | Senior PM for enterprise software using EMV analysis, Monte Carlo simulation, and WSJF prioritization. |
| `scrum-master` | Agile team analysis and coaching with Monte Carlo sprint forecasting and health scoring. |
| `jira-expert` | Jira expert — project setup, JQL queries, workflows, custom fields, automation, and reporting. |
| `confluence-expert` | Confluence expert — spaces, knowledge bases, documentation, and page templates. |
| `atlassian-admin` | Atlassian admin for Jira, Confluence, Bitbucket — users, permissions, security, and integrations. |
| `atlassian-templates` | Creates Jira and Confluence templates, blueprints, and custom layouts. |
| `changelog-generator` | Generates formatted changelogs from git history and PR descriptions. |
| `postmortem` | Structured incident and project postmortem facilitation. |

### Marketing

| Skill | Description |
|-------|-------------|
| `content-strategy` | Content strategy, topic clusters, and content calendars. |
| `content-production` | Full content production — topic to published-ready blog post or article. |
| `content-engine` | Platform-native content systems for X, LinkedIn, TikTok, YouTube, and newsletters. |
| `content-humanizer` | Makes AI-generated content sound human — removes clichés, adds personality and brand voice. |
| `copywriting` | Marketing copy for homepage, landing pages, pricing, and feature pages. |
| `copy-editing` | Systematic editing of marketing copy for clarity, persuasion, and brand consistency. |
| `article-writing` | Articles, guides, blog posts, and long-form content in a distinctive voice. |
| `social-content` | Social media content for LinkedIn, Twitter/X, Instagram, TikTok, and Facebook. |
| `social-media-manager` | Social media strategy, content calendars, community engagement, and growth. |
| `social-media-analyzer` | Social media campaign performance analysis and benchmarking. |
| `x-twitter-growth` | X/Twitter growth — audience building, viral content, engagement analysis, and posting strategy. |
| `seo-audit` | SEO audit — technical SEO, on-page optimization, meta tags, and health checks. |
| `ai-seo` | Optimize content for AI search engines — ChatGPT, Perplexity, Google AI Overviews, Claude, Gemini. |
| `schema-markup` | Structured data (schema.org/JSON-LD) for rich results and AI search visibility. |
| `site-architecture` | Website structure, URL hierarchy, navigation design, and internal linking for SEO. |
| `programmatic-seo` | SEO-driven pages at scale using templates and data for directories and comparison pages. |
| `email-sequence` | Email sequences, drip campaigns, and lifecycle email programs. |
| `cold-email` | B2B cold outreach email sequences for prospecting. |
| `paid-ads` | Paid advertising on Google Ads, Meta, LinkedIn, and Twitter/X. |
| `ad-creative` | Ad creative copy — headlines, body copy, and creative variations. |
| `ab-test-setup` | A/B test design with variant copy, hypothesis design, and statistical significance. |
| `analytics-tracking` | Analytics tracking — GA4, Google Tag Manager, event taxonomy, and conversion tracking. |
| `campaign-analytics` | Campaign performance analysis with multi-touch attribution and ROI calculation. |
| `landing-page-generator` | High-converting landing pages as Next.js/React TSX components with Tailwind CSS. |
| `form-cro` | Form optimization to improve completion rates. |
| `page-cro` | Marketing page optimization for conversion rates. |
| `signup-flow-cro` | Signup and registration flow optimization. |
| `onboarding-cro` | Post-signup onboarding and activation optimization. |
| `popup-cro` | Popup and modal optimization for lead capture. |
| `paywall-upgrade-cro` | In-app paywall and upsell optimization for freemium conversion. |
| `churn-prevention` | Churn reduction — cancel flows, save offers, exit surveys, and dunning sequences. |
| `app-store-optimization` | ASO for iOS and Android — keyword research, metadata optimization, and ranking analysis. |
| `pricing-strategy` | SaaS pricing design — tier structure, value metrics, and pricing pages. |
| `referral-program` | Referral and affiliate program design, incentives, and optimization. |
| `free-tool-strategy` | Free marketing tools (calculators, generators) for lead generation and SEO. |
| `launch-strategy` | Product launch planning — phased launches, channel strategy, and momentum. |
| `marketing-demand-acquisition` | Demand acquisition strategy for qualified pipeline and revenue growth. |
| `marketing-ops` | Marketing operations — tech stack, automation, attribution, and campaign infrastructure. |
| `marketing-psychology` | Behavioral psychology and cognitive bias applied to marketing and conversion optimization. |
| `marketing-strategy-pmm` | Product marketing — positioning, messaging, competitive differentiation, and GTM planning. |
| `brand-guidelines` | Brand guidelines for colors, typography, logo usage, voice, and visual identity. |
| `competitor-alternatives` | Competitor comparison and alternative pages for SEO and sales enablement. |
| `video-editing` | AI-assisted video editing with FFmpeg, Remotion, ElevenLabs, and fal.ai. |
| `crosspost` | Multi-platform content distribution across X, LinkedIn, Threads, and Bluesky. |

### Sales & Revenue

| Skill | Description |
|-------|-------------|
| `revenue-operations` | Sales pipeline health, revenue forecasting, and go-to-market efficiency metrics. |
| `sales-engineer` | RFP/RFI analysis, competitive feature matrices, and POC planning for pre-sales. |
| `contract-and-proposal-writer` | Contracts, proposals, SOWs, and sales collateral for B2B deals. |
| `customer-success-manager` | Customer health monitoring, churn prediction, and expansion opportunity identification. |
| `investor-outreach` | Cold emails, warm intros, and investor communications for fundraising. |
| `investor-materials` | Pitch decks, one-pagers, investor memos, and financial models. |
| `hard-call` | Frameworks for difficult conversations, delivering hard news, and conflict resolution. |

### Finance

| Skill | Description |
|-------|-------------|
| `financial-analyst` | Financial ratio analysis, DCF valuation, budget variance, and rolling forecasts. |
| `saas-metrics-coach` | SaaS financial health — ARR, MRR, churn, LTV, CAC, NRR coaching. |

### C-Level Advisory

| Skill | Description |
|-------|-------------|
| `ceo-advisor` | Executive leadership guidance for strategic decisions and organizational development. |
| `cto-advisor` | Technical leadership for architecture decisions, tech debt, and technology strategy. |
| `cfo-advisor` | Financial leadership — modeling, unit economics, fundraising, and cash management. |
| `ciso-advisor` | Security leadership — risk quantification, compliance roadmap, and board-level reporting. |
| `cmo-advisor` | Marketing leadership — brand positioning, growth models, and budget allocation. |
| `coo-advisor` | Operations leadership — process design, OKR execution, and scaling playbooks. |
| `cpo-advisor` | Product leadership — vision, portfolio strategy, and product org design. |
| `cro-advisor` | Revenue leadership — forecasting, sales model design, pricing, and NRR. |
| `chro-advisor` | People leadership — hiring strategy, compensation, org structure, and retention. |
| `chief-of-staff` | C-suite orchestration — routes questions to the right advisor and synthesizes outputs. |
| `founder-coach` | Founder development — delegation, energy management, calendar audits, and burnout prevention. |
| `executive-mentor` | Adversarial thinking partner — stress-tests plans and prepares for hard decisions. |
| `board-deck-builder` | Board and investor update decks pulling perspectives from all C-suite roles. |
| `board-meeting` | Structured 6-phase deliberation across C-suite roles for strategic decisions. |
| `board-prep` | Board meeting preparation — materials, talking points, and anticipated questions. |
| `company-os` | Operating system selection (EOS, Scaling Up, OKR-native) with accountability and meeting pulse. |
| `culture-architect` | Company culture as operational behavior — values workshops, health assessment, and rituals. |
| `decision-logger` | Two-layer memory for board meeting decisions — raw transcripts and approved decisions. |
| `internal-narrative` | One coherent company story across employees, investors, customers, and candidates. |
| `intl-expansion` | International expansion — market selection, entry modes, localization, and regulatory compliance. |
| `ma-playbook` | M&A strategy — due diligence, valuation, integration, and deal structure. |
| `org-health-diagnostic` | Organizational health check scoring 8 dimensions with traffic-light scale. |
| `competitive-intel` | Systematic competitor tracking and competitive intelligence. |
| `scenario-war-room` | Cross-functional what-if analysis for strategic scenario planning. |
| `strategic-alignment` | Cascades strategy from vision to team-level execution with alignment checks. |
| `change-management` | Framework for rolling out organizational changes with adoption tracking. |
| `competitive-teardown` | Competitor product teardown — pricing, features, UX, and positioning analysis. |

### Compliance & Regulatory

| Skill | Description |
|-------|-------------|
| `gdpr-dsgvo-expert` | GDPR and German DSGVO compliance — data protection, privacy assessments, and DPIAs. |
| `information-security-manager-iso27001` | ISO 27001 ISMS implementation, risk assessment, and certification preparation. |
| `isms-audit-expert` | Information Security Management System audit expertise. |
| `qms-audit-expert` | ISO 13485 internal audit for medical device quality management systems. |
| `quality-manager-qms-iso13485` | ISO 13485 Quality Management System implementation and maintenance. |
| `quality-manager-qmr` | Senior Quality Manager and Management Representative for quality system oversight. |
| `quality-documentation-manager` | Document control system for regulatory-compliant quality documentation. |
| `quality-nonconformance` | Nonconformance management and CAPA tracking for quality systems. |
| `regulatory-affairs-head` | Senior Regulatory Affairs for medical device submissions and regulatory strategy. |
| `risk-management-specialist` | Medical device risk management per ISO 14971. |
| `fda-consultant-specialist` | FDA regulatory consulting for medical device submissions and compliance. |
| `mdr-745-specialist` | EU MDR 2017/745 compliance for medical device market access. |
| `capa-officer` | CAPA (Corrective and Preventive Action) system management. |

### Supply Chain & Logistics

| Skill | Description |
|-------|-------------|
| `energy-procurement` | Energy procurement strategy and contract negotiation. |
| `carrier-relationship-management` | Carrier relationship management and freight optimization. |
| `logistics-exception-management` | Logistics exception handling and resolution workflows. |
| `production-scheduling` | Production scheduling optimization and capacity planning. |
| `inventory-demand-planning` | Inventory and demand planning for supply chain optimization. |
| `returns-reverse-logistics` | Returns processing and reverse logistics management. |
| `customs-trade-compliance` | Customs and international trade compliance management. |

### Integrations & MCP

| Skill | Description |
|-------|-------------|
| `mcp-server-builder` | Builds MCP (Model Context Protocol) servers for extending Claude Code. |
| `stripe-integration-expert` | Stripe integration for payments, subscriptions, and billing. |
| `google-workspace-cli` | Google Workspace administration via CLI. |
| `ms365-tenant-manager` | Microsoft 365 tenant administration. |
| `exa-search` | Neural search via Exa MCP for semantic web search. |
| `fal-ai-media` | Media generation using fal.ai — images, video, and audio. |
| `videodb` | Video understanding, search, and action using VideoDB. |
| `nutrient-document-processing` | Document processing, conversion, and OCR. |
| `x-api` | X/Twitter API integration. |
| `claude-api` | Anthropic Claude API patterns and SDK usage. |

### Meta & Utilities

| Skill | Description |
|-------|-------------|
| `model-picker` | Suggests the most cost-effective Claude model (Opus/Sonnet/Haiku) for your task. |
| `skill-stocktake` | Audits your installed Claude Code skills. |
| `skill-tester` | Tests skills for correctness and completeness. |
| `skill-security-auditor` | Security audit for skill configurations and vulnerabilities. |
| `configure-ecc` | Interactive installer for Claude Code configuration. |
| `remember` | Explicitly saves important information to Claude Code memory. |
| `sample-skill` | Sample text processor demonstrating skill structure. |

---

## License

MIT
