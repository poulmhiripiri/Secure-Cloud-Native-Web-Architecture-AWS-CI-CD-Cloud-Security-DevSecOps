# Technical Write-Up

## Objective

Build a secure, automated and scalable static website hosting platform on AWS while demonstrating security-by-design principles.

## Implemented Services

- GitHub and GitHub Desktop for source control.
- AWS CodePipeline for automated deployment.
- Amazon S3 for private static content storage.
- Amazon CloudFront for CDN delivery and HTTPS enforcement.
- AWS Certificate Manager for TLS certificates.
- Amazon Route 53 for DNS hosting and alias routing.
- CloudFront Origin Access Control to restrict S3 access.
- Monitoring and usage reports for operational visibility.

## Security Design Decisions

### Private Origin

The S3 bucket was ultimately configured with Block Public Access enabled. This means the bucket is not the public entry point.

### Controlled Edge Access

CloudFront acts as the public access layer. Origin Access Control permits only the configured CloudFront distribution to retrieve objects from S3.

### HTTPS and Trust

The public domain is protected by a certificate issued through AWS Certificate Manager and attached to the CloudFront distribution.

### Automated Deployment

GitHub changes trigger CodePipeline, which deploys updated content to S3. This supports controlled, repeatable deployments and reduces manual configuration drift.

### Developer Workflow with GitHub Desktop

The project used GitHub Desktop as the bridge between local development and cloud deployment. The repository was cloned locally, edited in Visual Studio Code, committed through GitHub Desktop and pushed to GitHub. This GitHub update then acted as the trigger for AWS CodePipeline.

This is important from a DevSecOps perspective because it demonstrates controlled source management, traceable changes and repeatable deployments rather than ad-hoc manual uploads.
