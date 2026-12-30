A reply:

> PR count going up is real, but it isn't productivity. Agents make PRs cheaper to open, and we've also been splitting large changes since we set a size limit, so more PRs could mean the same work in smaller pieces. It says nothing about whether changes reach users faster or whether more of them break.
>
> Before we present a number, I'd suggest we measure for one quarter:
>
> - **Cycle time** from first commit to deploy, median and 90th percentile, split into coding, waiting for review, in review, and approval to deploy.
> - **Rework:** PRs that are reverted or need a linked fix within three weeks.
> - **Change failure rate:** deploys that cause an incident or a hotfix.
> - **Review load:** reviewer hours (roughly, from review timestamps) and review rounds per PR.
>
> Comparison: our last quarter before agents as a baseline, knowing the work mix differs. For a sharper answer on one question, we could run four weeks where similar small tickets are randomly assigned "agent" or "no agent".
>
> What would change my mind: if cycle time to deploy is down and rework and change failure rate are flat or down, that's a real gain worth presenting, with the caveats. If cycle time is flat because review time grew, the gain moved to reviewers, and we should fix review before claiming anything. If change failure rate went up, we have a quality problem to address first.

What makes it good: it explains why the metric is misleading (activity, not outcome, with a confounder), measures the whole path including review and quality, names the comparison and its weakness, and commits in advance to what each result would mean. It also avoids replacing one headline number with another.
