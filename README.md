# Azure FinOps & Cost Governance | Architecture Case Study

**Status:** Design-only portfolio case study · Illustrative costs · Not deployed · No alerts or billing changes executed

This independent project designs a cost-management operating model for **Harborstone Analytics**, a fictional organization with Azure production, nonproduction, and shared platform subscriptions. The case study combines financial accountability with architecture decisions: measurable spend, forecast-driven intervention, responsible cost allocation, and optimization that does not compromise reliability or security.

## 1. Business requirements

- Give workload owners visibility into their Azure consumption and monthly budget before invoices arrive.
- Separate accountable spending for production, nonproduction, and shared platform services.
- Identify unusual changes in cost, investigate the root cause, and assign an owner without automatically disrupting workloads.
- Produce a repeatable monthly showback report with a documented basis for allocating shared services.
- Reduce avoidable spend and evaluate commitment discounts only when the workload's usage pattern justifies them.

## 2. Target architecture

```mermaid
flowchart LR
  subgraph WORK["Azure subscriptions"]
    PROD["Production workloads"]
    DEV["Nonproduction workloads"]
    SHARED["Shared network and monitoring"]
  end
  PROD --> CM["Azure Cost Management"]
  DEV --> CM
  SHARED --> CM
  subgraph GUARD["FinOps control plane"]
    P["Azure Policy: resource tags"]
    B["Subscription budgets: actual + forecast"]
    A["Cost anomaly alerts"]
    C["Cost Analysis: resource, service, tag"]
    E["Recurring cost and usage exports"]
  end
  P -.-> WORK
  CM --> B
  CM --> A
  CM --> C
  CM --> E
  B --> O["FinOps and workload owners"]
  A --> O
  E --> S["Protected Azure Storage"]
  S --> R["Monthly showback report"]
  C --> O
  R --> O
  O --> H["Approved optimization/change workflow"]
  H -.-> WORK
```

Three subscriptions provide distinct ownership scopes. Workload teams manage their resources; the FinOps lead monitors budgets and forecasts; the platform team owns tagging policies, shared services, and export configuration. Finance reconciles costs and approves financial commitments. Read-only access is the default for reporting, with separate permissions for budget, policy, export, and billing administration.

## 3. Resource ownership and showback

| Tag | Example | Purpose |
| --- | --- | --- |
| `Environment` | `prod` | Environment-level reporting |
| `Application` | `analytics-api` | Workload accountability |
| `CostCenter` | `CC-310` | Finance attribution |
| `Owner` | `analytics-platform` | Team responsible for remediation |

Use Azure Policy to audit required tags initially. After resolving supported-resource exceptions, enforce tags for new resources or use an approved modify policy and remediation process. Some resource types and charges do not carry tags; keep those charges in an explicit unallocated bucket instead of silently dropping them. Tag inheritance in Cost Management is a reporting feature, not automatically a change to the resource's own Azure tags; confirm scope, permission and applicable period.

For shared services (for example, hub networking, central logs, and common platform resources), allocate costs with an approved business driver such as measured usage. Where native [cost allocation](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/allocate-costs) is unavailable at the billing scope, a reporting-layer allocation can implement the same business rule. Allocation does not change the invoice; account for each cost once.

## 4. Budgets and alerting

| Subscription | Monthly budget (fictional USD) | Actual alert thresholds | Forecast alert thresholds |
| --- | ---: | --- | --- |
| Production | $8,000 | 50%, 80%, 100% | 80%, 100% |
| Nonproduction | $2,000 | 50%, 80%, 100% | 80%, 100% |
| Shared platform | $1,000 | 50%, 80%, 100% | 80%, 100% |
| **Total planning target** | **$11,000** | | |

- **Actual cost:** period-to-date recorded charges relative to the budget. Budgets use actual cost rather than amortized cost, and eligible purchases can affect evaluations. If an organization wants a consumption-only budget, document its filters and provide a separate view for excluded charges.
- **Forecast cost:** Azure's predicted end-of-period cost relative to the same budget. It is an early warning and may not be available without sufficient usage data.
- **Timing:** ingestion may lag; Microsoft documents typical cost availability within 8–24 hours and budget evaluation every 24 hours. An alert is not an instantaneous limit or guarantee of spend.
- **Response:** email alerts to the relevant owner and FinOps lead; optionally use an Azure Monitor Action Group at subscription/resource-group scope to initiate a notification or approval workflow. Budgets do not stop or delete resources. Do not directly automate production shutdown from a cost threshold.
- **Anomaly alerts:** supplement fixed budget thresholds by flagging departures from historical usage patterns. Azure Cost Management evaluates anomalies daily, approximately 36 hours after UTC day-end, based on the previous 60 days of usage. Availability depends on cloud and subscription capabilities; native anomaly alerts currently apply to Azure public cloud, not government or other sovereign clouds. For unsupported environments, design a scheduled export-based variance review instead. No real-time detection is claimed.

See the [FinOps operations runbook](OPERATIONS.md) for the proposed alert decision matrix and incident handling.

## 5. Worked example: spend and allocation

Synthetic figures only, not a price quote or observed Azure consumption. Assume day 15 of a 30-day fictional month, one billing currency, no new commitments or invoice adjustments, and the illustrative forecast is simply twice the midmonth actual (Azure forecast uses its own model; the same calculation is not guaranteed).

