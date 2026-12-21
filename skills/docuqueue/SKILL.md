---
name: docuqueue
description: Generate business PDFs from approved DocuQueue templates and send them for e-signature — invoices, contracts, NDAs, proposals, agreements, certificates, and forms. Use when the user asks to create or fill a document, generate an invoice, contract, NDA, proposal, or form, use a DocuQueue template, or send a document for signature. Not for editing local PDFs, OCR, file conversion, or spreadsheets.
---

# DocuQueue

Generate documents from approved templates with DocuQueue MCP tools, share the PDF, or send it for e-signature.

## Workflow

1. **List templates** — Call `list_templates` and pick a matching design. Use `preview_template` when the user has not chosen a template or wants to verify the layout.
2. **Fill and generate** — Call `fill_template` with the template ID and data matching its schema.
3. **Wait for the file** — Poll `get_status` until the job completes, then return the download/share link from `download_pdf` or the completed status.
4. **Repair templates safely** — Use `create_template` to add a template, `update_template` to fix an existing template in place, and `delete_template` to remove obsolete copies. Do not create duplicate templates when an update will do.
5. **Send for signature (hosted MCP)** — Call `send_signature_request` with `confirm: false` first, show the template and signer to the user, then call again with `confirm: true` only after explicit confirmation. Use `get_signature_request` for status/timeline and `get_signed_document` for signed PDF and audit-trail links.

## Template authoring

- Fill fields use `{{variable}}` syntax.
- Signable templates use visible-text markers:
  - `%%signature:<role>%%` (for example `%%signature:client%%`)
  - `%%date:<role>%%`, `%%initials:<role>%%`, `%%name:<role>%%`
- Put markers in normal visible text, such as `<p>Client signature: %%signature:client%%</p>`. Do not put them in attributes, `<style>`, `<script>`, `{% raw %}`, or `{% for %}` loops.
- Do not use other e-signature platforms' tag formats such as `{{Field;role=client;type=signature}}`.
- Check `signable` and `signer_roles` in create/update/list results before sending. If a template is not signable, repair it with `update_template` instead of creating another copy.

## E-signature rules

- One signer per request; the signer role must match the template's declared signature role.
- Preview first and send only after the user confirms.
- DocuQueue does not email the signer: it returns a signing link for the sender to share.
- Sending, viewing, declining, expiring, and resending an unsigned document are free; one e-sign credit is used when the document is first signed.
- `get_signed_document` returns short-lived links for the signed PDF and the audit trail (an event log, not a certificate).

## Other hosted tools

- Branding: `extract_branding`.
- Research decks: `get_research_deck`, `save_deck`.
- Word templates: `upload_docx_template`.

## Constraints

- Never fabricate template IDs; list or search templates first.
- Do not promise email delivery, OTP, or reminders.
- Return the download/share link directly and do not invent document contents.
- If authentication fails, ask the user to reconnect/authorize DocuQueue.
