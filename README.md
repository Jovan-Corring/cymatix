# Cymatix

> **Ticket and event platform—made by the community, for the community.**  
> *Based in Brussels, built with ethics, privacy, and local support at its core.*
**[cymatix.be](https://cymatix.be)**
---

## Overview

**Cymatix** is a modern, ethical, and local event management and ticketing platform built specifically for the cultural scene in Brussels. Unlike corporate ticketing monoliths, Cymatix operates on a **0% platform fee** model, prioritizing community values, absolute data privacy, and ethical finance.

This document details the key features, pricing structure, and user workflows. The implementation is based on the frontend components:
*   [LandingPage.tsx](file:///c:/Users/jovan/Documents/Code/cymatix/src/frontend/src/pages/LandingPage.tsx) - The user landing portal.
*   [FeaturesPage.tsx](file:///c:/Users/jovan/Documents/Code/cymatix/src/frontend/src/pages/FeaturesPage.tsx) - Showcase of custom capabilities.
*   [PricingPage.tsx](file:///c:/Users/jovan/Documents/Code/cymatix/src/frontend/src/pages/PricingPage.tsx) - Transparent cost details.

---

## Core Philosophy and Ethics

Cymatix is built on the principle that cultural organizing should align with community values. 

### 1. Ethical Payment Processing
Ticketing giants rely on payment processors like Stripe or PayPal—US companies financially involved in human rights violations, conflict financing, and aggressive corporate lobbying. Cymatix partners with **Mollie**, a secure, local European payment provider that enforces strict ethical standards on the businesses they support.

### 2. Absolute Data Privacy (GDPR-First)
Your personal data never leaves our local servers in Brussels. We physically host and secure all user information—meaning:
*   **Zero** selling of user data to third parties.
*   **Zero** cross-site tracking or commercial profiling.
*   **100% compliance** with strict European GDPR standards.

### 3. 0% Platform Commission
Adapting to your situation is not a business model; it’s the reason Cymatix exists. We charge **0% commission** on tickets, enabling small growing collectives and large established events to thrive on the same terms.

---

## Features by Role

Everyone plays a distinct role in the cultural scene. Cymatix provides customized dashboards and workflows for organizers, volunteers, and partygoers.

### For Organizers
Manage events transparently with a full suite of administrative features:
*   **Real-time Dashboard**: Track event metrics, compare against past events, monitor sales target progress, and check attendee check-ins in real-time.
*   **Flexible Ticket Tiers**: Create custom pricing (e.g., "Pay What You Can"), set auto-closing early bird tiers, and issue community/guest tickets using secret codes.
*   **Ethical Charters**: Require participants to read and agree to your event's ethical guidelines and code of conduct before purchasing tickets.
*   **Streamlined Volunteer Hub**: Send updates, push briefings, and manage crew help requests directly.
*   **Simple Payout Setup**: Connect via European KYC compliant checks under 5 minutes.

### For Volunteers
Support your favorite events stress-free:
*   **Instant Join**: Sign up for slots using a unique event code provided by the organizer.
*   **Life Made Simple**: Find briefings, guest lists, and organizer contact details all in one workspace.
*   **Help Line**: Request support or alert the main organizing team instantly through a dedicated queue.
*   **Queue Acceleration**: Leverage high-speed ticket scanning and batch processing at the door.

### For Partygoers
Fast, frictionless, and secure entry:
*   **Accountless Purchases**: Buy tickets in seconds. No mandatory sign-up, no password creation, and no friction.
*   **Direct Delivery**: Receive tickets and receipts immediately via email and the app (with offline QR backup).
*   **Complete Confidentiality**: What happens at the party stays at the party. No trackers or profiling.

---

## Pricing and Fees

We believe in complete transparency. Our platform takes **0% commission** on ticket sales. The only fees are the direct cost of payment processing charged by our provider.

| Fee Component | Rate / Charge | Charged To | Destination |
| :--- | :--- | :--- | :--- |
| **Cymatix Platform Fee** | **0%** | - | *Passion project, not a business* |
| **Mollie Payment Processing** | **2% + €0.25** | Participant (Added on top) | Secure & Ethical Payment Provider |

> [!NOTE]  
> Because the processing fee is added on top of the ticket price, organizers receive **100%** of their designated ticket revenue directly into their bank account.

---

## Payout Walkthrough for Organizers

Setting up payments and receiving funds is seamless:

```mermaid
graph TD
    A[1. Connect Mollie Account] --> B[2. Complete Identity Verification]
    B --> C[3. Create Event & Setup Tickets]
    C --> D[4. Event Runs & Ticket Revenue Collected]
    D --> E[5. Payout Triggered to Bank Account]
    style A fill:#1e293b,stroke:#0066FF,stroke-width:2px,color:#fff
    style B fill:#1e293b,stroke:#0066FF,stroke-width:2px,color:#fff
    style C fill:#1e293b,stroke:#0066FF,stroke-width:2px,color:#fff
    style D fill:#1e293b,stroke:#0066FF,stroke-width:2px,color:#fff
    style E fill:#1e293b,stroke:#0ABAB5,stroke-width:2px,color:#fff
```

1.  **Connect Mollie Account**: From your organizer dashboard, link your existing Mollie account or register a new one in 1 click.
2.  **Identity Verification**: Complete standard KYC verification (requiring proof of ID, VAT or ASBL/non-profit registration) in about 5 minutes.
3.  **Setup Events & Tickets**: Set your ticket prices. Processing fees are automatically added on top of the ticket cost.
4.  **Receive Payouts**: Once the event concludes, your ticket revenues are securely transferred straight to your bank account.

---

## FAQ

### General & Philosophy
#### Q: How can a local platform be as complete as a big tech one?
**A:** Because big tech platforms don't care about the specific needs of the local cultural scene. Cymatix is tailored precisely for community-centric events.

#### Q: Then why is it better?
**A:** First, local means constant contact in case of a problem, and more transparency. We are always here for you. Second, because it is built upon the direct feedback of actual organizers.

#### Q: What is your business model if you are not taking any percentage?
**A:** Our motivation comes from passion, giving back to the culture community that helped us through so much, and a rejection of big tech monopolies.

#### Q: Why are most other platforms unethical?
**A:** Most platforms use Stripe, PayPal, or other US-based financial providers that finance or silence oppressed movements. Cymatix chooses ethical local providers instead.

### Data & Operations
#### Q: Where is my data going?
**A:** Personal info: on our servers only, locally in Brussels, without tunneling or third-party processing. Banking info: processed securely in the EU, fully GDPR protected.

#### Q: When do I get paid for my event?
**A:** There is a virtual wallet retention while the event is ongoing. Once the event is over, the payout is triggered automatically. Full financial summaries are available.

#### Q: What is the cancellation process for tickets?
**A:** You can include a custom charter to inform attendees about your cancellation policy. As a seller, you remain bound by standard consumer protection laws.

---

## Get in Touch

Cymatix is launching soon in Brussels. We'd love to chat and see if we can suit your needs!

*   **Instagram**: [cymatix.be](https://instagram.com/cymatix.be)
*   **Email**: [cymatixbe@protonmail.com](mailto:cymatixbe@protonmail.com)
*   **GitHub**: [Jovan-Corring/cymatix](https://github.com/Jovan-Corring/cymatix)

---
*Made in Brussels. Cymatix, 2026. VAT n° BE1038.024.021.*
