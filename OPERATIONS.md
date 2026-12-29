# FinOps Operational Runbook | Proposed

**Design-only:** The following procedure is for a fictional Azure estate. No thresholds or integrations have been configured or tested.

## Setup sequence

Before configuring a cost alert, confirm the billing agreement, supported scopes, currency, owner and financial approval. Assign narrowly scoped roles; Cost Management Reader is sufficient for viewing accessible cost data, while a permitted Cost Management Contributor or other authorized role is required for budget configuration.

1. In the Azure portal, select the intended subscription and open **Cost Management > Cost analysis**. Set the period and inspect charges grouped by service and resource group; note the latest available usage date.
2. Select **Budgets > Add**. Confirm the scope, reset period (monthly), start/expiration dates and approved amount. Verify relevant filters, if any, against the intended budget definition.
3. Add actual thresholds of 50%, 80% and 100%, plus forecast thresholds of 80% and 100%; enter approved owner and FinOps contacts. Where appropriate, attach a subscription-level Action Group for notification or ticket creation.
4. In a supported Azure public-cloud subscription, use **Cost alerts > Add > Anomaly** to configure anomaly notifications and confirm the rule creator has enduring authorized access. If unavailable, use the scheduled cost-export variance process. No real-time detection is assumed.
5. Configure a recurring Cost Management export to a permitted storage account, verify files are fresh and complete, and restrict access to authorized reporters. Maintain an approved dataset definition, period and currency.
6. Review the equivalent report for each subscription. Obtain finance's approval before changing budget values or purchasing a reservation/savings plan.

## Alert decision matrix

| Signal | Proposed severity | Accountable owner | Initial action |
| --- | --- | --- | --- |
| Actual reaches 50% | Informational | Workload owner | Compare actual vs. elapsed month and explain expected changes. |
| Actual reaches 80% | Warning | Workload owner + FinOps | Identify top services/resources, verify planned deployments and prepare options. |
| Forecast reaches 80% | Early warning | Workload owner | Confirm expected demand, forecast freshness and expected recurring charges. |
| Forecast reaches 100% | Escalation | FinOps + finance + owner | Estimate projected variance; agree on corrective action or a formally approved budget revision. |
| Actual reaches 100% | Escalation | FinOps + finance + owner | Assess remaining spend and criticality; activate approved change process. |
| Cost anomaly flagged | Investigate | Workload owner + platform/FinOps | Examine detected day's cost drivers and change history; triage whether planned, unplanned, or suspicious. |
| Missing export or unexplained billing delta | Data-quality incident | FinOps reporting owner | Check export run status, storage access, dates/schema, completeness, duplicates and reconciliation. |

These levels are illustrative, not configured thresholds. A budget alert should be interpreted using the available cost-data timestamp and the distinction between **recorded actual** and **predicted month-end**. An alert alone is not authority to stop a resource.

## Triage procedure

1. Record subscription, alert type, threshold or detection day, amount, cost basis, currency, evaluation time, and relevant change ticket. Do not disclose detailed costs to an unauthorized recipient.
2. Examine Cost Analysis daily and monthly by service, resource group, resource, meter where available, owner and environment. Compare charge types (usage versus purchases/refunds), prior periods, and latest data refresh. Forecasts may change with later data.
3. Correlate a change in usage with deployments, autoscaling events, storage growth, data transfer, log ingestion, SKU changes or benefit utilization. Ask the workload owner to confirm business demand. A cost anomaly is an investigative lead, not proof of fraud or a security incident.
4. If a cause is confirmed, document options, estimated savings and tradeoffs (performance, capacity, recovery, retention, security). Any proposed security incident follows the incident-response policy; any change follows the normal authorization workflow.
5. Recheck the metric after the approved change using the same time window and cost basis, allowing for ingestion lag. Close the incident only when the root cause, business approval, evidence and next action are recorded. Update baseline or budget only with approval.

## Acceptance evidence (future authorized sandbox)

| Check | Required evidence |
| --- | --- |
| Scope & amounts | Budget names and exported configuration reflect correct subscription, period, currency and amount. |
| Actual/forecast configuration | Five intended conditions and authorized recipients verified; evaluate synthetic threshold examples without creating real usage. |
| Notification route | Verify approved email/ticket/action path using a supported notification test or actual safe alert; distinguish action-group delivery from an end-to-end cost threshold crossing. |
| Tags & access | Missing-tag inventory and exception list; confirm a reporter cannot administer resources or access other scopes. |
| Exports | Successful export run, expected schema, freshness, storage read permission and no duplicate period rows after repeated exports. |
| Showback | Unallocated/unused commitment costs retained, approved shared cost driver and source-total reconciliation. |
| Optimization | Before/after resource metrics, cost evidence after delay, and an approved change record. |

No acceptance check has been executed here. Document actual results in the future lab rather than marking any check passed by assumption.
