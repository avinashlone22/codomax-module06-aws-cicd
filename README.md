# codomax-module06-aws-cicd
Automated CI/CD deployment pipeline for Codomax AWS Cloud &amp; DevOps Internship (Module 06)
# Module 06: AWS DevOps & CI/CD Automated Deployment Pipeline

**Intern:** Avinash lone  
**Intern ID:** CDS/INTERN/262428  
**Program:** AWS Cloud & DevOps Internship — Codomax Digital Solutions  
**Module Window:** 20/12/2026 – 22/12/2026  

---

## Live Deployment & Resources
- **Live Website URL (Amazon S3):** http://avinash-codomax-cicd-262428.s3-website-eu-west-1.amazonaws.com
- **AWS Region:** Europe (Ireland) `eu-west-1`
- **GitHub Repository:** https://github.com/avinashlone22/codomax-module06-aws-cicd
- **S3 Bucket:** `avinash-codomax-cicd-262428` (Public read policy for static website hosting)
- **AWS CodePipeline:** `codomax-module06-pipeline` (Pipeline type V2)
- **AWS CodeBuild Project:** `codomax-module06-build` (`buildspec.yml`)

---

## CI/CD Pipeline Workflow

1. **Source Stage (`GitHub via GitHub App`):**
   - Connects to `avinashlone22/codomax-module06-aws-cicd` (`main` branch).
   - Every push/commit packages the repository files as `SourceArtifact`.
2. **Build Stage (`AWS CodeBuild`):**
   - Reads `buildspec.yml` from the repository root.
   - Runs validation checks (`test -f index.html`) and outputs `index.html` as the build artifact.
3. **Deploy Stage (`Amazon S3`):**
   - Extracts the build artifact (`Extract file before deploy` enabled) directly into the root of `avinash-codomax-cicd-262428`.
   - Updates the live static website immediately with zero manual uploads.

---

## Verification Log
- **v1.0:** Initial automated pipeline run (**Source → Build → Deploy: Succeeded**).
- **v2.0:** Updated badge text on GitHub and confirmed pipeline execution via CodeBuild logs.
- **v3.0:** Updated CSS color theme (indigo/gold theme) in `index.html` and verified the live visual change at the S3 website endpoint.
