# Basecamp EPD

> **Less admin for the therapist, without giving up confidentiality.**

Basecamp EPD is a patient record system (in Dutch: *elektronisch patiëntendossier*, EPD) for a psychology practice. It brings appointments, intake, notes, invoices and a client portal together. Its AI runs on hardware the practice owns.

## From session to notes

![Four steps: record, transcribe, draft and approve. Transcribing and drafting happen on hardware owned by the practice.](images/session-notes.png)

- **Local AI:** no session content goes to an external AI company.
- **Consent first:** nothing is recorded without it.
- **The therapist decides:** AI writes a draft, and only a person can approve it.
- **Limited storage:** audio is deleted after transcription.

The recording feature is built and will only be used after a privacy assessment.

## From request to payment

![A client asks for a first call, the therapist confirms, and the system handles the offer, the invoice and online payment.](images/request-to-payment.png)

## What we learned

Privacy is a design choice. Decide where the model runs, what you keep and who approves before you start building.

## Built with

TypeScript, Next.js, React and PostgreSQL.

*Not affiliated with 37signals or its product Basecamp.*

## About this repository

This is a showcase: a description and drawings only. The source code is private, and this page contains no customer data.

Copyright © 2026 Ryzo. All rights reserved. No licence is granted to use the text or images.
