# Smart CSPM

AI-Powered Cloud Security Posture Management for AWS — built as a final-year team project.

Smart CSPM audits AWS infrastructure for misconfigurations, maps findings to CIS AWS Foundations Benchmark controls, scores risk contextually, and uses Gemini to generate structured remediation: manual steps, AWS CLI commands, and Terraform snippets per finding.

## Architecture

Hexagonal (Port-Adapter) pattern with strict layer separation:

Discovery → Normalization → Policy Engine → Risk Engine → Compliance Mapping → AI Explainer

AWS credentials are held in RAM only during a scan session and cleared afterwards — never stored on disk or in the database.

## Tech Stack

- **Backend:** FastAPI, boto3 (read-only AWS API calls), Pydantic v2
- **Database:** MongoDB (scan persistence)
- **Frontend:** React + TypeScript dashboard — drift detection, compliance trend timelines, governance/suppression for exception lifecycle
- **AI:** Gemini for remediation generation

## Highlights

- 7 CIS controls implemented
- Contextual risk scoring, not just static High/Low
- Drift detection and compliance trends over time

## Status

Project code to be added.

## Team

Final-year team project, B.Tech CSE (Cybersecurity), B S Abdur Rahman Crescent Institute of Science & Technology.

## Author

Mohamed Kaif — Aspiring SOC Analyst L1, Dubai
LinkedIn: https://linkedin.com/in/mohamed-kaifs

## Screenshots

![Smart CSPM screenshot 1](screenshots/page-1.png)

![Smart CSPM screenshot 2](screenshots/page-2.png)

![Smart CSPM screenshot 3](screenshots/page-3.png)

![Smart CSPM screenshot 4](screenshots/page-4.png)

![Smart CSPM screenshot 5](screenshots/page-5.png)

![Smart CSPM screenshot 6](screenshots/page-6.png)

![Smart CSPM screenshot 7](screenshots/page-7.png)
