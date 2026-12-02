# Shifting Left: from fast code to faster outcomes.
Sourabh Ghorpade

## Summary
While working with a large trading platform with legacy code and business flows, we encountered challenges of little documentation, associated constraints of the legacy code, business nuances, resulting in overall slow product delivery. Our strategy to solve this was to create a scaffolding with guardrails for the SDLC. 

We created a multi agentic harness which could take a user story and raise a PR, enabling us to have wider oversight into the concerns with the legacy code. This shifted the bottleneck both on the left and right of coding. 

On the right, the review time went up significantly. On the left, finalising business requirements took a lot of time, particularly because of decision making. To increase merge confidence on the right, we introduced functional tests in a BDD format which run against a real environment. This reduced merge time from 1 week to <1 day. 

To reduce friction on the left, we introduced workflows which would create PRDs, RFCs through discovery as well as grilling sessions where engineers could brainstorm and learn to steer appropriately. We also aligned multiple stakeholders from architects to product to sign off on the artifacts reducing the leg work each of them had to do. 

As we saw adoption and usage of the orchestrator harness go up, we witnessed the harness crack at the seams with the stochastic workflows like the agent starting coding directly vs following the workflow. To constrain the stochastic nature of the harness, we migrated it to a deterministic orchestrator. As rollout widened, intuition was insufficient to track if new changes to the Harness were helpful or causing regression. So we added observability through Langfuse and created product dashboards and added debugging capability to optimise costs and time. We are in process of adding evals to catch regression earlier. 

These improvements have led to 10+ developers being able to work in a "factory style" end to end. The pilot team took a reconciliation system to production

## Takeaways
- Try this approach with two engineers on one epic - pair two very different engineers (e.g. Glen and Lithia, Indran and Ananathu).
- Use open source orchestrator, e.g. [Orch](https://github.com/oxgeneral/ORCH), [Archon](https://github.com/coleam00/archon).
