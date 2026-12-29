# IGAutoFlow — Multi-Account Instagram Outreach Automation

# 🌐 [VISIT THE PROJECT PORTFOLIO WEBSITE](https://umargdm.netlify.app/igautoflow)
# 🌐 [VISIT APP WEBSITE](https://igautoflow.netlify.app)

**Explore the complete project presentation, architecture diagrams, technical design, development process, and live application demonstration.**

**GitHub Repository:** [IGAutoFlow](https://github.com/GFaroukOmar/igauotflow)

---

## Overview

IGAutoFlow is a desktop application that automates Instagram outreach across multiple accounts.

It combines browser automation, lead scraping, AI-powered message personalization, and multi-session management into a single desktop application.

The application is developed, sold, and maintained as a live subscription product.

I independently handled the entire product lifecycle, from requirements analysis and system design to implementation, testing, packaging, deployment, and customer support.

## Application Screenshots

### Main Application Dashboard

![IGAutoFlow Dashboard](screenshots/dashboard.png)

### Automation & Job Management

![Automation and Job Control](screenshots/automation.png)

### Lead Management & Profile Scraping

![Lead Management](screenshots/leads.png)

### AI Message Configuration

![AI Message Configuration](screenshots/ai-messages.png)

## Technology Stack

- **Language:** Python
- **Desktop UI:** PySide6
- **Browser Automation:** Playwright
- **Browser Engine:** Chromium
- **Licensing & Payments:** Lemon Squeezy
- **AI Integration:** External LLM API

## Key Engineering Highlights

### Multi-Account Session Isolation
- Independent browser profile and state for every Instagram account.
- Separate browser thread for each session.
- Session lifecycle management, including safe creation and removal.
- Persistent session state and per-tab progress.

### Concurrency & Job Management
- Dedicated browser thread owns Playwright operations.
- Queue-based job execution.
- Qt signals for communication between browser workers and the GUI.
- Token-tagged events to prevent mixing progress between jobs.
- Individual pause, resume, and stop controls.
- Clean handling of interrupted jobs and browser termination.

### Browser Reliability
- Browser closure detection and controlled recovery.
- Login and logout monitoring.
- Captcha and authentication challenge detection.
- Safe worker shutdown and session cleanup.

### Licensing & Subscription Management
- Online license validation through Lemon Squeezy.
- Subscription plan enforcement.
- Active account limits applied during session loading and runtime.
- Single-instance application lock.
- License activation and offline/retry handling.

### AI-Powered Personalization
- Integration with customer-provided LLM API credentials.
- Lead profile information and post captions used as context for personalized DM generation.
- Configurable model API URL and key.

## Main Features

- Manage multiple Instagram accounts from one desktop application.
- Scrape followers and collect lead profiles.
- Extract profile bios, follower counts, post counts, and captions.
- Follow accounts and react to stories.
- Generate personalized direct messages using AI.
- Configure interaction options, timeouts, and pacing.
- Start, pause, resume, and stop automation jobs.
- Track live progress for individual sessions.
- Save progress and resume interrupted work.
- Dark and light interface themes.

## Architecture & Design

The application uses a multi-session architecture built around isolated browser sessions and dedicated worker threads.

Each session maintains its own application state, browser profile, and browser thread. Jobs are submitted through a queue and executed by the thread that owns the Playwright browser instance.

Communication with the graphical interface is handled through Qt signals, while job tokens ensure that events are associated with the correct session and operation.

The portfolio presentation contains the detailed architecture diagrams, session and state models, browser lifecycle, job lifecycle, deployment structure, and use-case diagrams.

## Development Lifecycle

I followed the Waterfall (Cascade) development lifecycle:

1. **Requirements Analysis** — Identifying outreach workflows, customer needs, and subscription requirements.
2. **System Design** — Designing the session architecture, threading model, job control, state management, and licensing.
3. **Implementation** — Developing the PySide6 interface, browser automation, lead scraping, AI integration, and licensing.
4. **Testing** — Testing long-running jobs, multiple sessions, browser closures, login interruptions, and captcha challenges.
5. **Deployment** — Packaging the application into a standalone executable and releasing the subscription product.
6. **Maintenance** — Supporting customers, fixing issues, and delivering updates based on real-world feedback.

## Commercial Product & Maintenance

IGAutoFlow is a live subscription product.

I am responsible for:
- Product development and ongoing maintenance.
- Application packaging and releases.
- Subscription licensing integration.
- Customer support and troubleshooting.
- Bug fixes and reliability improvements.
- Updates driven by customer feedback.

## Proprietary Software

This repository serves as a public project overview and portfolio reference.

The commercial application's source code, production executable, customer data, credentials, and private configuration are proprietary and are not included in this repository.

For the complete technical presentation, diagrams, and application demonstration, visit the **[IGAutoFlow Portfolio Website](http://localhost)**.
