# Weeks to minutes: what happens when you give an AI agent a knowledge base instead of an SDK
Emma Mcewen, Paul Brabban

## Summary
"It took me several weeks to figure out what it told me in 30 minutes. I am impressed, and will shortly be using it for queries I don't know the answer to." 

That's a subject matter expert describing a system built from markdown files in a git repo and a commercial AI coding agent. No MCP servers, no custom application, no SDK. 

A large retailer's data migration programme gave us the problem. But the solution turned out to be general-purpose: the same system is now used by data engineers analysing systems they've inherited and know nothing about, architects exploring complex platform schemas, analysts unpicking legacy reporting dependencies, and a product owner confirming that the tool's automated conclusions matched strategic scoping decisions the team had reached manually, except the tool did it in hours, not weeks, for a few £GBP in AI costs. External AI tools people already have (Slackbot, Rovo, Gemini) become consultation endpoints via a simple file protocol: write a prompt to markdown, paste the response back. 

The knowledge base is 53 behavioural rules and 580 wiki pages, all plain text, all version-controlled, all emerged from real corrections. Transcript analysis showed steering corrections dropping from 6 per session to 0 as rules matured. Mechanical work routes to cheaper models; synthesis stays on the full model. Governance (213 unit tests, 28 eval prompts, 12 CI jobs, a compliance scanner) grew from the work, not ahead of it. 

The patterns are domain-agnostic. 

This talk covers what we built, what we measured, what went wrong, and how to start building your own tomorrow with nothing but a repo, a chat window and some patience.

## Takeaways
- Explore [Open Knowledge Format](https://okf.md/) as a way of storing knowledge in a [more accessible way](https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing).
- Can we use this to help teams migrate their ACRs?
- Can we use this to help teams migrate their AKS workloads?
- Could Platform Integration use it to help externalise information about IBM MQ?
- It could be pointed at:
   - Org structure SharePoint content
   - Other team's Confluence spaces
   - Other team's Jira spaces
   - Other team's GitHub repos
