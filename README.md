# Partner SE Technical Exercise Starter Repo

This repository contains a small Flask + Postgres todo application intended for use as a Partner SE technical exercise.

## Scenario

A customer has a small Python application that runs locally with Docker Compose. It works, but the application container and dependency setup are not aligned with their supply chain and container hardening goals.

The exercise for the candidate is to improve this application by:

- migrating the application container to Chainguard Containers
- configuring Python dependency installation to use Chainguard Libraries only
- preserving a simple local developer workflow with Docker Compose
- making practical, high-impact improvements without over-engineering the solution

## Timebox

- Expected: 90 minutes
- Max: 2 hours

## Starter repo notes

This starter intentionally includes several issues for the candidate to evaluate and improve. Examples include container image choice, build structure, dependency installation, runtime posture, and local orchestration behavior.

## Run locally

```bash
docker compose up --build
```

Then open <http://localhost:8000>.

## ⚠️ Chainguard Libraries Access

**Configuring Python dependency installation to use Chainguard Libraries is a required part of this exercise.**

If you have not been provided with a Chainguard Libraries token and identity ID, **please request one before starting**. You will need these credentials to complete the Libraries portion of the exercise. Do not submit without attempting this step — if access cannot be arranged, document what you would have done and why.

## Candidate deliverables

Candidates should submit a link to their forked repository containing:

1. Updated code and configuration
2. A write-up **committed to the repository** (Markdown preferred) describing:
   - what they changed
   - why they changed it
   - what risks or issues were reduced
   - tradeoffs they made
   - what they would do next in a real customer engagement
3. A brief note on AI tool usage — specifically: which tools you used, where in the exercise you used them, and how you distinguished AI-suggested changes from your own judgment. There is no penalty for using AI; transparency about how you used it is what matters.

## Interviewer notes

A strong solution will usually:

- use appropriate Chainguard Python image variants
- separate build and runtime concerns sensibly
- remove unnecessary packages and dependencies
- avoid running as root
- keep `docker compose up --build` working
- clearly explain prioritization and tradeoffs

## Chainguard Migration Summary

### Objective
Migrate the existing Python Flask and PostgreSQL application to Chainguard Images and Libraries while maintaining application functionality and reducing the software supply chain attack surface.

### Technical Changes
- Replaced the original Python and PostgreSQL base images with Chainguard Images.
- Implemented a multi-stage Dockerfile to separate build-time dependencies from runtime requirements.
- Configured Chainguard Libraries using Docker build-time secrets.
- Removed unnecessary runtime tools, including curl, Vim and Netcat.
- Configured the web application to run as a non-root user.
- Resolved PostgreSQL driver compatibility and native library dependencies.
- Updated Gunicorn to address identified vulnerabilities.
- Implemented database healthchecks and preserved the original database volume for rollback.

### Key Technical Challenges and Resolutions

Initial Application Troubleshooting

The original Flask application failed to start because of a mismatch between the PostgreSQL driver requested by SQLAlchemy and the driver installed through the application's Python dependencies. I reviewed the container logs and explicitly configured the connection to use psycopg2. This established a functional baseline before beginning the Chainguard migration.

Python Dependency Compatibility

The originally pinned psycopg2-binary version 2.9.9 was unavailable under the new build configuration. I updated the dependency to version 2.9.13 to minimize compatibility changes while remaining within the same release series.

Build-Time and Runtime Dependencies

The updated PostgreSQL driver required native compilation, which introduced additional build-time dependencies, including GCC and PostgreSQL development packages. After successfully building the image, runtime testing identified a missing PostgreSQL client library (libpq.so.5). I addressed these requirements through the multi-stage Dockerfile while keeping unnecessary development tools out of the runtime image.

PostgreSQL Migration

The migration introduced a PostgreSQL major-version change. Rather than risk compatibility issues with the existing database files, I configured a separate persistent volume and retained the original volume for potential rollback. A database health check was also introduced to ensure PostgreSQL was ready before starting the web application.

### Security and Performance Results

| Metric | Before | After | Reduction |
|---|---:|---:|---:|
| Combined image size | 1,005 MB | 745 MB | 25.9% |
| Total vulnerability findings | 245 | 33 | 86.5% |
| Critical findings | 4 | 0 | 100% |
| High-severity findings | 46 | 17 | 63.0% |
| Medium-severity findings | 53 | 11 | 79.2% |

Results were collected using Docker Scout and Docker image-size reporting.

### Application Validation
Successfully validated application availability, task creation, completion, deletion, database connectivity, health endpoint functionality and non-root execution of the web application.

### Build Requirements
Docker Desktop or Docker Engine with Compose and valid Chainguard Libraries credentials are required. Configure the CG_PIP_CONFIG environment variable with the authenticated Chainguard Python package index configuration before running docker compose up --build. The configuration is passed to the builder as a Docker secret. Actual credentials must not be committed to the repository.

### Risks and Trade-offs
- Public Chainguard image availability required Python and PostgreSQL major-version changes.
- A new PostgreSQL database volume was initialized rather than migrating existing records.
- Sixteen high-severity findings were associated with a PostgreSQL-related package for which the scanner's recommended patched version was unavailable in the configured repository.
- One additional high-severity finding associated with Setuptools requires further investigation.
- The use of latest image tags requires ongoing compatibility testing and vulnerability scanning.
- Vulnerability results are point-in-time observations and reflect multiple changes, including version upgrades.

### Recommended Next Steps
In a customer engagement, I would recommend version-specific image access, automated image rebuilding and scanning through CI/CD, dependency provenance verification, production data migration planning and a phased rollout with rollback procedures.

### AI Usage Disclosure
During the technical assessment, I leveraged ChatGPT as a supplemental technical resource to support my migration to Chainguard Images and Libraries.

The primary areas of AI assistance included:
- Python troubleshooting: Interpreting application errors, identifying dependency mismatches, evaluating compatible package versions, and resolving build-time and runtime library requirements.
- Multi-stage build and Dockerfile: AI recommended a multi-stage build and assisted with rewriting the Dockerfile to separate build-time dependencies from runtime requirements.
- Docker Compose: AI assisted with rewriting the configuration to support Chainguard PostgreSQL, database health checks, persistent storage, and build-time secrets.
- Chainguard Libraries: Assistance with configuring authentication and securely providing package repository credentials during the build.
- Vulnerability analysis: Interpreting Docker Scout findings and evaluating potential remediation options.
- GitHub and documentation: Guidance on Git commands, configuration troubleshooting, and organizing technical documentation.
I implemented the recommended changes in my local environment, executed the migration, performed before-and-after vulnerability scans, documented the results, and validated application functionality.

The assessment provided an opportunity to apply the foundational Docker knowledge I developed during my interview preparation while gaining practical experience with Chainguard Images and Libraries.