# Customer Feedback Analysis and AI Reply Automation

An n8n workflow that retrieves customer feedback, classifies it with an LLM, generates a suggested customer-service reply, and submits the result to an HTTP endpoint.

## Workflow overview

1. **Manual Trigger** — starts the workflow.
2. **Get Feedback** — retrieves feedback from the configured endpoint.
3. **Set Feedback Item** — limits the feedback item being processed.
4. **Classify Feedback** — classifies sentiment, topic, urgency, and the key issue.
5. **Structured Output Parser** — enforces the expected JSON structure.
6. **Set Classification Result** — prepares the classification fields.
7. **Generate Reply** — drafts a short, professional response.
8. **Send Generated Reply** — sends the classification and generated reply to the configured endpoint.

## Technologies

- n8n
- HTTP Request nodes
- LLM / LangChain nodes
- Groq-hosted models (configure your own credentials)
- Structured JSON output

## Import and configure

1. Download the workflow JSON from this repository.
2. In n8n, choose **Import from File** and select the JSON file.
3. Configure the required HTTP Header Auth credential(s).
4. Configure your LLM provider credential(s).
5. Replace `REPLACE_WITH_YOUR_ASSESSMENT_ID` with an assessment ID you are authorized to use, if your endpoint requires one.
6. Review the HTTP endpoints and ensure you are authorized to send data to them before executing.
7. Test with non-sensitive sample feedback.

## Security notes

- This repository version has credential references and instance-specific metadata removed.
- The assessment ID was replaced with a placeholder.
- Do not commit API keys, passwords, access tokens, customer personal data, or real execution logs.
- Use environment variables or n8n credentials for secrets rather than hardcoding them in workflow fields.
- The included `learn.app.n8n.cloud` endpoints are course-specific; the workflow may need different endpoints for use outside that course environment.

## Repository contents

- `Customer_Feedback_AI_Automation_GitHub_Safe.json` — sanitized n8n workflow export.

