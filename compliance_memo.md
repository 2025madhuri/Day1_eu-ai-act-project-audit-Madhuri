# Compliance Memo – AI Delivery Intelligence Agent

## To:
Head of Product

## From:
Madhuri Tripurana – AI Compliance Reviewer

## Subject:
First-Pass EU AI Act Compliance Assessment – AI Delivery Intelligence Agent

---

# System Classification

The AI Delivery Intelligence Agent is classified as a Limited Risk AI system under the EU AI Act because it generates AI-created recommendations and review comments that require transparency obligations under Article 50, while not operating within prohibited or Annex III high-risk categories.

---

# Role Map

## Provider
The development team that designed and integrated the AI Delivery Intelligence Agent acts as the Provider for this assessment because the solution workflow, prompts, automation logic, and Jira integrations were custom-built internally.

## Deployer
The deployer is the Agile delivery organization using the system during backlog refinement and sprint planning activities.

## Third-Party Vendors
The solution relies on:
- OpenAI GPT APIs for AI-generated analysis
- Jira APIs for issue extraction and automated comment posting

These vendors may carry separate obligations as GPAI or platform providers.

---

# Key Findings

## 1. Transparency Controls Need Improvement
The system currently posts AI-generated Jira comments without consistent disclosure that the recommendations were created by AI. Users should always be informed when interacting with AI-generated content.

## 2. Human Oversight Is Informal
Although Scrum Masters and Product Owners review outputs before acting on them, there is no documented human oversight procedure or escalation workflow for incorrect AI recommendations.

## 3. GDPR and Data Handling Require Review
Jira tickets may contain work-related personal data or operational information that could be transferred to external AI providers. Data minimization and prompt sanitization controls should be introduced.

---

# Recommended Next Steps

1. Add clear AI-generated disclosure labels to all automated Jira comments.
2. Create a documented human oversight and escalation process.
3. Implement prompt sanitization and minimize unnecessary personal data sent to external APIs.
4. Introduce periodic monitoring and review of AI-generated outputs.
5. Conduct GDPR and legal review before production deployment.

---

# Caveats

This memo represents a first-pass compliance assessment for educational and consulting purposes only. It is not:
- a formal legal opinion,
- a conformity assessment,
- or an official EU AI Act certification.

Final regulatory interpretation should involve qualified legal and compliance professionals before commercial deployment.