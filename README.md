# Shipfolder (Private Beta)

Native Mac app that connects Xcode projects to App Store Connect through Apple's official API, keeping metadata, screenshots, and app previews in local files[span_1](start_span)[span_1](end_span).

## What it does
- Validates character limits, screenshot dimensions, and cross-language inconsistencies before sending[span_2](start_span)[span_2](end_span)[span_3](start_span)[span_3](end_span)[span_4](start_span)[span_4](end_span).
- Compares local files against App Store Connect and flags changes and conflicts[span_5](start_span)[span_5](end_span)[span_6](start_span)[span_6](end_span)[span_7](start_span)[span_7](end_span).
- Includes a read-only dry-run mode, explicit confirmation before upload, and an operation history[span_8](start_span)[span_8](end_span)[span_9](start_span)[span_9](end_span)[span_10](start_span)[span_10](end_span)[span_11](start_span)[span_11](end_span).
- Sets up project-local rules for AI agents without modifying your code[span_12](start_span)[span_12](end_span)[span_13](start_span)[span_13](end_span).

## What it deliberately does not do
- Does not submit apps for review, pick builds, or publish automatically[span_14](start_span)[span_14](end_span).
- Never asks for credentials or API keys; everything is configured locally with credentials stored in your Mac's Keychain[span_15](start_span)[span_15](end_span).

## Current status & private beta
Under active development (already used to push one of my own apps' content to a real App Store Connect account; analytics and reports are still being validated with real data)[span_16](start_span)[span_16](end_span). The private TestFlight beta is free, includes Pro features during the testing window, and is capped for a small group of iOS/macOS developers[span_17](start_span)[span_17](end_span).

- Apply for beta access: [FORM_LINK]

## Screenshots (sample data)
- `docs/01_library.png` — Multi-app library, validation issues, and App Store Connect sync status[span_18](start_span)[span_18](end_span)[span_19](start_span)[span_19](end_span)
- `docs/02_changes-dry-run.png` — Dry-run mode, conflicts, and local vs. App Store Connect diff[span_20](start_span)[span_20](end_span)[span_21](start_span)[span_21](end_span)
- `docs/04_screenshots.png` — Per-language screenshots and dimensions[span_22](start_span)[span_22](end_span)[span_23](start_span)[span_23](end_span)
- `docs/05_xcode-project-agents.png` — Xcode project linking and AI agent handoff[span_24](start_span)[span_24](end_span)[span_25](start_span)[span_25](end_span)
- `docs/06_history.png` — Operation history with a partial upload[span_26](start_span)[span_26](end_span)[span_27](start_span)[span_27](end_span)
