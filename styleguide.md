# Praxis Guide style guide

Project terms and rules that every page follows, on top of the built-in style rules. Page implementers and reviewers read this file. Keep one rule per bullet.

## Terms

- "Praxis" means the Rust-based proxy framework and runtime. It is a domain term; prose-check hits for this sense are false positives.
- "Praxis AI" means the AI gateway built on Praxis. Spell it exactly, with a space.
- "Praxis Policy Engine" (PPE) means the policy engine embedded by the `policy` filter. Use the full name on first mention in a page, then "the policy engine".
- "AI Grid Network (AGN)" means the multi-region control plane. It is listed as Praxis Grid on the Praxis website, but the project's own name is AI Grid Network (AGN). Use "AGN" after the first mention on a page. Always name it a technical preview.
- Product names are spelled exactly: Praxis, Praxis AI, Praxis Policy Engine, AI Grid Network (AGN).
- Persona names: "application developer", "gateway configurer", and "platform administrator".
- Capitalize Kubernetes kinds: Pod, ConfigMap, Secret, Service, Namespace, Deployment.

## Rules

- No em dash or en dash characters.
- AsciiDoc pages: one sentence per line.
- Versions and commits come from the baseline attributes, never typed. The pinned versions are Praxis 0.8.0, Praxis AI 0.13.0, Praxis Policy Engine 0.7.0, and AGN 0.3.2.
- The standalone Praxis 0.8.0 image and the Praxis AI 0.13.0 image run different Praxis snapshots. The AI image embeds Praxis `f6659c8a`, pinned as the `praxis-ai-core` source. Pages about gateway runtime behavior cite `praxis-ai-core`; pages about the standalone proxy cite `praxis`. Never imply both images run the same Praxis code.
- The standalone Praxis 0.8.0 image embeds Policy Engine `{praxis-ppe-version}`; the AI 0.13.0 image embeds `{ai-ppe-version}`. The policy pages target the AI gateway and say so.
- Pages that need managed Responses, stores, Conversations, the agentic loop, MCP tools, or token limits name the `{ai-experimental-image}` image or the source-build feature set in their prerequisites. The first AI request uses the standard image.
- Never use the phrases "production-ready" or "generally available", including in negations. Say "lab-only" or "technical preview" instead.
- Task pages: a short paragraph on why, then numbered steps, then a `Check:` line with the expected result.
