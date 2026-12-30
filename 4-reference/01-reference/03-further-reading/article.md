# Further reading

This tutorial is about working with coding agents, but most of what makes that work well is older than the agents: small steps, tests, careful review, clear writing, and a team that learns from its mistakes. The books and articles below go deeper on those foundations, and on the agent-specific ideas. Each entry says in one line why it's worth your time.

Nobody reads all of it. Pick the section that matches what you're struggling with this month, and read the first item.

Editions and links change; the titles and authors are enough to find each one.

## Start here

- **Kent Beck, *Test-Driven Development: By Example*** (Addison-Wesley, 2002). Write the test first, take small steps, keep the bar green. Every guardrail in [Tests as guardrails](info:tests-as-guardrails) is in this short book, written long before agents made it urgent.
- **Michael Feathers, *Working Effectively with Legacy Code*** (Prentice Hall, 2004). Characterization tests, seams, and how to change code you don't understand without breaking it. The basis of [Legacy code](info:legacy-code), and the right mindset for any codebase an agent touched last month.
- **Anthropic, "Building effective agents"** (engineering blog, December 2024). A plain-language account of when to use a workflow and when to use an agent, and why simple compositions beat frameworks. Useful for understanding the tools you use, not only for building your own.

## Changing code safely

- **Martin Fowler, *Refactoring: Improving the Design of Existing Code*** (2nd edition, Addison-Wesley, 2018). The catalog of behavior-preserving changes, each with its mechanics. It's the vocabulary you need to tell an agent "extract function, don't redesign" ([Refactors](info:refactors)).
- **John Ousterhout, *A Philosophy of Software Design*** (Yaknyam Press, 2018; 2nd edition 2021). Deep modules, information hiding, and why complexity creeps in one reasonable change at a time. Agents add reasonable changes very quickly; this book helps you see the creep.
- **Pro Git** (Scott Chacon and Ben Straub, free at git-scm.com). The chapters on branching, `git bisect` and the internals explain the tools behind [Debugging](info:debugging) and [Worktrees](info:worktrees). The `git worktree` and `git bisect` manual pages are short and worth reading in full.

## Reviewing and verifying

- **Titus Winters, Tom Manshreck and Hyrum Wright (editors), *Software Engineering at Google*** (O'Reilly, 2020; free online). The chapters on code review, testing and "Hyrum's law" describe review as a team practice, which is what it becomes when agents write much of the code.
- **Atul Gawande, *The Checklist Manifesto*** (Metropolitan Books, 2009). Why short checklists catch what experts miss. Read it before you write the team's review checklist ([Brief and context-file templates](info:brief-templates)).

## Agents, tools and security

- **Model Context Protocol specification and documentation** (modelcontextprotocol.io). The protocol behind [custom tools](info:custom-tools-mcp). Read the overview and the tools section; skim the rest.
- **OWASP Top 10 for Large Language Model Applications** (owasp.org). The standard list of LLM security risks, including prompt injection and excessive agency. A good checklist for [Safety](info:permissions-sandboxes) and for anything you automate in CI.
- **Simon Willison's blog** (simonwillison.net). Years of careful, hands-on notes on LLM tools, coding agents and prompt injection, including the "lethal trifecta": private data, untrusted content and a way to send data out, all in one agent.
- **The documentation of your agent tool.** Claude Code, Codex CLI, Cursor, GitHub Copilot and Aider all document their context files, permissions and automation features. Read the permissions and security pages before anything else; they change more often than books do.

## Teams, measurement and incidents

- **Nicole Forsgren, Jez Humble and Gene Kim, *Accelerate*** (IT Revolution, 2018). The research behind the DORA delivery metrics (lead time, deployment frequency, change failure rate, time to restore). The starting point for [Measuring productivity honestly](info:measuring-productivity).
- **Nicole Forsgren et al., "The SPACE of Developer Productivity"** (ACM Queue, 2021). Why no single number captures productivity, and a framework of five dimensions to measure instead.
- **METR, "Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity"** (2025). A randomized study of experienced developers working in their own repositories. Its most useful lesson isn't the headline result but the gap it found between how fast developers felt and how fast they were.
- **DORA research and reports** (dora.dev). The yearly State of DevOps reports, which have studied AI-assisted development in recent editions. Read the method sections, not only the summaries.
- **John Allspaw, "Blameless PostMortems and a Just Culture"** (Etsy Code as Craft blog, 2012). The short post that made blameless reviews mainstream; the model for [When it goes wrong](info:when-it-goes-wrong).
- **Sidney Dekker, *The Field Guide to Understanding 'Human Error'*** (3rd edition, CRC Press, 2014). Why "the operator made a mistake" is where an investigation starts, not where it ends. Replace "operator" with "agent" and every chapter still applies.
- **Google, *Site Reliability Engineering*** (O'Reilly, 2016; free at sre.google), the chapter on postmortem culture. How a large organization writes and shares incident reviews.

## Learning and skill

- **Anders Ericsson and Robert Pool, *Peak*** (Houghton Mifflin Harcourt, 2016). Deliberate practice: focused, slightly-too-hard work with fast feedback. The research behind [Keeping your skills sharp](info:keeping-your-skills) and [Learning vs. delivering](info:the-rule).
- **Peter Brown, Henry Roediger and Mark McDaniel, *Make It Stick*** (Belknap Press, 2014). Retrieval practice and why rereading (or rereading an agent's explanation) feels like learning but isn't. It explains why "quiz me" beats "explain it again" ([The agent as tutor](info:agent-as-tutor)).

## In the sibling tutorials

- [aiengineering.info](https://balaji1202.github.io/aiengineering.info/) teaches how agents are built: [the agent loop](https://balaji1202.github.io/aiengineering.info/agent-loop.html), [tools](https://balaji1202.github.io/aiengineering.info/tools.html), [MCP](https://balaji1202.github.io/aiengineering.info/mcp.html), [prompt injection](https://balaji1202.github.io/aiengineering.info/prompt-injection.html) and [least privilege](https://balaji1202.github.io/aiengineering.info/least-privilege.html). Knowing how your coding agent works inside makes you better at directing it.
- [systemsengineering.info](https://balaji1202.github.io/systemsengineering.info/) teaches the systems you'll ask agents to change: [full-text search](https://balaji1202.github.io/systemsengineering.info/full-text-search.html), [deployment strategies](https://balaji1202.github.io/systemsengineering.info/deployment-strategies.html), [incident case studies](https://balaji1202.github.io/systemsengineering.info/incident-case-studies.html).
- [java.info](https://balaji1202.github.io/java.info/) is the reference for the language the practice repo is written in, including [JDBC](https://balaji1202.github.io/java.info/jdbc.html) and [JUnit testing](https://balaji1202.github.io/java.info/testing-junit.html).
