# Case Study Scenarios to discuss

## Scenario 1: Cost Allocation and Tracking
**Situation**: The company needs to track and allocate costs accurately across different Warehouses and Stores. The costs include labor, inventory, transportation, and overhead expenses.

**Task**: Discuss the challenges in accurately tracking and allocating costs in a fulfillment environment. Think about what are important considerations for this, what are previous experiences that you have you could related to this problem and elaborate some questions and considerations

**Questions you may have and considerations:**

The biggest challenge here is that costs in fulfillment are rarely clean-cut per entity. A single delivery truck might serve multiple Stores from one Warehouse — so how do you split that transportation cost? Same thing with labor: a warehouse worker picks items for several Stores in one shift.

From my experience working with similar multi-tenant allocation problems, the key questions I'd want answered first are:

- **What's the cost granularity needed?** Do stakeholders need cost breakdowns per individual order, per Store, or is a Warehouse-level monthly rollup enough? This drives how complex the tracking needs to be.
- **How are shared costs handled today?** Is there already a methodology (activity-based costing, proportional allocation by volume, etc.) or are we defining this from scratch?
- **What are the cost centers?** Looking at the domain, each Warehouse has a Business Unit Code — is that the primary cost center, or do Stores also have their own?
- **Where does the data live?** Labor costs probably come from an HR/payroll system, transportation from a logistics provider, inventory from this system. We need to understand all the data sources upfront.
- **What's the frequency of cost allocation?** Real-time vs. end-of-month batch processing — this has huge implications on architecture.

A consideration I'd raise: the capacity and stock fields on Warehouse already give us a proxy for utilization. We could use stock-to-capacity ratio as one factor for overhead allocation. But we need to be careful about mixing operational metrics with financial data — the finance team will have opinions on methodology.

## Scenario 2: Cost Optimization Strategies
**Situation**: The company wants to identify and implement cost optimization strategies for its fulfillment operations. The goal is to reduce overall costs without compromising service quality.

**Task**: Discuss potential cost optimization strategies for fulfillment operations and expected outcomes from that. How would you identify, prioritize and implement these strategies?

**Questions you may have and considerations:**

I'd approach this with a data-first mindset: you can't optimize what you can't measure. Before jumping into strategies, we need visibility into where the money actually goes.

**Identification:** I'd start by mapping the cost structure per Warehouse and Store. Looking at this domain, there are natural levers — for instance, the Location entity has maxNumberOfWarehouses and maxCapacity constraints. Are we utilizing those efficiently? If a location supports 5 warehouses but we only run 2 at low utilization, consolidation might be an option.

**Potential strategies I'd explore:**
- **Inventory placement optimization** — products stored closer to high-demand Stores reduce transportation costs. The product-store-warehouse association (with the max 2 warehouses per product per store rule) already hints at this.
- **Capacity utilization** — underutilized warehouses have high cost-per-unit. We could flag Warehouses where stock is consistently far below capacity.
- **Warehouse consolidation/replacement** — the "replace" operation exists in the system. If we can quantify which Warehouses cost more per unit shipped, we have data to support replacement decisions.

**Prioritization:** I'd rank optimizations by effort vs. impact. Quick wins first — like rebalancing inventory across existing Warehouses — before bigger structural changes like opening or replacing a Warehouse.

**Key question:** What are the current SLAs for delivery to Stores? Cost optimization that causes late deliveries isn't really optimization. We need the constraints clearly defined before making tradeoffs.

## Scenario 3: Integration with Financial Systems
**Situation**: The Cost Control Tool needs to integrate with existing financial systems to ensure accurate and timely cost data. The integration should support real-time data synchronization and reporting.

**Task**: Discuss the importance of integrating the Cost Control Tool with financial systems. What benefits the company would have from that and how would you ensure seamless integration and data synchronization?

**Questions you may have and considerations:**

Integration with financial systems is critical because without it, cost data becomes stale and people stop trusting it. I've seen this firsthand — a cost tool that requires manual CSV imports ends up being updated once a month (if you're lucky), and by then the data is too old to act on.

**Benefits:**
- **Single source of truth** — no more spreadsheet wars between operations and finance.
- **Faster reconciliation** — costs in the tool match what's in the ERP/accounting system, reducing end-of-month surprises.
- **Enabling automation** — real-time cost data can trigger alerts (e.g., "Warehouse X has exceeded budget by 15% this month").

**How I'd approach the integration:**

First, some questions:
- **What financial systems are in place?** SAP, Oracle, a custom solution? This determines the integration approach entirely.
- **What direction does data flow?** Is the Cost Control Tool a consumer of financial data, a producer, or both? I'd guess primarily a consumer — pulling actuals from the financial system — but it might push budget/forecast data back.
- **What's "real-time" really mean here?** True real-time (event-driven, sub-second) or near-real-time (syncs every 15 minutes)? The business need should drive this, not the tech.

