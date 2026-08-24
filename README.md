# RiskPilot AI

RiskPilot AI is an explainable payment-risk command center designed for digital businesses using Razorpay. It assesses a payment in real time, surfaces the reasons behind its score, and supports safe action through adaptive policies and a human-review queue.

## Why it matters

Fraud teams must reduce losses without rejecting legitimate customers. RiskPilot combines behavioral, device, payment-velocity, and network signals into an interpretable risk score. High-confidence attacks can be blocked; ambiguous payments are sent for analyst review.

## Features

- Live transaction stream with risk scores and AI decisions
- Explainable score drivers for analyst confidence
- Fraud-exposure and protected-volume dashboard
- Policy controls for card testing, new devices, and UPI velocity
- AI briefing that prioritises emerging threats
- Model-health view with precision, false-positive rate, and drift checks

## Run locally

```bash
npm run dev
```

This project has no package dependencies. The command serves the static app at `http://localhost:5173`.

## Suggested architecture for production

`Razorpay webhook → event normalizer → feature store → risk scoring service → policy engine → decision/audit log → analyst console`

The demo uses simulated data; no payment data is collected or transmitted.

## Submission notes

See `SUBMISSION.md` for form-ready text and a five-minute pitch outline.
