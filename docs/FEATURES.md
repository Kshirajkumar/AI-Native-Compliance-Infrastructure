# Top 5 Core Features to Build First (MVP)

These features deliver the minimum viable product that validates the AI‑Native Compliance value proposition and provides a foundation for later extensions.

| # | Feature | Description | Acceptance Criteria (Done) |
|---|---------|-------------|----------------------------|
| 1 | **Regulation Ingestion & Text Extraction** | Users can upload PDF or provide a URL to a regulation (e.g., GDPR Art. 32). The system stores the file, runs OCR if needed, and extracts plain text with metadata (source, page numbers). | - Upload UI accepts PDF (< 20 MB) and validates MIME.<br>- File stored in S3 with proper org‑scoped key.<br>- OCR step (Tesseract) runs and outputs text.<br>- Extracted text saved in DB with hash for change detection.<br>- User sees a preview of extracted text (first 500 chars). |
| 2 | **AI‑Powered Control Mapping Suggestion** | Given a regulation chunk, the system proposes existing controls that satisfy it, providing a confidence score and short rationale. | - User clicks “Map Regulation” for a selected regulation.<br>- Backend retrieves regulation chunks and control embeddings.<br>- LLM (e.g., GPT‑4‑turbo) returns JSON `{controlId, confidence, rationale}` for top‑k candidates.<br>- UI displays cards with confidence badge (≥ 0.6 threshold shows green).<br>- User can Accept, Reject, or Edit each suggestion.<br>- Accepted mappings are persisted with timestamp and user ID. |
| 3 | **Explainability Panel** | For any suggested mapping, the user can view a detailed explanation linking the regulation clause to the control, showing AI reasoning steps and citations. | - Clicking “Explain” opens a modal.<br>- Modal shows: regulation clause text, control description, step‑by‑step reasoning (e.g., keyword match, semantic similarity, LLM judgment), confidence breakdown, and source citations (PDF page).<br>- Explanation is stored as part of the mapping record for audit export. |
| 4 | **Low‑Code Control Authoring (CRUD)** | Compliance officers can create, edit, and delete internal controls (policy statements) without needing developer help. | - “New Control” form appears with fields: Control ID, Name, Description, Category, Owner, Evidence Requirements, optional attachment.<br>- Form validates (required fields, unique ID).<br>- On save, control appears in the controls list and is available for mapping suggestions.<br>- Edit and Delete actions work with proper permissions (Admin only for delete).<br>- Changes are versioned (effectiveFrom timestamp). |
| 5 | **Audit Export (PDF/JSON)** | Users can generate a regulator‑ready audit package that lists all accepted mappings, explanations, regulation version hashes, and organization info. | - User selects a date range or specific regulation(s) and clicks “Export Audit”.<br>- Backend compiles mappings + explanations + regulation metadata.<br>- JSON payload is constructed and a PDF is generated via headless Chrome (puppeteer).<br>- User receives a downloadable PDF (presigned S3 link) and/or JSON file.<br>- Export event is logged in the audit trail (who, when, what). |

### Optional Nice‑to‑Have (Post‑MVP)
- SSO / SAML login (Auth0).
- Regulation change detection & notifications.
- Role‑based access control (Admin/Analyst/Auditor/Viewer).
- Optional local Docker agent for air‑gap deployments.
- Integration with external GRC tools via webhook/API.

These five features form a closed loop: **ingest → AI map → explain → author controls → export audit**. Building them first lets us validate core value, collect user feedback, and iterate quickly before investing in peripheral capabilities.