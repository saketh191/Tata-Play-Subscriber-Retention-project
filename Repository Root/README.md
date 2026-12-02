# Tata Play Subscriber Retention & Support Copilot

This project implements an intelligent, offline-capable Support and Retention Copilot for Tata Play subscribers. The system automates support workflows, interprets complex business policies, and generates data-driven retention strategies.

## Project Components
- **Synthetic Data Engine (`generate_data.py`)**: Models subscriber churn, payment logs, support calls, and raw service tickets.
- **Mock LLM (`mock_llm.py`)**: Simulates a hosted OpenRouter-style chat completion API locally for zero-cost development.
- **Ticket Classifier**: Automatically labels incoming customer service requests (Billing, Signal, Plan Change, Cancellation).
- **Metadata Extractor**: Leverages LLMs to extract structural parameters such as Subscriber IDs, Urgency, and Refund Requests.
- **Grounded Policy Assistant**: Answers general subscriber questions strictly backed by source documents.
- **Retention Optimizer**: Tailors retention briefs and offers based on a customer's churn risk, tenure, and subscription details.
