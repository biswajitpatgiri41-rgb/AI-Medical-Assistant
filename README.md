# Nexus Health AI — Clinical & Administrative Data Normalization

Nexus Health AI is an exploratory software project focused on transforming information from clinical documents into structured data for healthcare administration and revenue-cycle workflows.

The repository contains a Streamlit interface and Python modules for document extraction, entity normalization, FHIR-oriented mapping, claim validation, reconciliation, and LLM-assisted text analysis.

> **Important safety notice:** This is an experimental software project, not a medical device or clinical decision-support system. It must not be used to diagnose, recommend treatment, determine medical necessity, submit insurance claims, or make decisions about patient care without qualified human review and appropriate regulatory, privacy, and security validation. Do not upload real patient data to an unapproved environment.

## Project capabilities

The current codebase includes modules and workflows for:

- Extracting text from document inputs.
- Extracting structured administrative and clinical entities from text.
- Mapping normalized data into FHIR R4-style resources.
- Identifying ICD-related coding information.
- Validating claim-related fields.
- Comparing extracted billing information and generating administrative summaries.
- Presenting metrics, reports, and workflow outputs through Streamlit.

The accuracy of OCR, entity extraction, code mapping, and LLM output has not been clinically or operationally validated. Generated values require review by qualified professionals.

## Architecture at a glance

```text
Documents
   |
   v
Text / OCR extraction
   |
   v
Entity extraction and normalization
   |
   +----> Claim validation
   |
   +----> FHIR-oriented mapping
   |
   +----> Revenue reconciliation
   |
   v
Human review and administrative reporting
```

## Technology

- **Python** — application and processing logic
- **Streamlit** — user interface
- **Pandas** — tabular data processing
- **Plotly** — charts and dashboard visualizations
- **FPDF** — PDF report generation
- **OpenAI-compatible SDK** — LLM integration in extraction and mapping modules
- **HL7 FHIR R4** — target interoperability resource format

## Repository modules

| File / module | Responsibility |
| --- | --- |
| `app.py` | Streamlit dashboard and workflow interface |
| `parser.py` | Document text extraction |
| `extractor.py` | Structured entity extraction |
| `entity_extraction.py` | Entity-related helper logic |
| `fhir_mapper.py` | FHIR-oriented resource mapping |
| `claim_validator.py` | Claim-field validation |
| `icd_mapper.py` | ICD-related mapping helpers |
| `reconciliation.py` | Revenue reconciliation logic |
| `llm_engine.py` | LLM-assisted analysis and chat |

## Configuration and local setup

The repository currently does not include a complete dependency lockfile or a documented, verified end-to-end setup. Before running it:

1. Use an isolated Python virtual environment.
2. Install the dependencies imported by the project modules (including Streamlit, Pandas, Plotly, FPDF, and the OpenAI SDK).
3. Inspect the LLM integration modules and configure credentials through environment variables or a local, untracked secrets file.
4. Replace any placeholder provider configuration with a supported endpoint and model.
5. Run the app from the repository root so its module imports and relative paths resolve.

Do not commit API keys, patient records, uploaded documents, generated reports containing personal data, or local secrets.

## Security and privacy work required

Before any real-world or multi-user deployment, this project needs a formal threat model, secure secret management, access controls, encryption and retention policies, audit logging, input validation, dependency review, and privacy/security testing. Any handling of protected health information requires appropriate legal, contractual, and regulatory safeguards.

## Roadmap

- Centralize provider configuration and remove hard-coded credential placeholders.
- Add a dependency manifest and reproducible environment setup.
- Add schema validation and deterministic checks around LLM output.
- Add tests for extraction, mapping, and reconciliation.
- Add explicit provenance and confidence indicators.
- Add human-review checkpoints and audit trails.
- Validate FHIR resources against official profiles and terminology services.
- Complete a privacy and security review before deployment.

## Contributing

Contributions should include a clear problem statement, reproducible steps, tests where practical, and notes about any impact on data privacy or clinical safety.

## License

No license is currently declared. All rights remain with the repository owner unless a license is added.
