# Role Map – AI Delivery Intelligence Agent

| Role | Entity | Key AI Act obligations |
|---|---|---|
| Provider | Madhuri Tripurana / Development Team | Design the AI system responsibly, provide transparency about AI-generated outputs, maintain documentation, ensure safe deployment boundaries, and monitor system behavior. |
| Deployer | Agile delivery team / client organization using the Jira review tool | Use the system according to intended purpose, ensure human oversight during backlog refinement, monitor outputs, and avoid overreliance on AI recommendations. |
| Vendor (if applicable) | OpenAI GPT API provider and Jira platform provider | GPAI provider obligations for foundation models, technical documentation, transparency responsibilities, and platform/API security obligations. |

---

# Provider / Deployer Explanation

## Provider
For the purpose of this lab, the AI Delivery Intelligence Agent is treated as a custom-built AI solution developed by the project team. Since the solution logic, workflow integration, prompts, scoring approach, and Jira automation were designed internally, the development team acts as the Provider.

## Deployer
The deployer would be the organization or Agile delivery team using the AI tool in production. Scrum Masters, Product Owners, QA teams, and delivery managers interact with the system outputs and remain responsible for final decisions.

## Vendor / Third-Party Components
The solution depends on third-party components including:
- OpenAI GPT models for AI-generated analysis
- Jira APIs for ticket extraction and automated comment posting

These vendors may carry separate obligations under the EU AI Act as GPAI or platform providers.