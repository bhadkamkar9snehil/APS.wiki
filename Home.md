# APS — Advanced Planning & Scheduling

APS is an Advanced Planning and Scheduling system for integrated steel manufacturing.

It converts customer and manufacturing demand into an executable production plan by considering:

- customer due dates and priorities
- finished-goods inventory
- multi-level material requirements
- current and future material availability
- internal manufacturing requirements
- production campaigns and heat sequences
- manufacturing routes
- finite equipment capacity
- resource alternatives
- setup and changeover constraints
- queue and thermal constraints
- execution state
- delivery performance

## What APS Answers

APS is intended to answer questions such as:

- What should we manufacture?
- How much should we manufacture?
- Which customer orders should be grouped together?
- What upstream material must be produced?
- What material is currently short?
- When will required material become available?
- How many heats are required?
- In what grade and section sequence should production run?
- Which equipment should perform each operation?
- Can another compatible resource be used if conditions change?
- Can the required production be completed by the due date?
- Where is the bottleneck?
- What happens if equipment, material or priorities change?
- Can we promise a new customer order?
- What should be released to production?

## Planning Model

The central APS planning flow is:

SAP SO / MTS Requirement
→ Demand Qualification
→ Production Requirement
→ Material Requirements
→ Time-Phased Supply
→ Campaign and Heat Planning
→ Manufacturing Route
→ Finite Scheduling
→ Plan Version
→ Approval
→ Release
→ Execution
→ Replanning

## Important Planning Principle

APS does not restrict production planning to material that is physically available now.

Future incoming material, WIP and planned internal production can satisfy future requirements when their availability dates support the plan.

Where material cannot be made internally and no qualified supply exists, APS keeps the requirement visible as an explicit shortfall.

## Explore the Wiki

### Planning Fundamentals

- [[APS Concepts]]
- [[End-to-End Planning Flow]]
- [[Demand Planning]]
- [[Material Planning]]
- [[Production Orders and Campaigns]]

### Steel Manufacturing

- [[Manufacturing Routes]]
- [[Thermal Planning]]
- [[Operational Flexibility and Redispatch]]

### Planning Engines

- [[Finite Scheduling]]
- [[Capacity Planning]]
- [[Capable-to-Promise (CTP)]]

### Plan Operations

- [[Plan Versions and Release]]
- [[Execution and Replanning]]
- [[Planner Workbench]]

### Technical Reference

- [[Master Data]]
- [[Architecture]]
- [[Testing and Verification]]
- [[Current Status and Roadmap]]
- [[Glossary]]

## Documentation Authority

The Wiki explains APS concepts and usage.

The current source code on `main` remains the implementation authority. Detailed specifications, implementation-state records, acceptance contracts and engineering documents are maintained under `/docs`.

See [[Further Reading]] for links to the canonical repository documentation.