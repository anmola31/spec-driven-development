# Master Specification Document

This document acts as the entry point for all specifications in this project.

AI must consult this file to understand which specification documents to use.

---

# Project Overview

This system provides:

- Online exam delivery
- Remote proctoring
- LTI integrations with LMS platforms
- Secure exam browser flows

Main LMS integrations:

- Canvas
- D2L
- Blackboard
- Sakai
- Moodle
- Hosted
  

Main Proctoring Flows:

- ET1 App Flow
- ET2 App Only Flow
- ET2 BFA Flow
- Plugin
- Mobile

---

# Flow Specifications

## ET2 BFA Flow

Keywords:
Et2, et2, BFA, bfa, browser first approach, exam_browser_first

Spec:
specs/flows/et2-bfa-flow.md

Description:
Student starts exam in browser then transitions to ET2 secure browser.

---

## ET2 App Only Flow

Keywords:
ET2, et2, app only, apponly, App Only

Spec:
specs/flows/et2-app-only-flow.md

Description:
Student launches exam directly in ET2 application.

---

## ET1 App Flow

Keywords:
ET1, et1, electron flow

Spec:
specs/flows/et1-app-flow.md

Description:
Legacy electron-based proctoring application.

---

## Canvas LTI Flow

Keywords:
canvas, canvas lti, lti, lti 1.3

Spec:
specs/flows/canvas-lti-flow.md

Description:
Handles instructor launch, student launch and OAuth flows.

---

## Client Onboarding Flow

Keywords:
new client onboarding, institution setup, configuration cascade, Integration

Spec:
specs/flows/client-onboarding-and-config-cascade.md

Description:
Defines how new institutions and configurations are created.

---

## Mobile Flow

Keywords:
mobile, flutter, qr, dual cam, cvm, offline mobile, mobile monitoring, preverification

Spec:
specs/flows/mobile-flow.md

Description:
Defines the mobile onboarding, QR validation, pre-verification scans, and post-scan monitoring route selection.

---

# AI Instructions

When a request references:

- a flow
- LMS integration
- ET1/ET2/BFA
- mobile
- onboarding
- proctoring

AI must:

1. Identify the related spec from this file
2. Read the spec document
3. Use the spec as the primary source of truth