**Technical considerations:**
- I'd lean towards an event-driven approach — financial system publishes cost events, our tool subscribes. This decouples the systems and avoids tight REST coupling.
- We need an idempotent sync mechanism. Duplicate events happen, and we can't double-count costs.
- Data mapping is the unglamorous but critical part. The Business Unit Code on Warehouses needs to map cleanly to cost centers in the financial system.

## Scenario 4: Budgeting and Forecasting
**Situation**: The company needs to develop budgeting and forecasting capabilities for its fulfillment operations. The goal is to predict future costs and allocate resources effectively.

**Task**: Discuss the importance of budgeting and forecasting in fulfillment operations and what would you take into account designing a system to support accurate budgeting and forecasting?

**Questions you may have and considerations:**

Budgeting and forecasting is where cost tracking becomes actually actionable. Tracking tells you what happened; forecasting tells you what's about to happen so you can do something about it.

**What I'd consider for system design:**

- **Historical data is the foundation.** You need at least 12-18 months of reliable cost history per Warehouse/Store before forecasting models produce anything useful. This ties directly into why cost tracking (Scenario 1) needs to be solved first.
- **Seasonality matters a lot in fulfillment.** Holiday peaks, summer slowdowns — a flat average won't cut it. The system needs to account for cyclical patterns.
- **Capacity as a budget driver.** Looking at the domain, Warehouse capacity and Location constraints are natural inputs for budgeting. If you're planning to open a new Warehouse at a Location, you can estimate costs based on similar-capacity Warehouses at other Locations.

**Questions I'd ask:**
- **Who owns the budget?** Is it per Warehouse (Business Unit Code), per Location, or per region? This affects the data model significantly.
- **What's the planning horizon?** Monthly rolling forecast? Annual budget with quarterly revisions? This determines how sophisticated the forecasting engine needs to be.
- **How are variances handled?** When actuals deviate from budget, who gets notified and what's the escalation process? The system should support this workflow, not just show numbers.
- **What external factors should we account for?** Fuel prices affect transportation costs, labor market changes affect wages — do we need to integrate external data sources for better forecasts?

I'd start simple — maybe a linear model based on historical cost-per-unit with seasonal adjustments — and add complexity as we validate the model against actuals.

## Scenario 5: Cost Control in Warehouse Replacement
**Situation**: The company is planning to replace an existing Warehouse with a new one. The new Warehouse will reuse the Business Unit Code of the old Warehouse. The old Warehouse will be archived, but its cost history must be preserved.

**Task**: Discuss the cost control aspects of replacing a Warehouse. Why is it important to preserve cost history and how this relates to keeping the new Warehouse operation within budget?

**Questions you may have and considerations:**

This is actually a really interesting scenario because the "replace" operation in this system reuses the Business Unit Code. That's clever for operational continuity but creates a real challenge for cost tracking.

**Why preserving cost history matters:**

- **Benchmarking the new Warehouse.** If you don't know what the old Warehouse cost to operate, how do you know if the new one is doing better or worse? The whole point of replacing a Warehouse is presumably to improve something — lower costs, better location, more capacity. You need the old data to prove that.
- **Budget continuity.** Since the Business Unit Code is reused, the budget likely carries over. Finance needs to clearly distinguish "old Warehouse costs up to archive date" from "new Warehouse costs from go-live date" — otherwise the annual budget comparison becomes meaningless.
- **Audit and compliance.** Archived doesn't mean forgotten. Financial audits may need to trace costs back years.

**Technical considerations:**

Looking at the domain, the Warehouse entity has `createdAt` and `archivedAt` timestamps. This gives us a natural time boundary. The cost model should use these dates to segment cost history — everything before `archivedAt` belongs to the old Warehouse, everything after the new one's `createdAt` belongs to the new one.

**Questions I'd raise:**
- **Is there overlap?** During the transition, both Warehouses might operate simultaneously. How do we handle costs during this period? There might be double costs (running two facilities) that shouldn't be attributed to steady-state operations.
- **How do we model the replacement cost itself?** Setting up a new Warehouse has one-time costs (construction, equipment, initial staffing). These shouldn't be mixed into operational cost metrics or they'll skew comparisons.
- **Should we create a separate archived cost entity?** Or just use soft-delete with temporal queries? I'd lean towards keeping the archived Warehouse's cost records intact in a separate partition/table, linked by the Business Unit Code, so the new Warehouse starts with a clean slate while history remains queryable.
- **What about contracts and vendor agreements tied to the old Warehouse?** Transportation contracts, lease agreements — these have cost implications during transition that need to be tracked somewhere.

The key takeaway is that the Business Unit Code reuse is great for business continuity but the cost system needs to treat the old and new Warehouse as distinct cost entities with a clear temporal boundary.

## Instructions for Candidates
Before starting the case study, read the [BRIEFING.md](BRIEFING.md) to quickly understand the domain, entities, business rules, and other relevant details.

**Analyze the Scenarios**: Carefully analyze each scenario and consider the tasks provided. To make informed decisions about the project's scope and ensure valuable outcomes, what key information would you seek to gather before defining the boundaries of the work? Your goal is to bridge technical aspects with business value, bringing a high level discussion; no need to deep dive.
