# Automated Threat Intelligence Hub

I built this in 2025 to try IP enrichment with n8n. I no longer run it. I’ve moved on to AI security work and kept the workflow for reference.

[Inspect the workflow](n8n_workflows/Threat%20Feed%20Collection.json)

| Component | Role in the export |
| --- | --- |
| n8n | Webhook, IP extraction and filtering |
| VirusTotal | IP reputation request |
| Google Sheets | Store results |
| Slack | Notification node |

The Python files are stubs. The export needs configuration before use. Replace the placeholder header with an n8n credential and connect your own sheet and Slack destination. The example environment file lists the key name only. The exported workflow does not load it.
