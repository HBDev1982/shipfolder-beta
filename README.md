# Shipfolder (Private Beta)

English | [Português (PT-PT)](README.pt-PT.md)

Native Mac app that connects Xcode projects to App Store Connect through Apple's official API, keeping metadata, screenshots, and app previews in local files.

## What it does
- Validates character limits, screenshot dimensions, and cross-language inconsistencies before sending.
- Compares local files against App Store Connect and flags changes and conflicts.
- Includes a read-only dry-run mode, explicit confirmation before upload, and an operation history.
- Sets up project-local rules for AI agents without modifying your code.

## What it deliberately does not do
- Does not submit apps for review, pick builds, or publish automatically.
- Never asks for credentials or API keys; everything is configured locally with credentials stored in your Mac's Keychain.

## Current status & private beta
Under active development (already used to push one of my own apps' content to a real App Store Connect account; analytics and reports are still being validated with real data). The private TestFlight beta is free, includes Pro features during the testing window, and is capped for a small group of iOS/macOS developers.

- Apply for beta access: https://docs.google.com/forms/d/e/1FAIpQLScHA7u2naZl7hB35mx0Jmi0oOfyfzK5pS5ds1gIafSBZ6UBnQ/viewform?usp=header

## Screenshots (sample data)
- `docs/01_library.png` — Multi-app library, validation issues, and App Store Connect sync status
- `docs/02_changes-dry-run.png` — Dry-run mode, conflicts, and local vs. App Store Connect diff
- `docs/04_screenshots.png` — Per-language screenshots and dimensions
- `docs/05_xcode-project-agents.png` — Xcode project linking and AI agent handoff
- `docs/06_history.png` — Operation history with a partial upload
