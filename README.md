### Jake Webb

I recruit researchers and engineers for AI companies, and I build the AI system I recruit with.

```mermaid
flowchart LR
  S["Papers, code, profiles,<br/>job boards, replies, calls"] --> D[("My database")]
  D --> A["An agent for each search"]
  A --> M["Models read and rank"]
  M --> J{{"I decide"}}
  J --> W["Drafts, checked"]
  W --> G{{"I send"}}
  G -. "every reply and every no" .-> D
```

**What it does**
- **Learn the search:** the intake call becomes a written bar; every rejection sharpens it.
- **Find people through their work:** GitHub, citations, and a map of 90,000+ published AI researchers.
- **Read and judge:** a thin profile is researched, not cut; a fit judge ranks, and I make the cut.
- **Reach out:** every draft is written for one person and checked by a second model.
- **Calls:** a brief before, notes and the follow-up after.
- **A chief of staff:** a morning plan, a chaser, a reply reader and a keep-warm list across every search.
- **Win the next client:** a company in, my best person for them out.

**The system, 2026**
- 1,700+ merged pull requests across 17 private repos, written with Claude Code
- 515K lines of Python, 8,000+ tests, CI on every push
- 29 search agents and 80 scheduled jobs
- Postgres + pgvector: 149K candidate profiles, 90K+ published AI researchers, 87K job postings

**How I run it**
- A person decides. Nothing sends without my approval, and that is enforced in code, not in a prompt.
- Every model is tested against what clients actually decided: the people they said yes to *and* the people they turned down.
- Each model earns its job in a head-to-head test. What doesn't measurably help gets cut.

How it fits together, and the decisions behind it: [recruiting-system-overview](https://github.com/talentcaddy/recruiting-system-overview).
Writing: [The system I recruit with](https://jcbwebb.com/#notes) · [How you approach the market has never mattered more](https://jcbwebb.com/#approach)

The code is private. Happy to walk through it on a call.

[LinkedIn](https://www.linkedin.com/in/jake-webb-talentcaddy) · [jcbwebb.com](https://jcbwebb.com) · [talentcaddy.ai](https://talentcaddy.ai)
