# AI-Business-Operations-Agent
AI-powered business inquiry analysis workflow built with n8n and Google Gemini.

An n8n automation workflow that receives business inquiries, validates submitted information, and uses Google Gemini to generate structured AI-powered assessments.

## Project Overview

The AI Business Operations Agent is a prototype designed to automate the initial analysis of incoming business inquiries.

It receives customer information through an HTTP webhook, normalizes and validates the submitted data, and sends valid inquiries to Google Gemini for analysis.

The system returns a structured JSON response that can be used by other business applications or automation workflows.

## Key Features

- HTTP webhook for receiving business inquiries.
- Input normalization and data preparation.
- Required-field validation.
- Email format validation.
- Budget validation and numeric conversion.
- AI-powered inquiry analysis using Google Gemini.
- Structured output enforcement using a JSON schema.
- HTTP 200 response for valid inquiries.
- HTTP 400 response for invalid submissions.

## Workflow Architecture

1. **Webhook** – receives incoming business inquiries.
2. **Edit Fields** – normalizes input data and prepares additional fields.
3. **Validate Required Fields** – checks whether essential information is present.
4. **Validate Data Quality** – checks email format and budget validity.
5. **AI Inquiry Analysis** – sends valid inquiries to Google Gemini.
6. **Structured Output Parser** – enforces the expected JSON structure.
7. **Return AI Analysis** – returns the analysis to the original HTTP request.
8. **Return Validation Error** – returns an HTTP 400 response when validation fails.

## AI Analysis Output

The AI assessment includes:

- Inquiry category.
- Priority level and explanation.
- Business potential.
- Budget and currency.
- Missing information.
- Recommended next action.
- Human review requirement.

## Technologies

- **n8n** – workflow automation.
- **Google Gemini** – AI-powered inquiry analysis.
- **HTTP Webhooks** – receiving requests.
- **JSON** – structured data exchange.
- **JSON Schema** – output structure validation.

## Testing

The prototype was tested with different input scenarios:

| Test scenario | Expected result |
|---|---|
| Valid business inquiry | HTTP 200 with structured AI analysis |
| Invalid email address | HTTP 400 validation error |
| Missing required information | HTTP 400 validation error |

The valid inquiry test confirmed that the workflow can process data, invoke the AI model, and return a structured response.

## Current Limitations

This is a functional prototype, not a production-ready business system.

Current limitations include:

- No persistent database or inquiry history.
- No complete human approval workflow.
- Production authentication and access controls are not implemented.
- Rate limiting, monitoring, and advanced error handling remain future improvements.
- AI-generated recommendations should be reviewed by a human before business decisions are made.

## Future Improvements

Potential extensions include:

- Database integration and inquiry history.
- CRM integration.
- Email notifications.
- Human approval and review workflow.
- Improved error handling and monitoring.
- Production security controls.

---

## Project Summary (Polish)

AI Business Operations Agent to prototypowy workflow zbudowany w n8n. Odbiera zapytania biznesowe przez webhook, normalizuje i waliduje dane, a następnie wykorzystuje Google Gemini do analizy poprawnych zgłoszeń.

Wynikiem jest uporządkowana odpowiedź JSON zawierająca kategorię zapytania, priorytet, potencjał biznesowy, brakujące informacje oraz rekomendowane dalsze działanie.

Projekt demonstruje praktyczne wykorzystanie automatyzacji workflow, API, webhooków, walidacji danych i modeli AI.
