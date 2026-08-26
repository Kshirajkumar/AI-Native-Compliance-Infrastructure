# Design Document - AI‑Native Compliance SaaS

## 1. High‑Level User Flows
### 1.1 Regulation Ingestion Flow
1. User navigates to *Regulations* page.
2. Clicks **Upload** → selects PDF/URL or drag‑&‑drops.
3. Backend stores file, extracts text (OCR if needed), sends to AI service.
4. AI service returns suggested mappings with regulation clauses.
5. UI displays cards: each card shows regulation snippet, suggested control, confidence, **Explain** button.
6. User can **Accept**, **Edit**, or **Reject** each suggestion.
7. Accepted mappings are saved to the user's organization workspace.

### 1.2 Explainability Flow
1. User clicks **Explain** on a mapping card.
2. Modal opens showing:
   - Source regulation clause (highlighted).
   - Internal control description.
   - AI reasoning steps (e.g., “Keyword match: ‘encryption’ → Control ID C‑ENC‑01”, confidence breakdown).
   - Option to view source document page number.
3. User can **Save Explanation** as part of audit trail.

### 1.3 Policy Authoring Flow (Low‑Code)
1. User opens *Controls* page → **New Control**.
2. Form fields: Control ID, Name, Description, Category, Owner, Evidence Requirements.
3. Optional: attach supporting documents.
4. On Save, control appears in list and becomes available for mapping suggestions.

### 1.4 Audit Export Flow
1. User selects a date range or regulation set.
2. Clicks **Export Audit**.
3. Backend compiles:
   - List of accepted mappings with timestamps.
   - Explanation artifacts.
   - Regulation version hashes.
   - Organization info.
4. Generates PDF (via headless Chrome) and JSON bundle.
5. User downloads file; audit log records export event.

### 1.5 Change Alert Flow
1. Background job monitors regulator RSS feeds / APIs for updates.
2. On change, AI service re‑extracts text and compares to stored version (hash diff).
3. If delta > threshold, creates a **Regulation Change** event.
4. Notification sent via email/in‑app bell; includes impact analysis (which controls may need review).
5. User can open change review page to accept/reject suggested remapping.

## 2. UI Components (React/Vue/Svelte – choose React with TypeScript)
- **Layout**: Header (logo, user menu, notifications), Sidebar (nav: Dashboard, Regulations, Controls, Audit, Settings), Main content area.
- **RegulationCard**: displays snippet, suggested control, confidence badge, Accept/Reject buttons, Explain icon.
- **ExplainModal**: clause, control, reasoning steps, confidence meter.
- **ControlForm**: reactive form with validation.
- **AuditDashboard**: charts (mappings over time, regulation sources, pending reviews).
- **NotificationBell**: dropdown with recent alerts.
- **SettingsPane**: SSO configuration, API keys, Local Agent toggle, billing.

## 3. UX Considerations
- **Accessibility**: WCAG 2.1 AA – keyboard navigation, ARIA labels, sufficient contrast, focus traps for modals.
- **Responsiveness**: Mobile‑first breakpoints; sidebar collapses to drawer on < 768px.
- **Performance**: Virtualized lists for large regulation sets; lazy‑load OCR results; debounce search.
- **Onboarding**: Interactive tour for first‑time users (upload sample regulation, see mapping).
- **Help/Tooltips**: Inline guidance for AI confidence scores, explanation of evidence requirements.

## 4. Visual Style
- Primary color: YC‑orange (#FF6600) for accents.
- Background: light gray (#F7F9FC).
- Typography: Inter (system fallback) for body, Headings:-semibold.
- Icons: Lucide or Heroicons (outline style).
- Empty states: friendly illustrations with call‑to‑action.

## 5. Design Deliverables
- Figma file: `AI-Compliance-SaaS.fig` (pages: Flows, Components, Styles).
- Component library storybook (optional) for reuse.
- Design tokens file (JSON) for theming.

## 6. Review Checklist
- [ ] All core flows documented.
- [ ] UI components mapped to flows.
- [ ] Accessibility notes included.
- [ ] Responsive breakpoints defined.
- [ ] Design tokens defined.
- [ ] Feedback loop for iteration captured.