# ScrumForge Project Charter

## 1. Project Overview

**Project Name:**  
ScrumForge (Developer Codename)

**Background & Purpose:**  
ScrumForge is designed to streamline and enhance agile/scrum practices for corporates by integrating with popular scrum tools such as Jira and Bitbucket. The platform will:
- Analyze team performance and dynamics.
- Provide actionable improvement plans.
- Auto-generate subtasks, bug reports, and story point estimates when creating new epics or stories.
- Generate near–perfect test plans based on code analysis, ensuring full test coverage.

The ultimate goal is to provide a robust, scalable layer that enhances existing scrum tools and supports agile methodologies with advanced features powered by automation and AI.

---

## 2. Objectives and Goals

**Primary Objectives:**
- **Efficiency Analysis & Improvement:**  
  - Collect and normalize data from external sources (e.g., Jira, Bitbucket).
  - Provide insights, efficiency metrics, and improvement recommendations.
  
- **Automated Task & Test Plan Generation:**  
  - Generate a detailed breakdown of new stories/epics into subtasks, bugs, and story point estimates.
  - Produce a test plan with near 99% coverage using code analysis and ML-driven techniques.

**Long-Term Goals:**
- Develop a microservices-based architecture that scales seamlessly.
- Provide a developer-friendly, type-safe environment using modern tools.
- Ensure rapid deployment and iterative development through an integrated CI/CD pipeline.
- Enable ease of deployment on the cloud with minimal operational overhead, starting with GCP and potentially expanding support as requirements evolve.

---

## 3. Scope

**In-Scope:**
- **Frontend Development:**  
  - Build microfrontends using Nuekit, esbuild, and lightningcss.
  - Configure with Google’s ESLint rules and Zed as the preferred editor.
  
- **Backend Development:**  
  - Develop microservices using Encore.ts, leveraging its Rust-powered runtime for high performance and scalability.
  
- **CI/CD Setup:**  
  - Use GitHub as the central repository.
  - Implement GitHub Actions to support a tiered deployment strategy with distinct Dev (ephemeral environments triggered by feature branches) and Production tiers (release automation on master branch pushes).
  - Include unit, integration testing, and automated release notes generation (using a GPT-4o mini model or custom script).
  
- **Cloud Deployment:**  
  - Containerize microservices using Docker.
  - Deploy to Google Cloud Platform (GCP) using Cloud Run.
  - Utilize Google Cloud Storage (GCS) for storing localized ML models and other assets.
  - Configure custom domain mapping and remote configuration services (initially using Cloud Functions, with potential future expansion).

**Out-of-Scope:**
- Integration with additional scrum tools beyond Jira and Bitbucket (at initial release).
- A fully self-hosted alternative to GCP/AWS for production-grade deployments beyond our defined tiered setup.
- Deep integrations for advanced enterprise-level services until further requirements are defined.

---

## 4. Technical Stack

**Frontend:**
- **Framework:** Nuekit for microfrontends.
- **Build & Styling:** esbuild and lightningcss.
- **Standards:** Google's ESLint rules integrated.
- **Editor:** Zed.

**Backend:**
- **Framework:** Encore.ts for microservices.
- **Architecture:** Microservices segregated into Integration, Analytics, Story/Task Generation, and Test Plan Generation services.
  
**CI/CD & Deployment:**
- **Source Control & Pipelines:** GitHub with GitHub Actions.
- **Containerization:** Docker.
- **Cloud Provider:** Google Cloud Platform (GCP) using Cloud Run.
- **Model & Asset Storage:** Google Cloud Storage (GCS).

**Additional Tools:**
- Observability tools (e.g., Google Cloud Monitoring/Logging).
- Secrets management (Google Secret Manager).
- Automated release note generation using a lightweight ML script/GPT-4o mini model.
- Remote configuration via Cloud Functions, with future consideration for a DB + cache solution.

---

## 5. Stakeholders

- **Project Sponsor:**  
  The development team and corporate leadership looking to optimize agile processes and efficiency.
- **Development Team:**  
  A small group (1–2 developers initially) building and maintaining the platform.
- **End Users:**  
  Agile teams within corporates utilizing scrum tools (e.g., Jira, Bitbucket) and benefiting from enhanced insights and automation.
- **Operations & DevOps:**  
  Stakeholders responsible for maintaining the CI/CD pipelines, cloud deployments, and ensuring overall scalability and reliability.

---

## 6. Roles and Responsibilities

- **Project Manager/Lead Developer:**  
  Oversees technical direction, ensures timely deliverables, and coordinates between development and operations.
- **Developers:**  
  Implement microservices and frontend modules, write tests, and ensure CI/CD pipelines function as expected.
- **DevOps/Operations:**  
  Manage GitHub Actions workflows, container builds, cloud deployments, and monitor performance.
- **ML/Automation Engineer:**  
  Develop and maintain the ML model/script for generating release notes from commit messages.

---

## 7. Timeline & Milestones

1. **Phase 1 – Planning & Initial Setup (Month 1):**
   - Finalize project charter and technical stack.
   - Set up repository, GitHub Actions workflows, and basic Dev environment.
   - Scaffold initial microservices using Encore.ts.
  
2. **Phase 2 – Development & Integration (Month 2–3):**
   - Develop core microservices (Integration, Analytics, Task/Story Generation, Test Plan Generation).
   - Build frontend microservices using Nuekit.
   - Integrate CI/CD workflows with automated testing and release process.
  
3. **Phase 3 – Deployment & Testing (Month 4):**
   - Containerize services and deploy initial version on GCP using Cloud Run.
   - Implement domain mapping, observability, and secure secrets management.
   - Validate process with user feedback and iterative improvements.
  
4. **Phase 4 – Refinement & Scaling (Month 5+):**
   - Polish features, add further integrations if needed.
   - Scale microservices based on load and performance insights.
   - Enhance remote configuration solutions based on usage patterns.

---

## 8. Risks and Mitigation Strategies

- **Risk:** CI/CD Pipeline Complexity  
  - *Mitigation:* Start with a minimal viable pipeline; iterate incrementally; automated ephemeral Dev environments reduce long-term overhead.
  
- **Risk:** Cloud Deployment Issues (e.g., misconfiguration in Cloud Run)  
  - *Mitigation:* Use detailed documentation, regular testing on non-prod branches, and gradual rollouts.
  
- **Risk:** Performance Bottlenecks in Microservices  
  - *Mitigation:* Utilize Encore.ts for its Rust-powered performance benefits; monitor with GCP’s observability tools and fine-tune as needed.
  
- **Risk:** ML Model for Release Notes Producing Inaccurate Summaries  
  - *Mitigation:* Maintain fallback scripts and manual review options until confidence in automation is achieved.

---

## 9. Budget & Resources

- **Cloud Costs:**  
  - GCP usage via Cloud Run, Storage, and associated management tools.
  
- **Tooling & Licenses:**  
  - Open-source frameworks are prioritized to keep costs low. Any paid integrations (e.g., advanced monitoring or domain registration) will be evaluated based on budget constraints.
  
- **Human Resources:**  
  - Initially a 1–2 developer team, with potential outsourcing or additional hires as the project scales.

---

## 10. Approval

**Prepared by:**  
Mihir Srivastava, Lead Developer
  
**Approved by:**  
Me :P
  
**Date:**  
2025-04-12
