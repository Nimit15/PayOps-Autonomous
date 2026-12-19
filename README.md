# PayOps Autonomous

A finance team sees an invoice, a purchase request and a disputed payment in the same queue. Which ones need a person to step in?

Built for the **PayPal AI Hackathon 2026**, PayOps puts transaction details, policy checks and anomalies side by side. The easiest way to explore it is to follow one transaction through the inspector.

[Hosted demo](https://payops-autonomous.onrender.com) · [Scenario controls](components/JudgeScenarioHeader.tsx) · [Policy rules](packages/shared/src/policy.ts) · [Inspector](components/InspectorDrawer.tsx)

## Start with sample data

From the repository root, use Node.js and npm to launch the Next.js app.

```sh
npm ci
npm run dev
```

Open [AG Studio](http://localhost:3000/ag-studio). The [dashboard data loader](lib/dashboard-data.ts) selects sample records in development. You can explore that view without PayPal credentials.

1. Choose **Autonomous** and open a transaction. Check the amount, status and related anomalies in the inspector.
2. Switch to **Approval Required**. Compare the displayed policy explanation with the transaction details.
3. Open the dispute scenario and look for the evidence a reviewer would need.

The scenario buttons filter records for a walkthrough. The shared policy module defines separate rules for actions such as creating an order and paying an invoice.

## Where the data comes from

```mermaid
flowchart TD
  A[Dashboard request] --> B{Demo mode?}
  B -->|Yes| C[Sample records]
  B -->|No| D[PayPal API reads]
  C --> E[Dashboard data]
  D --> E
  E --> F[Transaction review]
```

The [dashboard endpoint](app/api/dashboard/data/route.ts) calls `getDashboardData`. Outside demo mode, it loads products, plans, invoices, transactions, balances and disputes concurrently. [Demo mode](lib/is-demo-mode.ts) is active during development or when `DEMO_MODE=true`.

**Keep integrations in the sandbox.** The dashboard flag only describes the data path above. The [checkout handler](app/api/checkout/create-order/route.ts) can call the PayPal client separately. Keep credentials in an untracked `.env.local` using [.env.example](.env.example) as a reference. Use synthetic records for demonstrations.

## Explore the other workflows

| Workspace | What to inspect |
|---|---|
| [Procurement](app/procurement/page.tsx) | Follow a product search to the order review stage. |
| [Invoicing](app/invoicing/CounterfactualSimulator.tsx) | Compare scenarios in the invoice simulator. |
| [Milestones](app/gantt/GanttClient.tsx) | See how the timeline represents scheduled work. |
| [Event handling](app/api/webhooks/paypal/route.ts) | Trace incoming PayPal events separately from dashboard reads. |

## Developer checks

```sh
npm test
npm run build
```

[Shared invariant tests](packages/shared/src/invariants.test.ts) cover the underlying rules. For browser checks, install Chromium with `npx playwright install chromium` and run `npm run test:e2e`. The [Playwright configuration](playwright.config.ts) defines the test environment.

[Hackathon](https://paypalaihackathon.devpost.com/) · [PayPal developer resources](https://developer.paypal.com/) · [MIT license](LICENSE)
