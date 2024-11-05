1. Project Info

Project Name: PohlmanProtean.se
Description: A Next.js, TypeScript, and Tailwind CSS-based web application with an API.
Technology Stack: Next.js, TypeScript, Tailwind CSS, Docker, Google Cloud Run.
Goal: Outline the purpose and features of the project.

2. Project Setup

Requirements:

Node.js and npm
Docker (for local testing with Docker)
Google Cloud SDK (for Google Cloud integrations)
Installation:

```bash
git clone git@github.com:Ridvan-bot/website.git
cd website/pohlmanprotean.se
npm install
```
Environment Variables:

DEV_GCP_SA_KEY
EMAIL_APP_PASS
EMAIL_TO
EMAIL_USER
GCP_SA_KEY
MAIN_GCP_SA_KEY

Development Commands:

```bash

npm run dev    # Start development server
npm run build  # Build for production
npm run start  # Start production server

```

3. Deployment

Deployment Branches:

main: Automatically deploys to the production environment.
dev: Automatically deploys to the development environment.
GitHub Actions Workflow:

Location: .github/workflows/deploy.yml
Overview of each job step:
Build: Builds Docker image and pushes to Google Container Registry.
Deploy: Deploys image to Google Cloud Run.
Environment Variables:
MAIN_GCP_SA_KEY and DEV_GCP_SA_KEY secrets for Google Cloud access.

Manual Deployment:
Trigger github action by manually running it via github.com GUI.


4. Versioning and Changelog

Versioning:

This project uses [Semantic Versioning](https://semver.org/) with standard-version for automated version increments.
Generating a Release:

Run npm run release to update CHANGELOG.md, increment the version, and commit the changes.
Automated Changelog:

standard-version automatically generates release notes from commit messages.
Follow [Conventional Commits](https://www.conventionalcommits.org/) to keep the changelog consistent.
5. API Documentation

Base URL:

Development: <dev_url>/api
Production: <prod_url>/api
Endpoints:

6. Project Structure

apps/: Next.js pages (including API routes).
components/: Shared UI components.
styles/: Tailwind CSS styles.
Dockerfile: Docker configuration for building and deploying.
CHANGELOG.md: Project changelog (auto-updated with each release).
.github/workflows/: GitHub Actions workflows.

8. Contributing
Contact us via contact us form on the website.

Branching Strategy:
Work on feature/your-feature-name branches and create PRs for dev.
Code Style:
Use the TypeScript and ESLint rules defined in the project.
Creating Pull Requests:
Briefly explain the PR process.
Ensure PR titles follow the Conventional Commits format.

9. Google Cloud Run
Make sure you setup a project in Google Cloud Run before you try to commit code to the repo. 
Once you commit code, you will have to set some permissions on the service account. 
Information regarding that is in the readme.md file.

