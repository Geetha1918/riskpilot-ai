# Razorpay AI Builder Internship 2026 — Submission Copy

## Project Name / Title

**RiskPilot AI — Explainable Payment Risk Manager**

## Project Objectives — What does it solve?

RiskPilot AI helps payment businesses prevent fraud without hurting genuine customer conversions. It evaluates each transaction using payment velocity, device novelty, network signals, amount, and customer behaviour. The system produces an explainable risk score and recommends one of three outcomes: approve, review, or block. Analysts get a live risk queue, the exact reasons behind each decision, and configurable policies for recurring attack patterns such as card testing and unusual UPI velocity.

The goal is to reduce fraud losses, shrink manual review time, and preserve a high approval rate through human-in-the-loop, auditable AI decisions.

## GitHub Repository URL

Create a GitHub repository from this project and use its URL here, for example: `https://github.com/<your-username>/riskpilot-ai`

## 5-minute Pitch Video Link

Record the pitch using the script below, upload it to YouTube/Google Drive, and use the shareable link here.

### Pitch outline (about 5 minutes)

**0:00–0:35 — Problem.** Payment fraud is expensive, but overly aggressive controls also reject real customers. Risk teams need speed, context, and accountability.

**0:35–1:05 — Solution.** RiskPilot AI is an explainable risk manager built for a Razorpay-style payments workflow. It turns raw payment signals into a clear approve, review, or block decision.

**1:05–2:10 — Dashboard demo.** Show protected volume, fraud prevented, approval rate, and the live risk trend. Explain the AI briefing: it surfaces card testing attempts, checkout anomalies, and actionable policy suggestions.

**2:10–3:20 — Transaction demo.** Open Live transactions. Point out that every payment has an AI risk score. Open Ananya Rao's payment: new device, proxy IP, and velocity spike make the score high. Explain that a human can still approve or block it.

**3:20–4:10 — Policies.** Open Risk policies. Show that policies are practical guardrails: block card testing, step up verification for new devices, and review unusual UPI velocity. They are adjustable, so operators control the trade-off between fraud prevention and conversion.

**4:10–4:45 — Responsible AI.** Open AI insights. Highlight score explanations, precision, false-positive rate, and drift checks. Automated blocks use conservative thresholds and uncertain payments are routed to humans.

**4:45–5:00 — Close.** RiskPilot makes payment decisions faster, safer, and explainable—helping merchants protect revenue while keeping good customers moving.

## Build Challenges & Technical Obstacles

The key challenge was balancing fraud prevention against customer experience. A single signal can be noisy, so the product presents several independent risk drivers rather than treating one event as proof of fraud. I addressed this with explainable score factors and a three-way decision model: approve low-risk payments, block only high-confidence attacks, and route uncertain cases to review.

Another challenge was designing for operational trust. AI recommendations alone are not enough for risk teams, so the interface includes an audit-friendly transaction queue, explicit policy controls, model-health indicators, and a human override path. For a production version, I would consume Razorpay payment webhooks, build real-time features in a feature store, use a versioned scoring service, and persist every decision with its reason codes.
