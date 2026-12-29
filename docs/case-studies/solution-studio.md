# Solution Studio — Project Case Study

## Overview

**Solution Studio** is a modular business-solutions workshop that brings five practical workflows into one deployed application: research brief generation from supplied notes, document text extraction, CSV/XLSX data processing, controlled text automation, and static website starter generation.

- **Repository:** https://github.com/matteojose3112-bit/solution-studio
- **Live demo:** https://solution-studio-secb.onrender.com
- **Status:** Deployed MVP · 86 automated tests · fresh manual release/accessibility QA pending
- **Role:** Product development, full-stack engineering, API design, workflow design, testing, deployment, and documentation

## Problem and goals

The project explores how a small, modular application can package common business-support tasks into clear, reviewable workflows. The goal was to favor deterministic processing, explicit user review, bounded inputs, and useful exports rather than presenting a broad but unverified AI automation platform.

## What was built

1. **Research Studio** — creates structured briefs from up to eight user-provided source notes, with summaries, key points, references, limitations, and Markdown export. It does not automatically browse or independently verify sources.
2. **Document Studio** — extracts text and metadata from PDF, DOCX, and UTF-8 TXT uploads, with file, page, archive-expansion, and output limits.
3. **Data Studio** — inspects, validates, cleans, and transforms CSV/XLSX files, with downloadable exports.
4. **Automation Studio** — executes allowlisted deterministic text actions with preview, an approval checkpoint, execution logs, output download, and workflow JSON export. It does not run arbitrary code, shell commands, or outbound requests.
5. **Development Studio** — generates a responsive static business website starter ZIP containing HTML, CSS, and setup notes. It does not deploy or host the generated site.

## Architecture and technology

- **Backend:** Python, FastAPI, Uvicorn
- **Frontend:** HTML, CSS, and JavaScript
- **Data/document processing:** openpyxl, pypdf, python-docx
- **Quality:** pytest and GitHub Actions
- **Hosting:** Render

The FastAPI application serves the frontend and API from one Render web service. Uploaded files and workflow inputs are processed in memory rather than persisted.

## Verification

- The integrated backend and Playwright regression suite now has **86 passing tests**, including API boundary cases and browser smoke coverage for all five studios.
- The full 86-test suite and frontend JavaScript syntax checks passed in GitHub Actions [run #232](https://github.com/matteojose3112-bit/solution-studio/actions/runs/52410675509); the latest main-branch CI run [#249](https://github.com/matteojose3112-bit/solution-studio/actions/runs/52415442307) also passed.
- Automated Chromium coverage exercises navigation, synthetic file selection/processing, downloads, Research generation, Automation approval, and Development ZIP generation.
- An initial manual production browser pass was recorded on 2026-12-01 for the five studios, including Data and Documents file-picker workflows. That historical pass is not the current release gate.
- A fresh manual production/accessibility pass remains open: recheck the public deployment, real browser file-picker/download behavior, keyboard-only journeys, labels and focus order, contrast, screen-reader/accessibility-tree behavior, and desktop/tablet/mobile reflow.
- Keep `v0.1.0` as a pre-release until the fresh manual QA, portfolio assets, and final release review are complete.

## Security and limitations

- Automation uses a deterministic allowlist and does not execute arbitrary code.
- Spreadsheet processing includes archive-expansion safeguards.
- Research output is based on supplied notes and is not independent research verification.
- Document processing extracts text and metadata; it is not a full document editor or converter.
- Generated websites are static starter projects, not hosted services.
- Uploads are in-memory and are not persisted.

## Outcome and next steps

Solution Studio demonstrates a complete first-version modular application, a public deployment, automated backend coverage, and several successful live browser workflows. The five-studio manual browser QA scope is complete. Continue to treat the project as a deployed first-version MVP rather than a production-certified platform; its documented workflow and data-processing limitations remain in force.
