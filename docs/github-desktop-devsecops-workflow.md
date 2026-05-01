# GitHub Desktop DevSecOps Workflow

## Purpose

This section documents the local development workflow used to manage website code changes before automated deployment into AWS.

## Workflow

1. Create or clone the project repository locally using GitHub Desktop.
2. Open the local repository folder in Visual Studio Code.
3. Make controlled updates to the website source files.
4. Use GitHub Desktop to review changed files before commit.
5. Commit with a meaningful change description.
6. Push the commit to GitHub.
7. AWS CodePipeline detects the repository update.
8. CodePipeline deploys the latest version into the S3 website bucket.
9. Confirm deployment through S3 object timestamps and browser testing.
10. Validate CloudFront behaviour and troubleshoot caching where required.

## Security and Operational Value

- Provides change traceability through commit history.
- Reduces the risk of unmanaged manual file uploads.
- Supports repeatable deployments.
- Connects developer workflow with cloud deployment automation.
- Demonstrates DevSecOps thinking by combining source control, automation and cloud security controls.

## Evidence

Supporting screenshots are stored in:

```text
screenshots/github-desktop/
```