| Subscription | Budget | Recorded MTD | MTD / budget | Illustrative month-end forecast | Forecast / budget |
| --- | ---: | ---: | ---: | ---: | ---: |
| Production | $8,000 | $4,600 | 57.5% | $9,200 | 115.0% |
| Nonproduction | $2,000 | $800 | 40.0% | $1,600 | 80.0% |
| Shared platform | $1,000 | $450 | 45.0% | $900 | 90.0% |
| **Total** | **$11,000** | **$5,850** | **53.2%** | **$11,700** | **106.4%** |

The illustrative projected variance is `$11,700 - $11,000 = $700` overspend. Production is the highest concern: its individual projected variance is $1,200, partly offset by the $500 underspend forecast by the other scopes combined. FinOps should investigate production while preserving the agreed service and recovery objectives, not cut all environments indiscriminately.

Suppose the owner-approved allocation driver assigns 60% of recorded shared platform cost to production and 40% to nonproduction:

| Consumer | Direct MTD | Allocated shared MTD | Showback MTD |
| --- | ---: | ---: | ---: |
| Production | $4,600 | $270 | $4,870 |
| Nonproduction | $800 | $180 | $980 |
| **Total** | **$5,400** | **$450** | **$5,850** |

Check: `$450 × 60% + $450 × 40% = $450`. Total showback equals total source cost; the $450 shared cost is not counted again. The report shows the original subscription budgets separately from the reallocated showback figures so readers compare the right cost bases.

## 6. Optimization strategy

| Decision | When to consider it | Safeguard |
| --- | --- | --- |
| Rightsize existing workloads | Sustained low CPU, memory, I/O, or concurrency utilization with observed demand | Measure over representative workload cycles; validate performance and headroom after a change. |
| Schedule nonproduction compute | Approved idle periods with no batch jobs or shared dependencies | Deallocate where supported; retained disks, backups, network services and other charges may remain. |
| Storage and logs lifecycle | Access pattern, retention, and ingestion volume justify lower costs | Preserve required retention, backup recovery and access/SLA constraints; evaluate retrieval and transaction charges. |
| Reservations | Predictable and stable eligible resource usage | Match the product, scope, region and configuration; monitor utilization and financial exposure before buying. |
| Savings plans | Predictable eligible hourly spend with changing eligible compute or database selection | Commit only to a measured baseline; underused hourly commitments are paid costs. Check the specific plan, coverage and billing eligibility. |

A reservation commits to eligible resource characteristics for a term; a savings plan commits to an hourly spending amount within its eligibility and benefit scope. Both create financial commitments and do not change runtime state or alone reserve physical capacity. Compare against pay-as-you-go spend after reducing waste; model utilization, uncovered and unused portions, term risk, and service flexibility before approval. No actual purchase or savings figure is part of this project.

Use actual cost for budget/billing monitoring and an amortized benefit view (where supported) for economic consumption and showback. Keep unused commitment charges visible and separately assigned; do not add actual and amortized costs together.

## 7. Monthly reporting design

The daily recurring export writes cost and usage details to a controlled storage account; the reporting process uses the newest successful complete dataset for the requested period rather than blindly appending snapshots. Identify source scope, date, currency, cost basis, and export freshness in every report. Use authorized billing roles for cost data and an appropriately scoped export identity to write to the destination. Protect the export account with role-based access and supported network controls; verify trusted-service access requirements and successful exports. Budget notification recipients receive only the information their scope allows.

A monthly report contains:

- Actual expense, projected variance, budget, and comparison with prior month by subscription.
- Service/resource group/application breakdown and top changes, including unallocated charges.
- Allocated shared-services showback and a source-total reconciliation.
- Reservation or savings-plan coverage/utilization, unused commitments, and recommended changes, if benefits exist.
- Open alerts and decisions, accountable owners, due dates and any exceptions.
- Final invoice reconciliation that explains credits, taxes, purchases, adjustments or other differences between the cost datasets and the bill.

## 8. Validation and limitations

This project is **a reference design and an illustrative calculation**. No actual Azure subscriptions, policy assignments, budgets, exported usage, alerts, cost savings, or purchased commitments have been created or measured.

In a later authorized sandbox, validate the budget scope/currency, tagging coverage, expected recipient deliveries, accepted forecast/actual interpretation, export freshness, read-only access boundary and duplicate-free shared-cost calculation. Confirm only the alert paths and controls that have actually been exercised. Do not create unnecessary spend or induce a production cost spike just to prove an alert.

## Official Microsoft references

- [Create and manage budgets](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets)
- [Identify anomalies and unexpected cost changes](https://learn.microsoft.com/en-us/azure/cost-management-billing/understand/analyze-unexpected-charges)
- [Group and allocate costs using tag inheritance](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/enable-tag-inheritance)
- [Allocate Azure costs](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/allocate-costs)
- [Create and manage Cost Management exports](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-improved-exports)
- [Understand Cost Management data](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/understand-cost-mgt-data)
- [Decide between savings plans and reservations](https://learn.microsoft.com/en-us/azure/cost-management-billing/savings-plan/decide-between-savings-plan-reservation)
- [View amortized benefit costs](https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/reservation-amortization)
