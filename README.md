# Secure AWS Static Website CI/CD and Cloud Security Architecture

## Executive Summary

This repository documents a hands-on cloud security and DevSecOps project demonstrating how to design, implement and validate a secure AWS-hosted static website architecture.

The project is packaged as a recruiter-facing portfolio artefact. It shows practical capability across cloud architecture, infrastructure security, DNS, TLS, CI/CD automation, access control, monitoring and operational troubleshooting.

**Professional positioning:** Strong infrastructure/security engineer transitioning into cloud security architecture.

---

## What This Project Demonstrates

- Secure cloud architecture design using managed AWS services.
- End-to-end developer workflow using **VS Code + GitHub Desktop + GitHub**.
- Private S3 origin protected by CloudFront Origin Access Control.
- S3 Block Public Access enforced after validating delivery through CloudFront.
- HTTPS delivery using AWS Certificate Manager.
- DNS management using Route 53 with alias records pointing to CloudFront.
- Automated deployment pipeline from GitHub to S3 using AWS CodePipeline.
- Operational validation through browser testing, pipeline trigger testing, object timestamp checks and CloudFront cache troubleshooting.
- Monitoring review using CloudFront/WAF-style request visibility and usage reports.

---

## Architecture

![Secure AWS Static Website Architecture](diagrams/aws-secure-static-website-architecture.svg)

### High-Level Flow

1. Code is developed locally using **Visual Studio Code**.
2. **GitHub Desktop** is used to clone the repository, stage changes, commit updates and push to GitHub.
3. GitHub acts as the source repository and CI/CD trigger.
4. AWS CodePipeline detects repository changes and deploys website files to Amazon S3.
5. Amazon S3 stores the website files as a private origin.
6. Amazon CloudFront serves content securely over HTTPS.
7. AWS Certificate Manager provides TLS certificate management.
8. Amazon Route 53 routes the custom domain to CloudFront.
9. Origin Access Control ensures users cannot directly access the S3 bucket.

---

## Developer Workflow: GitHub Desktop Integration

This project includes a full local-to-cloud development workflow:

1. Repository cloned to the local machine using GitHub Desktop.
2. Website code edited locally using Visual Studio Code.
3. GitHub Desktop used to review, stage and commit changes.
4. Changes pushed from GitHub Desktop to GitHub.
5. AWS CodePipeline automatically pulls the latest commit and deploys to S3.
6. Deployment validated through S3 object timestamps, CloudFront behaviour and browser testing.

### Why this matters

This demonstrates more than cloud console configuration. It shows a practical DevSecOps workflow with:

- Version-controlled changes.
- Traceable commits.
- Repeatable deployments.
- Reduced manual deployment risk.
- A clear bridge between developer tooling and secure cloud delivery.

Screenshots for this workflow are included in [`screenshots/github-desktop`](screenshots/github-desktop/).

---

## Security Controls Implemented

| Control Area | Implementation | Security Value |
|---|---|---|
| Least privilege access | CloudFront Origin Access Control to S3 | Prevents direct public access to origin storage |
| Public exposure reduction | S3 Block Public Access enabled | Reduces attack surface |
| TLS encryption | ACM certificate attached to CloudFront | Enforces HTTPS for users |
| Secure DNS routing | Route 53 alias records to CloudFront | Managed routing to secure edge layer |
| Deployment governance | GitHub Desktop + GitHub + CodePipeline | Repeatable, auditable changes |
| Edge security | CloudFront with WAF capability | Enables request inspection and filtering patterns |
| Operational validation | Pipeline, browser, cache and object timestamp checks | Confirms real-world deployment behaviour |

---

## Evidence and Screenshots

Key screenshots are available in the [`screenshots`](screenshots/) folder. The full original lab walkthrough is included under [`evidence/original-lab-walkthrough.pdf`](evidence/original-lab-walkthrough.pdf).

Key evidence areas:

- Local development and GitHub Desktop workflow.
- GitHub repository change and commit validation.
- CodePipeline trigger and successful deployment.
- S3 object deployment confirmation.
- CloudFront delivery and cache behaviour.
- S3 public access restriction using CloudFront OAC.
- Monitoring, request visibility and usage reporting.

---

## GCP Transferable Mapping

Although this project was implemented on AWS, the architectural patterns are directly transferable to Google Cloud Platform.

| AWS Service / Pattern | GCP Equivalent | Transferable Concept |
|---|---|---|
| Amazon S3 | Cloud Storage | Static assets and object storage |
| CloudFront | Cloud CDN / External HTTP(S) Load Balancer | Secure edge delivery and caching |
| Origin Access Control | IAM, signed URLs, backend bucket controls | Restricted origin access |
| Route 53 | Cloud DNS | Managed DNS routing |
| AWS Certificate Manager | Google-managed SSL certificates | TLS certificate management |
| CodePipeline | Cloud Build / Cloud Deploy | CI/CD automation |
| AWS WAF | Cloud Armor | Edge filtering and request protection |
| GitHub Desktop + GitHub | Cloud Source Repositories/GitHub integration | Developer workflow and source-controlled releases |

---

## Recruiter Summary

This project demonstrates practical cloud security architecture capability beyond theory. It combines enterprise infrastructure thinking with modern cloud-native implementation: secure storage, edge delivery, TLS, DNS, CI/CD automation, least privilege, source-controlled change management and operational validation.
